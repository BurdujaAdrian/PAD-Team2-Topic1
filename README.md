# PAD-Team2-Topic1

PAD Team 2's Common Public Repository

| Name             | Services                         | Language | Database   |
| ---------------- | -------------------------------- | -------- | ---------- |
| Burduja Adrian   | Player Service, Game Service     | Go       | rqlite     |
| Gurschi Gheorghe | Exam Service, World Service      | Go       | rqlite     |
| Vornicescu Ion   | Base Service, Crafting Service   | C#       | PostgreSQL |
| Magla Alexandru  | Zombie Service, Resource Service | C#       | PostgreSQL |

## Diagram

![PAD architecture](docs/images/diagram.drawio.png)

## Gateway, Message Broker and System Logs

Public REST traffic goes through
`Gateway -> Message Broker -> service replica`. The Broker reads instances from
Discovery and owns least-load routing, circuit breakers, failover and game
session affinity. Base and Crafting call other services through the Broker as
`/send/{service}/...` (`BROKER_URL`).

Events between services travel through the Broker over gRPC. Exam publishes
`exam-passed`, the Broker delivers it to World, and World publishes
`section-unlocked`; Base publishes `kiki-reward-granted` and Crafting
`item-crafted`, and they subscribe to `section-unlocked` and `exam-passed`; see
[Events](#events). Resource subscribes to `section-unlocked` as well. The
Gateway only forwards REST requests and takes no part in event delivery.
Prometheus and Grafana monitor the Broker; see [Monitoring](#monitoring).

The Broker keeps a separate request queue for every service, so a slow service
does not hold up requests to the others.

| Component  | Image                                                     | Local URL                               |
| ---------- | --------------------------------------------------------- | --------------------------------------- |
| Gateway    | `gheorghe2973/gateway-service:4.1.0-dev`                  | `http://localhost:8000`                 |
| Broker     | `${BROKER_IMAGE:-adrianburduja/messege-broker:5.0.0}`     | `http://localhost:8600` (loopback only) |
| Discovery  | `ion04/discovery-service:4.0.0`                           | `http://localhost:8500`                 |
| Grafana    | `grafana/grafana:12.1.0`                                  | `http://localhost:3000`                 |
| Prometheus | `prom/prometheus:v3.5.0`                                  | `http://localhost:9090` (loopback only) |

These are the tags the Compose file pins, and every one of them is published on
Docker Hub, so `docker compose up -d` pulls them.

### Download system logs

Set `LOG_DOWNLOAD_TOKEN` in your ignored `.env` to a long random value. Import
`collections/lab4/lab4-shared.postman_collection.json`, set the `logToken` variable
locally, and send **Download system logs**. Save the response as a ZIP file.
The endpoint is `GET http://localhost:8600/logs` with `X-Log-Token` authentication.
The token is never included in the collection or Git. An empty server token
returns 503; a missing/wrong request token returns 401.

All Compose containers forward stdout/stderr through Docker syslog to the Broker.
The ZIP contains rotating `system.log` files with container identities. Retention
is approximately 25 MiB; the Broker data volume persists both queues and logs.
Collection begins when the Broker starts, and UDP delivery is best effort during
outages. Existing logs are not imported. `docker compose logs` still works via
Docker's local log cache. No Docker control socket is mounted.

### Monitoring

Prometheus scrapes the Broker every 5 seconds and Grafana draws what it
collects. Every request and every event passes through the Broker, so its
metrics show the traffic of the whole system, service by service.

Open <http://localhost:3000>: the **Message Broker** dashboard is the home page
and needs no login.

| Row                         | Shows                                                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Now                         | Whether the Broker is up, requests per second, the share of failed requests (429 and 5xx), events waiting in the queue, dead letters |
| Requests through the Broker | Requests per second by service and by status, failed requests by service, and the last hour as a table                               |
| Events between services     | The durable queue and the dead letter channel over time                                                                              |
| The Broker process          | Memory, CPU and open file descriptors                                                                                                |

The Prometheus configuration, the Grafana data source and the dashboard are
files in the Broker's repository (`services/message-broker/monitoring/`), which
the Compose file mounts. The submodule therefore has to be checked out, even
when every image is pulled:

```sh
git submodule update --init services/message-broker
```

`GRAFANA_ADMIN_PASSWORD` in `.env` is the password of Grafana's `admin` account.
It is only needed to change the dashboard.

### Verify the integration

Use the shared collection (`collections/lab4/lab4-shared.postman_collection.json`)
to check Gateway/Broker/Discovery health, Zombie and Resource registrations,
business requests through the Gateway, Broker routing state, topic
registration/cleanup, and the log archive. `X-Service-Instance` shows the
answering replica. The Broker picks the least-loaded replica, so consecutive
requests do not strictly alternate between replicas.

Broker `/topics` lists `exam-passed` once the World replicas have registered.
To see an event travel, pass an exam with the Exam collection (**1. Exam flow**)
and read `GET /api/worlds/utm_campus/map?unlocked=true` through the Gateway: it
lists the rooms of the East Wing (`section_east`). `docker compose logs
world-api` shows `event delivered by broker` with `acknowledged: true`.
Tests and a repeatable isolated verification script are described in
`scripts/verify_lab4.py`. The isolated test uses disposable databases and never
changes the normal Compose database volumes.

## Running the Stack

Everything runs from the Compose file in this repository. It pulls prebuilt
images from Docker Hub rather than building from the submodules, so no submodule
needs to be checked out to bring the system up. The one exception is the ETL
Service: its source lives in this repository (`services/etl-service/`, not a
submodule), and Compose builds it on the first `docker compose up`.

### Requirements

Docker with Compose v2. Nothing else.

### Setting up the environment

The Compose file reads every credential from the environment, so none of them
live in the repository. Copy the templates and fill them in:

```bash
cp .env.example .env
```

Replace every `change_me` with a value of your own. `.env` is not tracked; only
the template is.

`TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are the bot and the group that
Discovery sends its health alerts to (critical load, failed health check,
recovery). Ask the Discovery owner for them, or leave them empty: the alerts are
then only written to Discovery's log.

The Game, Player, Exam and World databases need nothing here: rqlite runs
without credentials, and their ports are bound to `127.0.0.1`, so they are
reachable from this machine for debugging but not from the network.

### Starting it

```bash
docker compose up -d
```

Databases come up first and the services wait for them: every database declares
a health check, and every service `depends_on` it with `condition:
service_healthy`, so nothing starts talking to a database that is not ready yet.

```bash
docker compose ps       # what is up, and whether it is healthy
docker compose logs -f  # follow everything
docker compose down     # stop, keeping the data
docker compose down -v  # stop and delete the data as well
```

### Where the services listen

| Service                   | URL                                     | Image on Docker Hub                                                                     | Owner                           |
| ------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------- |
| **Gateway**               | <http://localhost:8000>                 | [`gheorghe2973/gateway-service`](https://hub.docker.com/r/gheorghe2973/gateway-service) | Gurschi Gheorghe                |
| Discovery                 | <http://localhost:8500>                 | [`ion04/discovery-service`](https://hub.docker.com/r/ion04/discovery-service)           | Vornicescu Ion                  |
| Grafana                   | <http://localhost:3000>                 | [`grafana/grafana`](https://hub.docker.com/r/grafana/grafana)                           | see [Monitoring](#monitoring)   |
| Base         | through the Gateway only                | [`ion04/base-service`](https://hub.docker.com/r/ion04/base-service)                     | Vornicescu Ion                  |
| Crafting     | through the Gateway only                | [`ion04/crafting-service`](https://hub.docker.com/r/ion04/crafting-service)             | Vornicescu Ion                  |
| Zombie       | through the Gateway only                | [`susanito88/zombie-service`](https://hub.docker.com/r/susanito88/zombie-service)       | Magla Alexandru                 |
| Resource     | through the Gateway only                | [`susanito88/resource-service`](https://hub.docker.com/r/susanito88/resource-service)   | Magla Alexandru                 |
| Exam         | through the Gateway only                | [`gheorghe2973/exam-service`](https://hub.docker.com/r/gheorghe2973/exam-service)       | Gurschi Gheorghe                |
| World        | through the Gateway only                | [`gheorghe2973/world-service`](https://hub.docker.com/r/gheorghe2973/world-service)     | Gurschi Gheorghe                |
| Player       | through the Gateway only                | [`adrianburduja/player-service`](https://hub.docker.com/r/adrianburduja/player-service) | Burduja Adrian                  |
| Game                      | <http://localhost:8086>                 | [`adrianburduja/game-service`](https://hub.docker.com/r/adrianburduja/game-service)     | Burduja Adrian                  |
| ETL                       | <http://localhost:8700> (loopback only) | built from [`services/etl-service`](services/etl-service/)                              | Vornicescu Ion                  |
| Data Warehouse | `127.0.0.1:5436`                        | [`postgres`](https://hub.docker.com/_/postgres)                                         | see [ETL Service](#etl-service) |
| Cache (Redis × 3)         | inside the Compose network only         | [`redis`](https://hub.docker.com/_/redis)                                               | see [Response cache](#response-cache) |

The Compose file pins each image to a version tag, so `docker compose up` always
brings up the same build rather than whatever `latest` happens to be.

The Gateway is the entry point: clients talk to it, and it forwards business
requests to the Broker, which selects service replicas. Discovery, Grafana, Game
and the ETL keep a host port as well: Game for its WebSocket connections, the
others for debugging. Base, Crafting, Zombie, Resource, Exam, World and Player
run as two replicas each
(`deploy.replicas` in the Compose file), and replicas cannot share a host port,
so they are only reachable through the Gateway. Each replica registers itself with Discovery
on startup and deregisters on shutdown; the Broker reads the instances from
Discovery and selects an available instance based on load, so replicas can be added or removed with
`docker compose up -d --scale base-api=3` without any other change.
<http://localhost:8500/api/registry/services> lists the registered instances.
Every Exam, World, Zombie and Resource response names the replica that produced
it in `X-Service-Instance`.

Each exposes `GET /api/status` as a health check; the ETL Service exposes
`GET /health` instead. The database ports are bound
to `127.0.0.1` only, so they are reachable for debugging but not from the
network.

### Response cache

Base and Crafting answer `GET /api/bases/{base_id}`, `GET /api/recipes` and `GET /api/recipes/{recipe_id}` from a Redis cache of three nodes, `cache-1`, `cache-2` and `cache-3`, which only the other containers can reach. Exam answers its course catalogue, question bank and achievement list from the same nodes, and World every piece of the campus map, so `GET /api/worlds/{world_id}/map` comes from Redis after the first request. Every service shards its keys over the three by consistent hashing: every key has one node, the same for both replicas, and when a node stops only its keys move to the next node until it is back. The keys start with the service's name (`exam:`, `world:`), so the services sharing the nodes never read each other's entries. Both replicas of a service share its entries; a write clears the entries it changes (World clears all of its entries, because the pieces of the map depend on each other), and every entry also expires after `CACHE_TTL_SECONDS` (60 by default). Redis only speeds reads up: with the nodes stopped, the services read their databases as before. The *Cache* section of each service's README lists what is cached and what clears it.

### Zombie and Resource storage

Zombie `5.0.0` and Resource `5.1.0` use three-node PostgreSQL/repmgr clusters and the shared Redis nodes. Their GET caches use consistent hashing; `X-Cache`/`X-Cache-Shard` show the result. A transactional UUID invalidates cached data across API replicas; Redis outages fall back to PostgreSQL. ETL follows the writable primary. Publish/merge the service releases before deploying these CPR image tags.

Set the new `*_POSTGRES_ADMIN_PASSWORD` and `*_REPMGR_PASSWORD` values from `.env.example`. The clusters use **new volumes**: migrate old data before switching (see `scripts/import-service-database.sh`); old databases remain under profile `legacy-databases`. Never use `down -v` to migrate. Synchronous replication tolerates one stopped database node; a brief election can fail requests, and network-partition fencing is outside this deployment.

### Testing it

The Postman collections in [`collections/`](collections/) target these ports.
From the terminal:

```bash
npx newman run collections/exam-service/exam-service.postman_collection.json \
  -e collections/exam-service/exam-service.local.postman_environment.json
```

# Service Boundaries

## Player Service

Owns the player's identity, friends and online presence, inventory, player progression (XP), trading between players (including ensuring correctness and making trades across lobbies).

Does not own the item recipes or their acquisition - Crafting Service does; Player Service only receives the items from the Crafting Service after they are crafted.

Does not own the real-time actions state - Game Service does; Game Service tells which stats to update with the corresponding values.

### Endpoints

#### Register Player

`POST /api/players` Description: Creates a new player account.

Request Body:

```json
{
	"username": "alex_faf",
	"email": "alex@utm.md",
	"password": "hunter2"
}
```

Success Response (201 Created):

```json
{
	"player_id": "player-uuid-100",
	"username": "alex_faf"
}
```

#### Login

`POST /api/players/login` Description: Authenticates a player

Request Body:

```json
{
	"username": "alex_faf",
	"password": "hunter2"
}
```

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100"
}
```

#### Get Player Profile

`GET /api/players/{player_id}` Description: Returns identity, progression and presence for a player.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"username": "alex_faf",
	"xp": 1200,
	"level": 5,
	"avatar": "img.png",
	"online_status": "online"
}
```

#### Update Player Profile

`PATCH /api/players/{player_id}` Description: Updates mutable profile fields.

Request Body:

```json
{
	"username": "alex_new",
	"avatar": "avatar-uuid-12"
}
```

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"username": "alex_new",
	"avatar": "avatar-uuid-12"
}
```

#### Delete Player Profile

`DELETE /api/players/{player_id}` Description: Delete the profile of a player

Success Response (204 No Content)

#### Get Friendship Status

`GET /api/players/{player_id}/friends/{other_player_id}` Description: Returns the current relationship state between the two players — friends, a pending request in either direction, or none.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"other_player_id": "player-uuid-103",
	"status": "pending_outgoing",
	"request_id": "friend-req-uuid-501"
}
```

#### List Friends

`GET /api/players/{player_id}/friends` Description: Returns the player's friend list with current presence.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"friends": [
		{
			"player_id": "player-uuid-101",
			"username": "maria_faf",
			"online_status": "in-session"
		}
	]
}
```

#### List Incoming Friend Requests

`GET /api/players/{player_id}/friends/requests` Description: Returns pending friend requests sent _to_ this player by others. Does not include requests this player has sent out.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"items": [
		{
			"request_id": "friend-req-uuid-500",
			"from_player_id": "player-uuid-102",
			"username": "george_faf",
			"status": "pending"
		}
	]
}
```

#### Send Friend Request

`POST /api/players/{player_id}/friends/requests` Description: Sends a friend request to another player.

Request body:

```json
{
	"target_player_id": "friend-uuid-100"
}
```

Success Response (201 Created):

```json
{
	"request_id": "friend-req-uuid-500",
	"status": "pending"
}
```

#### Accept Friend Request

`POST /api/players/{player_id}/friends/requests/{request_id}/accept` Description: Accepts a pending friend request.

Success Response (200 OK):

```json
{
	"request_id": "friend-req-uuid-500",
	"status": "accepted"
}
```

#### Remove Friend

`DELETE /api/players/{player_id}/friends/{friend_id}` Description: Removes an existing friend relationship.

Success Response (204 No Content)

#### Update Presence

`PATCH /api/players/{player_id}/presence` Description: Updates the player's online status. Called internally on connect/disconnect/session start.

Request Body:

```json
{
	"status": "in-session"
}
```

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"online_status": "in-session"
}
```

#### Get Inventory

`GET /api/players/{player_id}/inventory` Description: Returns the player's owned consumables and cosmetic items.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"count": 1,
	"items": [
		{
			"item_id": "item-uuid-700",
			"type": "consumable",
			"name": "Energy Drink",
			"quantity": 2
		}
	]
}
```

#### Grant Item to Inventory

`POST /api/players/{player_id}/inventory/items` Description: Grants an item to the player's inventory. Called by the Crafting Service once an item finishes crafting. The `event_id` is a unique identifier for the granting event; sending the same event multiple times doesn't result in compounding quantity.

Request Body:

```json
{
	"item_id": "item-uuid-701",
	"quantity": 1,
	"event_id": "craft-uuid-800"
}
```

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"item_id": "item-uuid-701",
	"quantity": 3
}
```

#### Submit an event that affects player progression

`POST /api/players/{player_id}/progression-events` Description: Submits an event that alters a player's progression. The `event_id` is a unique identifier for said event; sending the same event multiple times doesn't result in compounding change.

Request Body:

```json
{
	"xp_delta": 150,
	"reason": "gathering_action_completed",
	"event_id": "action-uuid-300"
}
```

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-100",
	"xp": 1350,
	"level": 5,
	"leveled_up": false
}
```

#### Propose Trade

`POST /api/trades` Description: Creates a trade offer between two players, including across lobbies.

Request Body:

```json
{
	"from_player_id": "player-uuid-100",
	"to_player_id": "player-uuid-101",
	"offered_item_ids": ["item-uuid-700"],
	"requested_item_ids": ["item-uuid-702"]
}
```

Success Response (201 Created):

```json
{
	"trade_id": "trade-uuid-900",
	"status": "pending"
}
```

#### Accept Trade

`POST /api/trades/{trade_id}/accept` Description: Verifies ownership of all offered/requested items and performs the transfer atomically. Returns `409 Conflict` if either party no longer owns the listed items.

Success Response (200 OK):

```json
{
	"trade_id": "trade-uuid-900",
	"status": "completed"
}
```

#### Decline Trade

`POST /api/trades/{trade_id}/decline` Description: Cancels a pending trade offer.

Success Response (200 OK):

```json
{
	"trade_id": "trade-uuid-900",
	"status": "declined"
}
```

#### Get Trade

`GET /api/trades/{trade_id}` Description: Returns the current state of a trade.

Success Response (200 OK):

```json
{
	"trade_id": "trade-uuid-900",
	"from_player_id": "player-uuid-100",
	"to_player_id": "player-uuid-101",
	"offered_item_ids": ["item-uuid-700"],
	"requested_item_ids": ["item-uuid-702"],
	"status": "completed"
}
```

## Game Service

Owns the active sessions, the day-night cycle, session timers and timed events, the spawning and short-lived behavior of Zombies during a cycle.

Does not own players inventory or progress - Player Service does; Game service can ask for the players current state.

Does not own the state of the map - World Service does; Game Service requests changes (clear room, barricade room) and reads current state via query. It holds no local copy, so there's one source of truth.

Does not own the state of the base - Base Service does; Game Service triggers the repair/upgrade timed action, Base Service validates and applies the resulting persistent change.

Does not own resource quantities - Resource Service does; Game Service only runs the timer for a gathering action, Resource Service validates and applies the resulting resource change once it completes.

Does not own the exam system - Exam Service does; Game Service can request exams.

Does not own the configuration of zombies - Zombie Service does; Game Service can query the Zombie Service for configurations.

### Endpoints

#### Create Session

`POST /api/sessions` Description: Creates a new session/lobby on a given map.

Request Body:

```json
{
	"host_player_id": "player-uuid-100",
	"map_id": "world-uuid-100"
}
```

Success Response (201 Created):

```json
{
	"session_id": "session-uuid-200",
	"status": "lobby"
}
```

#### Join Session

`POST /api/sessions/{session_id}/join` Description: Adds a player to an existing lobby.

Request Body:

```json
{
	"player_id": "player-uuid-101"
}
```

Success Response (200 OK):

```json
{
	"session_id": "session-uuid-200",
	"player_ids": ["player-uuid-100", "player-uuid-101"]
}
```

#### Get Session State

`GET /api/sessions/{session_id}` Description: Returns the current cycle, timer and participants for a session.

Success Response (200 OK):

```json
{
	"session_id": "session-uuid-200",
	"cycle": "day",
	"time_remaining_seconds": 240,
	"player_ids": ["player-uuid-100", "player-uuid-101"],
	"status": "active"
}
```

#### Start Timed Action

`POST /api/sessions/{session_id}/actions` Description: Starts a timed player action (chop, scavenge, clear room, barricade, repair). Progress is delivered over the session's WebSocket connection.

Request Body:

```json
{
	"player_id": "player-uuid-100",
	"type": "scavenge",
	"target_room_id": "room-uuid-204"
}
```

Success Response (202 Accepted):

```json
{
	"action_id": "action-uuid-300",
	"duration_seconds": 300,
	"status": "in-progress"
}
```

#### Get Action Status

`GET /api/sessions/{session_id}/actions/{action_id}` Description: Polls the status of a timed action.

Success Response (200 OK):

```json
{
	"action_id": "action-uuid-300",
	"status": "in-progress",
	"remaining_seconds": 180
}
```

#### Cancel Action

`DELETE /api/sessions/{session_id}/actions/{action_id}` Description: Cancels an in-progress action before it completes.

Success Response (200 OK):

```json
{
	"action_id": "action-uuid-300",
	"status": "cancelled"
}
```

#### List Active Zombies

`GET /api/sessions/{session_id}/zombies` Description: Returns zombies currently spawned for this session's cycle. This state is short-lived and owned by the Game Service, unlike zombie type definitions which belong to the Zombie Service.

Success Response (200 OK):

```json
{
	"session_id": "session-uuid-200",
	"count": 1,
	"zombies": [
		{
			"zombie_id": "zombie-uuid-400",
			"type": "professor",
			"room_id": "room-uuid-204",
			"health": 80
		}
	]
}
```

### Live Session Updates

`WS /api/sessions/{session_id}/live` Description: Server-pushed events for real-time gameplay progress.

Event `action.completed`:

```json
{
	"action_id": "action-uuid-300",
	"player_id": "player-uuid-100",
	"type": "scavenge"
}
```

Event `zombie.spawned`:

```json
{
	"zombie_id": "zombie-uuid-400",
	"type": "tourist",
	"room_id": "room-uuid-205"
}
```

Event `zombie.attack`:

```json
{
	"zombie_id": "zombie-uuid-400",
	"target_player_id": "player-uuid-100"
}
```

Event `cycle.changed`:

```json
{
	"cycle": "night"
}
```

Event `session.ended`:

```json
{
	"result": "survived"
}
```

## Exam Service

Owns exam definitions, the static question bank, exam attempts, scores, pass/fail
results, per-course progress, grades, achievements and diploma milestones.

Does not own player identity, XP or levels - Player Service owns them; Exam Service
publishes `achievement_unlocked`, and Player Service applies the reward itself.

Does not own the player's inventory - Player Service owns it; rewards travel as event
payloads and are never written directly by Exam Service.

Does not own the campus map or wing unlocking - World Service owns it; Exam Service
publishes `exam_passed` and World Service decides which section to generate.

Does not own encounters, the day/night cycle or action timers - Game Service owns them;
Game Service synchronously requests an exam when a player meets a Professor Zombie.

Does not own zombie definitions or behaviour - Zombie Service owns them; Exam Service
never contacts it, since Game Service mediates the whole encounter.

### Endpoints

#### Start an Exam Attempt

`POST /api/exams/attempts` Description: Starts an exam for a player who encountered a Professor Zombie. Called by the Game Service. Idempotent by `encounter_id`. Payload:

```json
{
	"player_id": "player-uuid-123",
	"game_session_id": "session-uuid-456",
	"encounter_id": "encounter-uuid-789",
	"course_id": "math_analysis"
}
```

Success Response (201 Created):

```json
{
	"attempt_id": "attempt-uuid-001",
	"player_id": "player-uuid-123",
	"course_id": "math_analysis",
	"status": "in_progress",
	"time_limit_seconds": 300,
	"pass_threshold": 0.6,
	"questions": [
		{
			"question_id": "question-uuid-011",
			"text": "What is the derivative of x^2?",
			"options": [
				{ "option_id": "option-uuid-a", "text": "2x" },
				{ "option_id": "option-uuid-b", "text": "x" }
			]
		}
	],
	"started_at": "2026-09-08T14:32:00Z"
}
```

Error Responses: `404 Not Found` — no exam available for this player. `409 Conflict` — player already has an attempt in progress.

#### Get Attempt State

`GET /api/exams/attempts/{attempt_id}` Description: Returns the current state of an attempt, without the correct answers.

Success Response (200 OK):

```json
{
	"attempt_id": "attempt-uuid-001",
	"player_id": "player-uuid-123",
	"course_id": "math_analysis",
	"status": "in_progress",
	"answered_count": 3,
	"total_questions": 5,
	"remaining_seconds": 142,
	"started_at": "2026-09-08T14:32:00Z"
}
```

#### Submit an Answer

`POST /api/exams/attempts/{attempt_id}/answers` Description: Records one answer. A repeated answer to the same question overwrites the previous one. Payload:

```json
{
	"question_id": "question-uuid-011",
	"option_id": "option-uuid-a"
}
```

Success Response (202 Accepted):

```json
{
	"question_id": "question-uuid-011",
	"recorded": true,
	"answered_count": 4,
	"total_questions": 5
}
```

Error Responses: `409 Conflict` — attempt already submitted or expired. `422 Unprocessable Entity` — question does not belong to this attempt.

#### Finish the Exam

`POST /api/exams/attempts/{attempt_id}/submit` Description: Finalises the attempt, computes the score and publishes the resulting events. Idempotent — a second call returns the stored result. A passed attempt is closed together with its section unlock in the World Service through a two-phase commit (Lab 5): Exam is the coordinator, World the participant, and the steps travel through the Broker. Both databases change, or neither does.

Success Response (200 OK):

```json
{
	"attempt_id": "attempt-uuid-001",
	"player_id": "player-uuid-123",
	"course_id": "math_analysis",
	"score": 0.8,
	"correct_answers": 4,
	"total_questions": 5,
	"passed": true,
	"attempts_remaining": 2,
	"achievements_unlocked": ["survived_the_pumpkin"],
	"submitted_at": "2026-09-08T14:36:12Z"
}
```

Error Responses: `409 Conflict` — the attempt was cancelled, or is being submitted right now (status `committing`). `503 Service Unavailable` — the World Service could not prepare the unlock; nothing changed, the attempt is still `in_progress`, and the call can be repeated.

#### Get Academic Progress

`GET /api/players/{player_id}/progress` Description: Returns the player's academic progression. Consumed by the client and by the Crafting Service for exam-gated recipes.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-123",
	"passed_count": 3,
	"total_courses": 8,
	"courses": [
		{
			"course_id": "math_analysis",
			"name": "Mathematical Analysis",
			"status": "passed",
			"best_score": 0.8,
			"attempts_used": 1,
			"attempts_remaining": 2
		}
	]
}
```

#### Get Achievements

`GET /api/players/{player_id}/achievements` Description: Returns the achievements unlocked by the player.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-123",
	"achievements": [
		{
			"achievement_id": "survived_the_pumpkin",
			"name": "Survived the Pumpkin",
			"unlocked_at": "2026-09-08T14:36:12Z"
		}
	]
}
```

#### Cancel an Exam Attempt

`DELETE /api/exams/attempts/{attempt_id}` Description: Cancels an attempt that is still in progress, for when the encounter ends before the player finishes. A cancelled attempt does not count against the course's attempt limit.

Success Response (204 No Content): no body.

Error Responses: `404 Not Found` — unknown attempt. `409 Conflict` — the attempt was already submitted.

#### Service Status

`GET /api/status` Description: Health check. Used by the other services and by the Compose health check.

Success Response (200 OK):

```json
{
	"service": "exam",
	"status": "ok",
	"instance_id": "3f2a9c1d7b44",
	"uptime_seconds": 1234,
	"database": "ok",
	"load": { "active_tasks": 12, "max_concurrent_tasks": 64 }
}
```

`instance_id` is the replica that answered. `load` is read by the Discovery
Service to raise `load_critical`. When rqlite does not answer, the response is
`503 Service Unavailable` with `status: unavailable` and `database: unreachable`.

#### Endpoint Index

`GET /api` Description: Lists every endpoint the service serves, grouped, with a one-line summary each. The index is generated from the same table the routes are registered from, so it cannot drift from what the service does. The root path redirects here.

Success Response (200 OK):

```json
{
	"service": "exam",
	"description": "Owns exam definitions, the question bank, attempts, scores, academic progress and achievements.",
	"repository": "https://github.com/Gheorghe2973/exam-service",
	"groups": [
		{
			"group": "Exam attempts",
			"endpoints": [{ "method": "POST", "path": "/api/exams/attempts", "summary": "Start an attempt, idempotent by encounter_id" }]
		}
	]
}
```

#### Administrative Endpoints

The service also exposes CRUD over the data it owns: courses (`/api/courses`), the question bank (`/api/courses/{course_id}/questions` and `/api/questions/{question_id}`) and the achievement catalogue (`/api/achievements`). No other service calls these — they exist to seed and maintain the exam content — so they are listed at `GET /api` rather than spelled out here.

## World Service

Owns the persistent campus map, room types, resource node placement, zombie spawn
points and their configuration, section unlock state and procedural generation rules.

Does not own resource quantities or transactions - Resource Service owns them; World
Service publishes `section_unlocked` and Resource Service creates the economy entries
for the new nodes.

Does not own what players have built - Base Service owns it; Base Service references
room identifiers, while World Service stores no construction state at all.

Does not own zombie stats or behaviour - Zombie Service owns them; World Service stores
only zombie type references inside spawn points, which Game Service resolves.

Does not own game sessions, timers or action progress - Game Service owns them; Game
Service synchronously queries rooms, resource nodes and spawn points when needed.

Does not own the academic rules that trigger unlocking - Exam Service owns them; World
Service consumes `exam_passed` and applies its own mapping, idempotent by attempt.

### Endpoints

#### Get the Campus Map

`GET /api/worlds/{world_id}/map` Description: Returns the full topology. Query parameter `unlocked` (boolean, defaults to `true`) filters locked sections.

Success Response (200 OK):

```json
{
	"world_id": "world-uuid-100",
	"version": 7,
	"rooms": [
		{
			"room_id": "room-uuid-201",
			"name": "FAF Cab",
			"type": "fafcab",
			"section_id": "section-uuid-301",
			"floor": 3,
			"unlocked": true,
			"adjacent_room_ids": ["room-uuid-202", "room-uuid-203"]
		}
	]
}
```

#### List Rooms

`GET /api/worlds/{world_id}/rooms` Description: Returns rooms filtered by `type`, `unlocked` or `section_id`. Used by the Game Service to determine where actions are possible.

Success Response (200 OK):

```json
{
	"world_id": "world-uuid-100",
	"count": 12,
	"rooms": [
		{
			"room_id": "room-uuid-204",
			"name": "Library",
			"type": "library",
			"section_id": "section-uuid-301",
			"floor": 2,
			"unlocked": true,
			"adjacent_room_ids": ["room-uuid-205"]
		}
	]
}
```

#### Get Resource Nodes in a Room

`GET /api/rooms/{room_id}/resource-nodes` Description: Returns node placement and regeneration configuration. Current quantities belong to the Resource Service.

Success Response (200 OK):

```json
{
	"room_id": "room-uuid-204",
	"nodes": [
		{
			"node_id": "node-uuid-401",
			"resource_type": "paper",
			"regen_rate_per_minute": 2,
			"max_capacity": 50
		}
	]
}
```

Error Responses: `404 Not Found` — unknown or still locked room.

#### Get Spawn Points in a Room

`GET /api/rooms/{room_id}/spawn-points` Description: Returns the spawn configuration for a room. Zombie statistics and behaviour belong to the Zombie Service.

Success Response (200 OK):

```json
{
	"room_id": "room-uuid-204",
	"spawn_points": [
		{
			"spawn_point_id": "spawn-uuid-501",
			"zombie_type_ids": ["zombie-type-uuid-601"],
			"density": 3,
			"active_during_cycle": "night"
		}
	]
}
```

#### List Sections

`GET /api/worlds/{world_id}/sections` Description: Returns all sections of the university and their unlock state.

Success Response (200 OK):

```json
{
	"world_id": "world-uuid-100",
	"sections": [
		{
			"section_id": "section-uuid-302",
			"name": "East Wing",
			"unlocked": false,
			"unlocked_by": null,
			"room_count": 6
		}
	]
}
```

#### Unlock a Section

`POST /api/worlds/{world_id}/sections/unlock` Description: Administrative path for unlocking a section. The normal flow is the `exam_passed` event. Idempotent by `trigger_id`. Payload:

```json
{
	"trigger_id": "attempt-uuid-001",
	"course_id": "math_analysis"
}
```

Success Response (201 Created):

```json
{
	"section_id": "section-uuid-302",
	"name": "East Wing",
	"already_unlocked": false,
	"rooms": [
		{
			"room_id": "room-uuid-210",
			"name": "Chemistry Lab",
			"type": "laboratory",
			"floor": 4,
			"unlocked": true,
			"adjacent_room_ids": ["room-uuid-211"]
		}
	]
}
```

Success Response (200 OK): the section was already unlocked, `already_unlocked` is `true`.

#### Two-phase commit (internal)

World's side of the two-phase commit that closes a passed exam (Lab 5). The routes are under `/internal`, which the Gateway does not route; the Exam Service calls them through the Broker, as `/send/world/internal/unlock-transactions/...`. Every step is idempotent, and the unlock's trigger is the attempt ID, so a section is unlocked once per attempt.

| Endpoint | Does | Answers |
| -------- | ---- | ------- |
| `POST /internal/unlock-transactions` | Prepare: checks the world, finds the section the course opens and holds the unlock (the yes vote) | `200` prepared; `404` unknown world, `409` already aborted (no votes) |
| `POST /internal/unlock-transactions/{transaction_id}/commit` | Unlocks the section and publishes `section-unlocked` | `200` committed; `404` never prepared, `409` aborted |
| `POST /internal/unlock-transactions/{transaction_id}/abort` | Drops the unlock; an unknown transaction is recorded as aborted, so a late prepare is refused | `200` aborted; `409` already committed |
| `GET /internal/unlock-transactions/{transaction_id}` | Where the transaction stands | `200`; `404` |

Prepare payload:

```json
{
	"transaction_id": "5c4ad6bf-dd6b-413a-8bbb-fef89c8925d2",
	"trigger_id": "attempt-uuid-001",
	"course_id": "operating_systems"
}
```

Every route answers with the transaction:

```json
{
	"transaction_id": "5c4ad6bf-dd6b-413a-8bbb-fef89c8925d2",
	"trigger_id": "attempt-uuid-001",
	"world_id": "utm_campus",
	"course_id": "operating_systems",
	"section_id": "section_north",
	"state": "prepared",
	"updated_at": "2026-11-23T22:16:34Z"
}
```

A section or world held by a prepared transaction cannot be deleted (`409 Conflict`) until the Exam Service decides.

#### Consume `exam_passed`

Not an HTTP endpoint. The Message Broker delivers the `exam-passed` topic to a World replica over gRPC (`Subscriber.Deliver`, port 50051); each replica subscribes by naming the topic in its Discovery registration. The payload is the one documented under [Events](#events).

The event names no world, because which campus a passed exam expands is the World Service's decision rather than the Exam Service's. `DEFAULT_WORLD_ID` picks it.

Applying it is idempotent by `attempt_id`, which is stored as the unlock trigger, so a redelivered event expands nothing a second time.

The answer is `Ack.ok`. `true` settles the event: this delivery generated the section, the trigger had been seen before, or the course expands no section — passing an exam that opens no wing is ordinary. `false` asks the Broker to deliver it again: the payload is unreadable or misses `attempt_id` or `course_id`, or something transient failed. An event refused three times moves to the Broker's dead letter channel.

#### Endpoint Index

`GET /api` Description: Lists every endpoint the service serves, grouped, with a one-line summary each. Generated from the same table the routes are registered from, so it cannot drift from what the service does. The root path redirects here.

#### Administrative Endpoints

The service also exposes CRUD over the map it owns: worlds (`/api/worlds`), sections (`/api/worlds/{world_id}/sections` and `/api/sections/{section_id}`), rooms, resource nodes and spawn points. No other service calls these — they exist to author and maintain the campus — so they are listed at `GET /api` rather than spelled out here.

#### Service Status

`GET /api/status` Description: Health check.

Success Response (200 OK):

```json
{
	"service": "world",
	"status": "ok",
	"instance_id": "8c41e07a2d19",
	"uptime_seconds": 1234,
	"database": "ok",
	"load": { "active_tasks": 12, "max_concurrent_tasks": 64 }
}
```

Same fields and the same `503` as the Exam Service's status.

---

## Events

### How they travel today

Events go through the **Message Broker** over gRPC. A publisher calls
`Broker.Publish` with a topic and a payload and knows nothing about who
receives it. A consumer subscribes by naming the topic when it registers with
Discovery, and the Broker delivers to one of its replicas with
`Subscriber.Deliver` on the gRPC port 50051.

| Event                  | Topic                  | Published by     | Consumed by                                                     |
| ---------------------- | ---------------------- | ---------------- | --------------------------------------------------------------- |
| `exam_passed`          | `exam-passed`          | Exam Service     | World Service, Crafting Service                                 |
| `achievement_unlocked` | `achievement-unlocked` | Exam Service     | Player Service, not subscribed yet                              |
| `section_unlocked`     | `section-unlocked`     | World Service    | Resource Service, Base Service; Game Service not subscribed yet |
| `kiki_reward_granted`  | `kiki-reward-granted`  | Base Service     | Player Service, not subscribed yet                              |
| `item_crafted`         | `item-crafted`         | Crafting Service | Player Service, not subscribed yet                              |

Topics are hyphenated because Discovery accepts only lowercase letters, digits
and hyphens in a topic name; the payloads below are unchanged.

Publishers find the Broker through one variable:

| Service                     | Variable                                                     |
| --------------------------- | ------------------------------------------------------------ |
| Exam, World, Base, Crafting | `BROKER_GRPC_ADDR` (`broker:50050` in the shared deployment) |

Publishing never blocks the response that caused it: a submitted exam returns
its score immediately and the events go out behind it. Each event is offered to
the Broker up to three times. Once the Broker has acknowledged it, its durable
queue owns the delivery: it retries, and an event refused three times moves to
the dead letter channel (`GET http://localhost:8600/dead-letters`).

Base and Crafting publish inside the request instead: they wait for the
Broker's acknowledgement and answer `503`/`504` when it does not come, and
repeating the request with the same key publishes the same event again.

Delivery is at least once, so the same event can arrive twice. Every event
carries a key its consumer deduplicates by, so a second delivery has no second
effect. An event published to a topic nobody is subscribed to at that moment is
acknowledged and dropped by the Broker.

#### `exam_passed`

Published by the Exam Service, consumed by the World Service and by the Crafting Service (which logs it). Applied idempotently by `attempt_id`, so a duplicated delivery generates no second section.

```json
{
	"event_id": "event-uuid-701",
	"attempt_id": "attempt-uuid-001",
	"player_id": "player-uuid-123",
	"course_id": "math_analysis",
	"exam_type": "final",
	"occurred_at": "2026-09-08T14:36:12Z"
}
```

#### `achievement_unlocked`

Published by the Exam Service, consumed by the Player Service, which applies the reward itself.

```json
{
	"event_id": "event-uuid-702",
	"player_id": "player-uuid-123",
	"achievement_id": "survived_the_pumpkin",
	"rewards": [{ "type": "xp", "value": 500 }],
	"occurred_at": "2026-09-08T14:36:12Z"
}
```

#### `section_unlocked`

Published by the World Service, consumed by the Resource Service (which creates the economy entries for the new nodes) and by the Base Service (which logs it). The Game Service is meant to invalidate its map cache on it, but is not subscribed yet.

```json
{
	"event_id": "event-uuid-703",
	"world_id": "world-uuid-100",
	"section_id": "section-uuid-302",
	"trigger_id": "attempt-uuid-001",
	"rooms": [{ "room_id": "room-uuid-210", "type": "laboratory" }],
	"resource_nodes": [{ "node_id": "node-uuid-410", "room_id": "room-uuid-210", "resource_type": "metal" }],
	"occurred_at": "2026-09-08T14:37:02Z"
}
```

#### `kiki_reward_granted`

Published by the Base Service on every Kiki reward, for the Player Service to add the item; the Player Service is not subscribed yet. Base records the reward only once the Broker acknowledges the event. `event_id` is the reward's id, so a repeated interaction publishes the same pending reward under the same key and Player can deduplicate by it.

```json
{
	"event_id": "reward-uuid-601",
	"player_id": "player-uuid-123",
	"item_id": "kiki_booster",
	"quantity": 1,
	"occurred_at": "2026-11-12T10:14:30.512Z"
}
```

#### `item_crafted`

Published by the Crafting Service on every successful craft, for the Player Service to add the item; the Player Service is not subscribed yet. `event_id` is the craft's `idempotency_key`, so a craft repeated with the same key publishes under the same key and Player can deduplicate by it.

```json
{
	"event_id": "craft-uuid-801",
	"player_id": "player-uuid-123",
	"item_id": "item-uuid-901",
	"item_type": "barricade_kit",
	"quantity": 1,
	"occurred_at": "2026-11-12T10:14:30.512Z"
}
```

## Zombie Service

Owns zombie type definitions, per-type combat and behavior stats (health, speed, attack strength, perception radius), special abilities, the Professor/Tourist zombie categories, and custom zombie variants.

Does not own live/active zombie instances or their in-session behavior - Game Service does; Zombie Service exposes configuration data via query, and Game Service spawns and controls entities using it for the duration of a cycle.

Does not own spawn locations or spawn timing - Game Service does, in coordination with World Service's spawn points; Zombie Service only supplies which zombie types are eligible to be spawned when asked.

Does not own exam encounters triggered by Professor Zombies - Exam Service does; Game Service mediates the encounter and only reads zombie behavior data from Zombie Service beforehand.

### Endpoints

#### List Zombie Types

`GET /api/zombies/types` Description: Returns zombie configurations available to the Game Service. Query parameters `category` and `active` can filter the results.

Success Response (200 OK):

```json
{
	"count": 2,
	"zombie_types": [
		{
			"zombie_type_id": "zombie-type-uuid-601",
			"name": "Professor Zombie",
			"category": "professor",
			"health": 120,
			"speed": 1.2,
			"attack_strength": 18,
			"perception_radius": 14,
			"abilities": ["exam_encounter"],
			"active": true
		}
	]
}
```

#### Get Zombie Type

`GET /api/zombies/types/{zombie_type_id}` Description: Returns the complete configuration for one zombie type, including combat stats and special abilities.

Success Response (200 OK):

```json
{
	"zombie_type_id": "zombie-type-uuid-601",
	"name": "Professor Zombie",
	"category": "professor",
	"health": 120,
	"speed": 1.2,
	"attack_strength": 18,
	"perception_radius": 14,
	"abilities": ["exam_encounter"],
	"active": true
}
```

Error Responses: `404 Not Found` - unknown zombie type.

#### Create a Zombie Type

`POST /api/zombies/types` Description: Creates a custom zombie variant. The type is available for spawning after validation. Payload:

```json
{
	"name": "Fast Tourist",
	"category": "tourist",
	"health": 80,
	"speed": 2.1,
	"attack_strength": 12,
	"perception_radius": 10,
	"abilities": ["sprint"]
}
```

Success Response (201 Created):

```json
{
	"zombie_type_id": "zombie-type-uuid-602",
	"name": "Fast Tourist",
	"category": "tourist",
	"health": 80,
	"speed": 2.1,
	"attack_strength": 12,
	"perception_radius": 10,
	"abilities": ["sprint"],
	"active": true
}
```

Error Responses: `422 Unprocessable Entity` - invalid stats or unsupported ability.

#### Update a Zombie Type

`PUT /api/zombies/types/{zombie_type_id}` replaces the type's configuration using the same fields as creation, including the optional `active` flag (defaults to `true`). Returns `200 OK` with the updated type, `404 Not Found` for an unknown type, or `422 Unprocessable Entity` for invalid data.

#### Delete a Zombie Type

`DELETE /api/zombies/types/{zombie_type_id}` returns `204 No Content` on deletion or `404 Not Found` for an unknown type.

#### Service Status

`GET /api/status` Description: Health check.

Success Response (200 OK):

```json
{ "service": "zombie", "status": "ok", "uptime_seconds": 1234 }
```

### Deployment and testing

The shared Compose file runs `susanito88/zombie-service:4.0.1` as two replicas behind the Gateway (`http://localhost:8000`), sharing one PostgreSQL database and persistent volume. It sets `Database__ApplyMigrationsOnStartup: "true"`, so EF Core applies migrations before the API starts; no manual table creation is needed on a fresh database.

Import the [Zombie Postman collection](collections/zombie-service/zombie-service.postman_collection.json) and run its requests in collection order. Its `baseUrl` defaults to the Gateway, `http://localhost:8000`; the collection generates identifiers for the run. It covers type CRUD and validation. Game Service still owns live zombie instances and spawning; these requests exercise the configuration API directly.

## Resource Service

Owns resource types and quantities (wood, metal, paper, food), which node/player they belong to, validation and application of resource changes, and consumption for barricading, upgrading, crafting and feeding Kiki.

Does not own the physical map or resource node placement - World Service does; Resource Service references nodes by ID and holds no geography of its own.

Does not own gathering action timers or the decision that an action has completed - Game Service does; Game Service raises a completion event once the timer finishes, and Resource Service validates and applies the resulting change idempotently, so reconnects or duplicate events can't award resources twice.

Does not own crafting recipes or the crafting operation itself - Crafting Service does; Crafting Service requests validation/deduction of the required resources from Resource Service when a recipe is executed.

Does not own new resource nodes created by map expansion - World Service decides the expansion; Resource Service consumes `section_unlocked` and creates the economy entries for the newly available nodes itself.

### Endpoints

#### Get Player Resources

`GET /api/players/{player_id}/resources` Description: Returns the current resource quantities owned by a player.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-123",
	"resources": [
		{ "resource_type": "wood", "quantity": 24 },
		{ "resource_type": "metal", "quantity": 8 },
		{ "resource_type": "paper", "quantity": 12 },
		{ "resource_type": "food", "quantity": 5 }
	]
}
```

#### List Resource Nodes

`GET /api/resource-nodes` returns `200 OK` with `count` and a `resource_nodes` array. The list includes unavailable nodes; fetching an unavailable node individually returns `404 Not Found`.

#### Create and Update Resource Nodes

`POST /api/resource-nodes` creates a node; `PUT /api/resource-nodes/{node_id}` updates one. Both accept:

```json
{
	"node_id": "node-uuid-410",
	"resource_type": "metal",
	"quantity": 18,
	"max_capacity": 50,
	"available": true
}
```

Supported resource types are `wood`, `metal`, `paper`, and `food`. Capacity must be positive and quantity must be between zero and capacity. For updates, `node_id` must match the URL.

Creation returns `201 Created`; updates return `200 OK`, both with the node state. Invalid data returns `422 Unprocessable Entity`, duplicate creation returns `409 Conflict`, and updating an unknown node returns `404 Not Found`. These administrative endpoints prepare economy data for testing; World Service still owns physical node placement.

#### Delete a Resource Node

`DELETE /api/resource-nodes/{node_id}` returns `204 No Content` on deletion or `404 Not Found` for an unknown node.

#### Get Resource Node State

`GET /api/resource-nodes/{node_id}` Description: Returns the current quantity and capacity for a resource node. Placement and regeneration configuration belong to the World Service.

Success Response (200 OK):

```json
{
	"node_id": "node-uuid-410",
	"resource_type": "metal",
	"quantity": 18,
	"max_capacity": 50,
	"available": true
}
```

Error Responses: `404 Not Found` - unknown or unavailable resource node.

#### Apply Gathering Result

`POST /api/resource-transactions` Description: Applies the result of a completed gathering action. The Game Service owns the timer; this operation is idempotent by `action_id`. Payload:

```json
{
	"action_id": "gather-action-uuid-801",
	"player_id": "player-uuid-123",
	"node_id": "node-uuid-410",
	"resource_type": "metal",
	"quantity": 3
}
```

Success Response (200 OK):

```json
{
	"action_id": "gather-action-uuid-801",
	"applied": true,
	"player_id": "player-uuid-123",
	"resource_type": "metal",
	"quantity_added": 3,
	"player_quantity": 11,
	"node_quantity": 15
}
```

Error Responses: `409 Conflict` - action already applied or node is depleted. `422 Unprocessable Entity` - resource type or quantity is invalid.

#### Consume Resources

`POST /api/resource-transactions/consume` Description: Validates and deducts resources for crafting, barricading, upgrading or feeding Kiki. The operation is idempotent by `transaction_id`. Payload:

```json
{
	"transaction_id": "craft-transaction-uuid-901",
	"player_id": "player-uuid-123",
	"reason": "crafting",
	"items": [
		{ "resource_type": "wood", "quantity": 5 },
		{ "resource_type": "metal", "quantity": 2 }
	]
}
```

Success Response (200 OK):

```json
{
	"transaction_id": "craft-transaction-uuid-901",
	"consumed": true,
	"player_id": "player-uuid-123",
	"remaining": {
		"wood": 19,
		"metal": 6
	}
}
```

Error Responses: `409 Conflict` - transaction already applied. `422 Unprocessable Entity` - insufficient resources.

#### Prepare Resource Consumption (Lab 5)

`POST /api/resource-transactions/prepare` accepts the same JSON payload as `consume`.
It reserves resources without deducting the stored balance. Both `prepare` and
`consume` use available stock: stored stock minus all active reservations.

```json
{
  "transaction_id": "craft-transaction-uuid-901",
  "player_id": "player-uuid-123",
  "reason": "crafting",
  "items": [{ "resource_type": "wood", "quantity": 5 }, { "resource_type": "metal", "quantity": 2 }]
}
```

`200 OK`:

```json
{"transaction_id":"craft-transaction-uuid-901","state":"prepared","player_id":"player-uuid-123"}
```

- An identical retry while prepared returns the same response without reserving again; item order is ignored.
- `409`: ID already committed/aborted/used by consume, or reused with a different player, reason or items.
- `422`: insufficient available resources or invalid payload. Nothing is reserved; a corrected request can retry the ID.

#### Commit Prepared Resource Consumption (Lab 5)

`POST /api/resource-transactions/{transaction_id}/commit`, no body.

`200 OK`:

```json
{"transaction_id":"craft-transaction-uuid-901","state":"committed","remaining":{"wood":19,"metal":6,"paper":0,"food":0}}
```

Deduction and the terminal decision are atomic. Repeated commits return the saved
first response, even if later operations change the player's balance. The remaining
map reports stored stock, includes all four supported resource types, and is not an
available-stock calculation. `404`: no reservation exists. `409`: ID is aborted.

#### Abort Resource Reservation (Lab 5)

`POST /api/resource-transactions/{transaction_id}/abort`, no body.

`200 OK`:

```json
{"transaction_id":"craft-transaction-uuid-901","state":"aborted"}
```

Releases the reservation without deducting anything. Repeated aborts succeed.
An unknown ID is persisted as an aborted tombstone; a delayed prepare then receives
`409`. Aborting a committed reservation or an ID already applied by `consume`
returns `409` (an immediate consume is already committed).

Reservations, terminal decisions and commit response snapshots are persisted in
PostgreSQL (`resource_reservations`) and survive replica/container restarts.
There is **no automatic expiry**. Base/Crafting's coordinator owns the durable
commit/abort decision and crash recovery. The service's existing PostgreSQL advisory
transaction lock serializes all writes across replicas, including prepare, consume,
commit and abort; no database transaction stays open between HTTP requests. This is
the Resource participant for the agreed application-level two-phase protocol, not a
complete cross-service coordinator or PostgreSQL `PREPARE TRANSACTION` implementation.

Existing `consume` retains its immediate deduction, response and duplicate-409
behavior, while respecting reserved stock and rejecting reservation IDs. Player
balance GETs still report stored stock. Coordinators must use globally unique IDs
and retry the same decision after ambiguous network failures. Do not delete terminal
records while late requests can still arrive. A lost coordinator can leave resources
reserved indefinitely; recovery is the coordinator's responsibility.

#### Receive a Section Unlocked Event

The internal HTTP compatibility endpoint `POST /api/events/section-unlocked` (not exposed by Gateway) accepts the `section_unlocked` payload documented in [Events](#events). It validates the node-to-room references and creates the resource nodes in one database transaction. Success returns `200 OK`:

```json
{
	"event_id": "event-uuid-703",
	"applied": true,
	"nodes_created": 1
}
```

A previously applied `event_id` or an existing node ID returns `409 Conflict`; an invalid payload returns `422 Unprocessable Entity`. A failed operation does not partially create nodes. Because the event contract has no starting stock or capacity fields, new nodes currently use placeholder values of quantity `0` and capacity `50`.

This HTTP endpoint is available for simulated World events through Postman. In the shared Compose file the real World events reach Resource through the Broker over gRPC (see [Events](#events)).

#### Service Status

`GET /api/status` Description: Health check.

Success Response (200 OK):

```json
{ "service": "resource", "status": "ok", "uptime_seconds": 1234 }
```

### Deployment and testing

The shared Compose file runs `susanito88/resource-service:4.0.0` as two replicas behind the Gateway (`http://localhost:8000`), sharing one PostgreSQL database and persistent volume. It sets `Database__ApplyMigrationsOnStartup: "true"`, so EF Core applies migrations before the API starts; no manual table creation is needed on a fresh database.

Import the [Resource Postman collection](collections/resource-service/resource-service.postman_collection.json) and run its requests in collection order. Its `baseUrl` defaults to the Gateway, `http://localhost:8000`; the collection generates identifiers for the run. It covers node CRUD, gathering, consumption, duplicate operations and validation. Section-unlocked delivery now has a separate Broker gRPC demo in [the collection guide](collections/resource-service/README.md). The HTTP gathering/consumption calls still simulate peer requests; they do not demonstrate full integration with Game, Crafting or Base. Player IDs are accepted without checking Player Service.

## Base Service

Owns the player's survival base state, barricade levels, facility upgrades, storage capacity, and base decorations/upgrades.

Does not own the campus geography (rooms, corridors, zones) - World Service owns it; Base Service queries World Service to confirm which rooms are eligible for base expansion, but only tracks what has been built/changed within that geography.

Does not own resource quantities - Resource Service owns them; Base Service requests validation/deduction of resources when a player spends them on reinforcing, barricading, or upgrading.

Does not own player inventory - Player Service owns it; any items or rewards a player receives (e.g. through Kiki) are transferred there.

### Endpoints

Every endpoint is reached through the Gateway. A call to another service that cannot be completed answers `503 service_unavailable`, `504 upstream_timeout` or `502 upstream_error`.

#### Create Base

`POST /api/bases`
Description: Creates a base for a player, seeded with one starter room (barricade level 0) and one starter facility (`crafting_station`, level 1). `world_room_id` is World Service's id of the room the base starts in; it is checked against World when the room is reinforced, not here.

Payload:

```json
{ "player_id": "player-uuid-123", "world_room_id": "room_library" }
```

Success Response (201 Created): same shape as [Get Base State](#get-base-state), with a `Location` header.

Error Responses: `400 Bad Request` — `world_room_id` is missing.

#### Get Base State

`GET /api/bases/{base_id}`
Description: Returns the full current state of a player's base. Answered from the [response cache](#response-cache); every change to the base clears its entry.

Success Response (200 OK):

```json
{
	"base_id": "base-uuid-001",
	"player_id": "player-uuid-123",
	"defense_score": 42,
	"storage_capacity": 100,
	"rooms": [
		{
			"room_id": "room-uuid-201",
			"world_room_id": "room_library",
			"upgrade_level": 2,
			"barricade_level": 1
		}
	],
	"facilities": [{ "facility_id": "facility-uuid-301", "type": "crafting_station", "level": 1 }]
}
```

Error Responses: `404 Not Found` — no base exists with this id.

#### Update Base

`PUT /api/bases/{base_id}`
Description: Updates the base's own fields. Rooms and facilities change only through their endpoints below.

Payload:

```json
{ "storage_capacity": 150 }
```

Success Response (200 OK): same shape as [Get Base State](#get-base-state).

Error Responses: `404 Not Found` — unknown base.

#### Delete Base

`DELETE /api/bases/{base_id}`
Description: Deletes the base with its rooms, facilities and Kiki reward history.

Success Response: `204 No Content`. Error Responses: `404 Not Found` — unknown base.

#### Reinforce a Room's Barricade

`POST /api/bases/{base_id}/rooms/{room_id}/reinforce`
Description: Raises a room's barricade (max level **5**). Base asks World Service whether the room is unlocked, then takes the resources in the Resource Service and saves the new level as one [two-phase commit](#two-phase-commit-reinforce): either both change or neither does. Idempotent by `request_id`.

Payload:

```json
{
	"request_id": "request-uuid-501",
	"target_barricade_level": 2
}
```

Success Response (200 OK):

```json
{
	"room_id": "room-uuid-201",
	"barricade_level": 2,
	"resources_spent": { "wood": 20, "metal_scraps": 10 }
}
```

A repeat of the same `request_id` answers `200` with the current level and `"resources_spent": {}`, and charges nothing.

Error Responses: `404 Not Found` — unknown base or room. `409 Conflict` — `insufficient_resources` (also for a target not above the current level or above 5), `room_not_eligible` (World reports the room as locked), or `transaction_conflict` (another request changed the room meanwhile; read the base and repeat).

```json
{ "error": "insufficient_resources", "message": "insufficient resources for this action", "required": { "wood": 20, "metal_scraps": 10 } }
```

#### Upgrade a Facility

`POST /api/bases/{base_id}/facilities/{facility_id}/upgrade`
Description: Raises a facility one level (max level **10**), paid for in the Resource Service. Through the Gateway this request is a [saga](#facility-upgrade-saga) run by the Message Broker: Base raises the level, Resource charges the player, and when the charge is refused the level is lowered again.

Success Response (200 OK):

```json
{
	"facility_id": "facility-uuid-301",
	"type": "crafting_station",
	"level": 2,
	"resources_spent": { "metal_scraps": 15, "paper": 5 }
}
```

Success Response (202 Accepted) — the saga could not finish within `SAGA_WAIT_SECONDS` (a step is being retried); it goes on in the background:

```json
{
	"saga_id": "0f8e5c1a-3c3a-4a55-9f62-0b7f5f8a2d10",
	"state": "running",
	"status_url": "/api/bases/base-uuid-001/facilities/facility-uuid-301/upgrades/0f8e5c1a-3c3a-4a55-9f62-0b7f5f8a2d10"
}
```

Error Responses: `404 Not Found` — unknown base or facility. `409 Conflict` — `insufficient_resources`: the player cannot pay (the level was raised and lowered again by the compensation), or the facility is at level 10.

#### Get a Facility Upgrade

`GET /api/bases/{base_id}/facilities/{facility_id}/upgrades/{saga_id}`
Description: Where an upgrade saga stands: the `status_url` of a `202 Accepted`. Answered by the Message Broker, which coordinates the saga; Base is not called.

Success Response (200 OK):

```json
{
	"saga_id": "0f8e5c1a-3c3a-4a55-9f62-0b7f5f8a2d10",
	"type": "facility-upgrade",
	"state": "compensated",
	"step": "revert",
	"attempts": 2,
	"created_at": 1796297547.897161,
	"updated_at": 1796297555.3561645,
	"result": {
		"status": 409,
		"body": { "error": "insufficient_resources", "message": "insufficient resources for this action", "required": { "metal_scraps": 15, "paper": 5 } }
	}
}
```

`state` is `running`, `compensating`, `completed`, `compensated` or `failed` (the first step was refused, nothing changed). `result` is present once the saga has finished: the status and body the upgrade request answers. Times are Unix seconds.

Error Responses: `404 Not Found` — `saga_not_found`: no such saga for this base and facility.

#### Trigger Kiki Interaction

`POST /api/bases/{base_id}/kiki/interact`
Description: Triggers a random reward interaction with Kiki, granted to the base's owner: Base publishes it as a `kiki_reward_granted` event for the Player Service to apply; Player is not subscribed yet (see [Events](#events)). Cooldown: **60 seconds** per base, shared by every replica.

Success Response (200 OK):

```json
{
	"reward_type": "booster",
	"reward_id": "reward-uuid-601",
	"granted_to": "player-uuid-123"
}
```

Error Responses: `429 Too Many Requests` — `cooldown_active`, with a `Retry-After` header in seconds.

#### Service Status

`GET /api/status`
Description: Health check, read by Discovery. Not reachable through the Gateway, which answers `/api/status` itself.

Success Response (200 OK):

```json
{
	"service": "base",
	"status": "ok",
	"uptime_seconds": 1234,
	"load": { "active_tasks": 12, "max_concurrent_tasks": 100 }
}
```

#### Two-phase commit (reinforce)

A reinforce changes two databases, Resource's (the resources) and Base's (the barricade). Base is the coordinator; the steps to Resource go through the Broker as `/send/resource/...`.

```text
Base (coordinator)                     Resource Service              Base database
  phase 1 -- POST /api/resource-transactions/prepare --> reserve resources (vote)
          -- UPDATE room and base; PREPARE TRANSACTION ----------------------> (vote)
  phase 2 -- COMMIT PREPARED -------------------------------------------------->
          -- POST /api/resource-transactions/{transaction_id}/commit --> deduct
  a "no" in phase 1 (422, no answer, timeout):
          -- ROLLBACK PREPARED and POST .../{transaction_id}/abort: nothing changes
```

Every attempt is logged in Base's `ReinforceTransactions` table, so a replica that stops mid-way is finished by the recovery (every 10 seconds): an attempt without a decision is rolled back, a decided one is committed. Prepared transactions are replicated to the standbys and survive a database failover.

#### Facility upgrade saga

The Broker is the coordinator: it keeps every saga in SQLite, retries a step that gets no answer and continues after a restart. Base provides the two steps it needs under `/internal`, which the Gateway does not route; the Broker calls them as `/send/base/internal/...`. Both are keyed by the saga id, so a repeated step changes nothing the second time.

```text
Broker (coordinator)
  1.  POST /internal/facility-upgrades                  Base: level +1, answers the cost
  2.  POST /api/resource-transactions/consume           Resource: charges the player (transaction_id = saga id)
      refused (422) -->
  1'. POST /internal/facility-upgrades/{saga_id}/revert Base: level -1
```

| Endpoint | Does | Answers |
| -------- | ---- | ------- |
| `POST /internal/facility-upgrades` | Step 1: raises the facility one level | `200` applied (also for a repeat); `404` unknown base or facility; `409` `insufficient_resources` at level 10, `saga_step_reverted` when the saga was already compensated |
| `POST /internal/facility-upgrades/{saga_id}/revert` | Compensation: lowers the level again (never below 1) | `200` reverted, never refused; a revert of a saga never applied is recorded, so a late apply is refused |

Apply payload:

```json
{ "saga_id": "saga-uuid-901", "base_id": "base-uuid-001", "facility_id": "facility-uuid-301" }
```

Both routes answer with the step (`state` is `applied` or `reverted`):

```json
{
	"saga_id": "saga-uuid-901",
	"state": "applied",
	"base_id": "base-uuid-001",
	"facility_id": "facility-uuid-301",
	"player_id": "player-uuid-123",
	"type": "crafting_station",
	"from_level": 1,
	"level": 2,
	"resources_cost": { "metal_scraps": 15, "paper": 5 },
	"resource_items": [
		{ "resource_type": "metal", "quantity": 15 },
		{ "resource_type": "paper", "quantity": 5 }
	]
}
```

`resource_items` is the cost in Resource Service's names, the body of the Broker's charge step.

---

## Crafting Service

Owns recipe definitions (required inputs, output item), recipe unlock conditions, and the atomic crafting operation (validating materials and executing the craft).

Does not own resource quantities - Resource Service owns them; Crafting Service validates and deducts required materials through it before crafting.

Does not own the player's inventory - Player Service owns it; crafted objects are transferred there once the craft succeeds.

Does not own exam/level/unlock progress - Exam Service and Player Service own it; Crafting Service checks against it to determine if a recipe is available to a player.

### Endpoints

Every endpoint is reached through the Gateway. Recipes are the resource this service owns outright, so they are exposed as full CRUD. A call to another service that cannot be completed answers `503 service_unavailable`, `504 upstream_timeout` or `502 upstream_error`.

#### Create Recipe

`POST /api/recipes`
Description: Registers a new recipe. Names are unique; `unlock_condition` is optional and defaults to `none`.

Payload:

```json
{
	"name": "barricade_kit",
	"inputs": [
		{ "resource": "wood", "amount": 10 },
		{ "resource": "metal_scraps", "amount": 5 }
	],
	"output": { "item": "barricade_kit", "quantity": 1 },
	"unlock_condition": { "type": "exam_passed", "course_id": "math_analysis" }
}
```

| `unlock_condition.type` | Extra field | Meaning                                    |
| ----------------------- | ----------- | ------------------------------------------ |
| `none`                  | —           | Available to every player                  |
| `exam_passed`           | `course_id` | Requires a passed exam for that course     |
| `level_reached`         | `level`     | Requires the player to have reached a level |

Success Response (201 Created): the recipe, in the shape of [Get Recipe Detail](#get-recipe-detail), with a `Location` header.

Error Responses: `400 Bad Request` — `invalid_recipe` (missing name or output, no inputs, a resource listed twice, an amount or quantity below 1, a condition without its extra field). `409 Conflict` — `duplicate_recipe_name`.

#### List Recipes

`GET /api/recipes`
Description: Returns every recipe, ordered by name. Answered from the [response cache](#response-cache); creating, changing or deleting a recipe clears it.

Success Response (200 OK):

```json
{
	"recipes": [
		{
			"recipe_id": "recipe-uuid-701",
			"name": "barricade_kit",
			"inputs": [{ "resource": "wood", "amount": 10 }],
			"output": { "item": "barricade_kit", "quantity": 1 },
			"unlock_condition": { "type": "none", "course_id": null, "level": null }
		}
	]
}
```

#### List Available Recipes for a Player

`GET /api/players/{player_id}/recipes/available`
Description: Returns recipes currently unlocked for the given player, after checking exam/level conditions against the Exam and Player Services. Entries leave out `unlock_condition`. Never cached, because the answer depends on progress other services own.

Success Response (200 OK):

```json
{
	"player_id": "player-uuid-123",
	"recipes": [
		{
			"recipe_id": "recipe-uuid-701",
			"name": "barricade_kit",
			"inputs": [
				{ "resource": "wood", "amount": 10 },
				{ "resource": "metal_scraps", "amount": 5 }
			],
			"output": { "item": "barricade_kit", "quantity": 1 }
		}
	]
}
```

#### Get Recipe Detail

`GET /api/recipes/{recipe_id}`
Description: Returns full detail of a single recipe, including its unlock condition. Answered from the [response cache](#response-cache); changing or deleting the recipe clears its entry.

Success Response (200 OK):

```json
{
	"recipe_id": "recipe-uuid-702",
	"name": "exam_cheat_sheet",
	"inputs": [
		{ "resource": "paper", "amount": 5 },
		{ "resource": "wood", "amount": 2 }
	],
	"output": { "item": "exam_cheat_sheet", "quantity": 1 },
	"unlock_condition": { "type": "exam_passed", "course_id": "math_analysis", "level": null }
}
```

Error Responses: `404 Not Found` — `recipe_not_found`.

#### Update Recipe

`PUT /api/recipes/{recipe_id}`
Description: Updates a recipe. Every field is optional and only the ones supplied change; `inputs` replaces the whole list.

Payload:

```json
{
	"name": "reinforced_barricade_kit",
	"inputs": [{ "resource": "wood", "amount": 20 }],
	"output": { "item": "reinforced_barricade_kit", "quantity": 2 },
	"unlock_condition": { "type": "level_reached", "level": 5 }
}
```

Success Response (200 OK): the updated recipe.

Error Responses: `400 Bad Request` — `invalid_recipe`. `404 Not Found` — `recipe_not_found`. `409 Conflict` — `duplicate_recipe_name`.

#### Delete Recipe

`DELETE /api/recipes/{recipe_id}`
Description: Deletes a recipe and its inputs.

Success Response: `204 No Content`. Error Responses: `404 Not Found` — `recipe_not_found`.

#### Craft an Item

`POST /api/crafting/craft`
Description: Crafts an item. Validates the unlock condition, then takes the materials in the Resource Service and records the craft here as one [two-phase commit](#two-phase-commit-craft): either both change or neither does. Then publishes the item as an `item_crafted` event for the Player Service to apply; Player is not subscribed yet (see [Events](#events)). Idempotent by `idempotency_key`, so retries or reconnects can't double-craft; a key whose craft was refused is not recorded and can be sent again.

Payload:

```json
{
	"player_id": "player-uuid-123",
	"recipe_id": "recipe-uuid-701",
	"idempotency_key": "craft-uuid-801"
}
```

Success Response (201 Created):

```json
{
	"craft_id": "craft-uuid-801",
	"item_granted": { "item_id": "item-uuid-901", "type": "barricade_kit" },
	"resources_spent": { "wood": 10, "metal_scraps": 5 },
	"crafted_at": "2026-09-09T10:12:00Z"
}
```

Success Response (200 OK) — duplicate request, same `idempotency_key`:

```json
{ "craft_id": "craft-uuid-801", "status": "already_processed" }
```

Error Responses: `400 Bad Request` — `invalid_craft_request` (missing `player_id`, `recipe_id` or `idempotency_key`). `404 Not Found` — `recipe_not_found` or `player_not_found`. `409 Conflict` — `recipe_locked` or `insufficient_resources`.

```json
{ "error": "recipe_locked", "reason": "exam_not_passed", "required_course_id": "math_analysis" }
```

A `level_reached` lock answers `"reason": "level_too_low"` with `required_level` instead of `required_course_id`.

#### Service Status

`GET /api/status`
Description: Health check, read by Discovery. Not reachable through the Gateway, which answers `/api/status` itself.

Success Response (200 OK):

```json
{
	"service": "crafting",
	"status": "ok",
	"uptime_seconds": 1234,
	"load": { "active_tasks": 12, "max_concurrent_tasks": 100 }
}
```

#### Two-phase commit (craft)

A craft changes two databases, Resource's (the materials) and Crafting's (the craft record). Crafting is the coordinator; the steps to Resource go through the Broker as `/send/resource/...`.

```text
Crafting (coordinator)                 Resource Service              Crafting database
  phase 1 -- POST /api/resource-transactions/prepare --> reserve materials (vote)
          -- INSERT craft record; PREPARE TRANSACTION -----------------------> (vote)
  phase 2 -- COMMIT PREPARED -------------------------------------------------->
          -- POST /api/resource-transactions/{transaction_id}/commit --> deduct
          -- publish item-crafted
  a "no" in phase 1 (422, no answer, timeout):
          -- ROLLBACK PREPARED and POST .../{transaction_id}/abort: nothing changes
```

Every attempt is logged in Crafting's `CraftTransactions` table, so a replica that stops mid-way is finished by the recovery (every 10 seconds): an attempt without a decision is rolled back, a decided one is committed and its event published. Prepared transactions are replicated to the standbys and survive a database failover.

## ETL Service

Owns the Data Warehouse (`warehouse-db`, Postgres): it extracts the rows of all
eight service databases (Base, Crafting, Zombie and Resource on Postgres; Game,
Player, Exam and World on rqlite), transforms them and loads them into the
warehouse. It runs once at startup, then every `ETL_INTERVAL_SECONDS` (60 by
default), and on demand through `POST /run`.

Does not own any game data - every service still owns its own database. The ETL
only reads them, over a read-only transaction on Postgres and rqlite's read
endpoint, and never writes back. Player emails and passwords are not copied.

The warehouse has two schemas:

- `dw`: one table per entity or event, keyed by the id it has in its source, so a
  repeated run updates rows instead of duplicating them. Dimensions:
  `dim_player`, `dim_base`, `dim_recipe`, `dim_course`, `dim_zombie_type`,
  `dim_world_room`. Facts: `fact_craft`, `fact_kiki_reward`,
  `fact_exam_attempt`, `fact_game_session`. Snapshot:
  `snapshot_player_resource`. Every id is `TEXT`, so tables from different
  services join on `player_id`.
- `etl`: `etl.runs`, one row per source and run, with its status, the rows it
  loaded and the error when it failed.

Each source loads in its own transaction: a source whose database is down is
recorded as `failed` and retried on the next run, while the others still load.

### Endpoints

#### Run the ETL

`POST /run`
Description: Runs the ETL for every source now and waits for it to finish. A run
already in progress finishes first.

Success Response (200 OK):

```json
{
	"results": [
		{ "source": "base", "status": "ok", "rows_loaded": 2, "error": null },
		{ "source": "zombie", "status": "failed", "rows_loaded": 0, "error": "zombie: connection refused" }
	]
}
```

#### Service Status

`GET /health`
Description: Health check. A source database being down does not fail it; that
is reported per run in `etl.runs`.

Success Response (200 OK):

```json
{ "status": "ok" }
```

# Technologies and Communication patterns

## Player Service

### Go Programming language:

\+ Great concurrency and synchronization model. Satisfies the requirement of having atomic trading.

\+ Goroutines enable small but frequent updates to the state in a concurrent context. Satisfies updating player progression via calls from various services.

\+ Has battle tested libraries for working with SQL. Satisfies the requirement of having persistent storage for player's information.

\- Does not provide automatic/guaranteed protections against data races. A risk for the CRUD-heavy nature of the service.

### rqlite:

\+ Raft-replicated cluster — the database survives a node going down, giving horizontal fault-tolerance that a single embedded database can't.

\+ SQL/relational model with full ACID transactions. The join-heavy player↔friends↔inventory↔trades shape and the atomic trade requirement both map directly onto standard SQL.

\+ HTTP API — no database driver or C library dependency, just standard HTTP calls from Go.

\- Writes funnel through a single Raft leader node — serialized, with a network/consensus round-trip added on every write.

\- As deployed (one rqlite container per service, no replica nodes), the cluster has no quorum to fail over to. All of the network/consensus overhead is paid on every write without the fault-tolerance benefit being realized.

## Game Service

### Go Programming language:

\+ Goroutines are cheap enough to run one per active timer/WebSocket connection. They can work with many sessions running several parallel timers each (chop, scavenge, barricade...).

\+ Non-blocking I/O via goroutines lets it delegate calls to World, Resource, Base, Exam and Zombie Service concurrently.

\+ Low memory overhead per goroutine means many concurrent sessions/timers can run at the same time.

\- Concurrency primitives are low-level (goroutines + channels/mutexes). Game Service has the most shared mutable state (session, cycle, active zombies) of any service in the project.

\- Goroutines/timers tied to a session must be explicitly cancelled (`context.Context`) on disconnect or session end. Risks leaking goroutines.

### rqlite:

\+ Cluster-level durability for session history and results that must survive a restart.

\+ HTTP API, no CGO or driver dependency.

\- Every write that does hit rqlite still costs a network round-trip and Raft commit before it's acknowledged. Since only the genuinely durable data (session history, results) goes through it, this cost is paid rarely rather than on every action — but it's still real overhead on the writes that do occur, compared to a local write.

\- Same single-node problem as Player Service: no quorum means no actual fail-over benefit is being realized from the replication model.

## Exam Service

### Go Programming language:

\+ Cheap goroutines and `context.WithTimeout` express per-attempt exam timers. Satisfies expiring attempts server-side while many run in parallel.

\+ Low per-request overhead and no warm-up. Satisfies keeping the blocking Professor Zombie encounter fast.

\+ Same language as Player and Game Services, our main callers. Shared DTOs remove contract drift.

\- Verbose error handling. Every idempotency branch becomes an explicit check.

\- No mature ORM. All SQL is written by hand.

### rqlite:

\+ SQLite's dialect behind a network server. Satisfies the requirement of a DBMS running in its own container and reached over the network, which embedded SQLite cannot meet.

\+ Statements batched into one request apply atomically. Satisfies closing the attempt, storing the score and recording achievements together.

\+ Data is small and bounded: a static question bank plus one semester of attempts. Satisfies the per-service database requirement without operational weight.

\+ Runs as a cluster of three nodes (`exam-db`, `exam-db-2`, `exam-db-3`) with Raft replication: every node keeps a full copy, and when the leader stops the other two elect a new one within seconds. The service is given every node and follows the leader, so it keeps answering through the failover.

\- No interactive transactions: `BEGIN`/`COMMIT` across requests is undefined. Every multi-step write either fits in one batch or is made idempotent instead, which is why attempts are keyed by `encounter_id`.

\- Three database containers instead of one, and every write waits until two of the three nodes have it. With two nodes down there is no majority and the database stops answering until one is back.

\- The Go client is not `database/sql`, so the repository layer departs from the usual Go idiom.

## World Service

### Go Programming language:

\+ Handles high request rates on modest hardware. Satisfies serving map queries on every cycle tick, our heaviest read path.

\+ Procedural generation runs in a goroutine while handlers keep serving. Satisfies unlocking a wing without freezing the map.

\+ Single static binary, no runtime dependency. Satisfies fast startup during a demo.

\- Same verbosity cost as above.

\- Nested map responses are tedious to build without record syntax.

### rqlite:

\+ SQLite's dialect behind a network server. Satisfies the requirement of a DBMS running in its own container and reached over the network, which embedded SQLite cannot meet.

\+ The map is read-heavy and write-rare, changing only on unlock. Tunable read consistency lets map queries be served without paying for the strictest guarantee on every tick.

\+ A section's rooms, adjacency, nodes and spawn points insert as one batched request, applied atomically and keyed by `trigger_id`. Satisfies idempotent event consumption.

\+ Runs as a cluster of three nodes (`world-db`, `world-db-2`, `world-db-3`) with Raft replication: every node keeps a full copy, and when the leader stops the other two elect a new one within seconds. The service is given every node and follows the leader, so it keeps answering through the failover.

\- No interactive transactions: `BEGIN`/`COMMIT` across requests is undefined. Unlocking is written as a single batch instead, and replays are caught by the stored `trigger_id`.

\- Three database containers instead of one, and every write waits until two of the three nodes have it. With two nodes down there is no majority and the database stops answering until one is back.

\- No graph traversal. Pathfinding, if needed later, lives in application code.

## Base Service

### C# Programming language:

\+ Async/await gives clean, non-blocking I/O for the calls Base Service fans out on every action (Resource Service for validation/deduction, World Service for room eligibility).

\+ Strong static typing catches mismatched state transitions (e.g. applying a barricade upgrade to a room that doesn't exist yet) at compile time rather than at runtime. Satisfies the CRUD-and-validation-heavy nature of the service.

\- Heavier runtime and slower cold start, though not significant for a request-driven service.

\- More verbose dependency setup (DI container, EF Core context registration).

PostgreSQL:

\+ Runs as a cluster of three nodes (`base-db-1` to `base-db-3`) with streaming replication: one primary takes the writes and two standbys keep a copy. repmgr promotes a standby when the primary stops answering, and the old primary rejoins as a standby once it is back.

\+ Base follows the new primary without code: its connection string lists the three nodes with `Target Session Attributes=primary`, so Npgsql connects to whichever node accepts writes.

\+ ACID transactions across related tables (base, rooms, barricades, facilities) let a single upgrade update several fields as one atomic unit, rather than building atomicity by hand.

\+ Relational model with foreign keys (cascading deletes) fits the base → rooms → facilities/barricades hierarchy directly, and EF Core + Npgsql give strongly-typed migrations and querying.

\- Three database containers instead of one, and a failover is not instant: writes fail for about 15 seconds until a standby is promoted.

## Crafting Service

### C# Programming language:

\+ Database transactions via EF Core map cleanly onto the "validate → deduct → grant" sequence the crafting operation must perform atomically. Satisfies the atomicity requirement for crafting.

\+ Strong typing on recipe definitions (inputs, outputs, unlock conditions) reduces the risk of a malformed recipe silently consuming resources without granting an item.

\- Idempotency (via `idempotency_key`) has to be handled explicitly at the application layer — no built-in equivalent to Go's lightweight per-request goroutine isolation, so retried requests need a deliberate dedup check against stored craft records.

\- Slower cold start, though not significant for a synchronous, low-frequency operation like crafting.

PostgreSQL:

\+ ACID transactions guarantee the craft operation is genuinely all-or-nothing: if granting the item fails after resources were deducted, the transaction rolls back cleanly instead of leaving the player short on materials with nothing to show for it.

\+ Runs as a cluster of three nodes (`crafting-db-1` to `crafting-db-3`) with streaming replication and repmgr failover, the same way as Base; Crafting connects to whichever node is the primary.

\+ Unique constraint on `idempotency_key` per craft record gives duplicate-request protection at the schema level, and MVCC lets concurrent craft attempts from different players proceed without serializing on a single writer lock.

\- Three database containers instead of one, and a failover is not instant: writes fail for about 15 seconds until a standby is promoted.

\- Some operational overhead (connection pooling, migrations against a running server) that an embedded engine wouldn't need, though not significant at this data volume.

## Zombie Service

### C# Programming language:

\+ Strong static typing and built-in enums map naturally onto zombie categories (Professor/Tourist) and ability sets. Satisfies keeping type/category definitions validated at compile time rather than by runtime string checks.

\+ Records and pattern matching keep read-heavy DTO code (type definitions, stat blocks) compact. Satisfies a service that is mostly CRUD over a fairly static configuration table.

\+ ASP.NET Core's minimal APIs plus EF Core give a fast path from a small, well-defined schema (zombie types) to a working REST surface. Satisfies the service's small footprint — a handful of endpoints over one core entity.

\- Larger runtime/startup footprint than a static Go binary. Not a meaningful cost here since Zombie Service is queried occasionally (not on every cycle tick like World Service), so startup/latency overhead is not on a hot path.

PostgreSQL:

\+ Runs as its own container via Docker Compose, keeping deployment consistent with the rest of the team's services while decoupling the database from the API process.

\+ The dataset is small and rarely written (zombie type definitions are configured once, then mostly read). MVCC means reads (Game Service querying eligible types) are never blocked by an admin writing a new/updated type — no need for WAL-mode-style workarounds.

\+ Native array and JSON/JSONB column types let `abilities` be stored and queried as structured data directly, rather than a serialized string parsed in application code.

\- Requires a separate database process/container, unlike an embedded engine — unnecessary operational overhead for a dataset this small and mostly static, though it keeps deployment consistent with the rest of the stack.

## Resource Service

### C# Programming language:

\+ Database transactions via EF Core map directly onto the idempotency requirement: wrapping "check if `action_id`/`transaction_id` was already processed" + "apply the change" in one transaction is straightforward and readable. Satisfies never awarding resources twice on a duplicated completion event.

\+ Strong typing on quantity fields (using `int`/`decimal` with domain wrapper types) reduces the risk of silent unit/type errors when many other services (Game, Crafting, Base) send quantity payloads into this service.

\+ Same language/runtime as Zombie Service lets us share validation and DTO code between our two services, reducing duplicated boilerplate within the sub-team.

\- Higher per-request overhead than Go under very high concurrency. Acceptable since Resource Service's write volume is bounded by the number of concurrent timed actions across active sessions, not by raw request-per-second traffic.

PostgreSQL:

\+ ACID transactions give the idempotency requirement a built-in mechanism: a unique constraint on `action_id`/`transaction_id` plus a single transaction covering the check-and-apply step, rather than building atomicity by hand.

\+ Runs as its own container via Docker Compose, keeping deployment simplicity consistent with the rest of the stack while isolating Resource Service's data from the other services.

\+ MVCC lets reads (players/other services checking balances) proceed without blocking on a gather/consume write being committed, and concurrent gather-completion/consume calls from different players don't serialize behind a single writer lock — a meaningful advantage since Resource Service is one of the more write-heavy services in the system.

\- Requires a separate database process/container, unlike an embedded engine — slightly more operational setup, though it leaves room for horizontal read scaling or connection pooling later if write volume grows.

## Communication Patterns

### Synchronous REST over HTTP (JSON)

\+ The caller needs the answer before it can continue. Satisfies the Professor Zombie encounter, where Game Service blocks until Exam Service returns the questions, and the map queries Game Service issues on every cycle tick.

\+ Language-neutral contract. Satisfies the two-language requirement — our Go and C# services share nothing but the JSON payloads defined above.

\+ Request/response maps directly onto ownership boundaries. A service that needs data it does not own asks the owner for it, so there is one source of truth and no local copies to keep in sync.

\- Temporal coupling: the callee must be up at the moment of the call. A World Service restart makes Game Service's room queries fail.

\- The caller must know the callee's address. Adding a consumer means changing the caller.

### Asynchronous event-driven pub/sub

\+ One publisher, several consumers, none of them known to the publisher. Satisfies `section_unlocked`, consumed by both Resource Service (creates the economy entries) and Base Service (logs it) — World Service calls neither.

\+ The publisher does not wait for the outcome. Satisfies closing an exam attempt fast: the score is returned to the player immediately, while unlocking a wing and awarding XP happen afterwards.

\+ Events survive a consumer being down. Satisfies not losing an `exam_passed` because World Service happened to be restarting.

\- At-least-once delivery means events can arrive twice. Every consumer must deduplicate, which is why `exam_passed` carries `attempt_id` and Resource deduplicates `section_unlocked` by `event_id`.

\- Eventual consistency. There is a window in which the exam is passed but the new wing does not exist yet.

\- Harder to debug. A failure surfaces in the consumer's logs, far from the publisher.

### WebSockets

\+ Server-initiated push over a single connection. Satisfies delivering progress for actions that run for minutes (chop for 10, scavenge for 5) without the client polling.

\+ One connection carries every session event. Satisfies `action.completed`, `zombie.spawned`, `zombie.attack` and `cycle.changed` arriving in order on the same channel.

\- Stateful connections. Game Service must cancel the goroutines and timers bound to a session on disconnect, or they leak.

\- Only Game Service needs it. Exam and World Service stay request/response, since nothing they own changes without someone asking.

# Contribution rules

## Branch structure

- `main` — production/deployable, protected
- `dev` — integration branch, protected
- `feature/*`, `fix/*`, `chore/*` — personal work branches, unprotected, branched from and merged back into `dev`

## Ruleset: `main`

| Setting                                             | Value                               |
| --------------------------------------------------- | ----------------------------------- |
| Target branches                                     | `main` (by pattern)                 |
| Require a pull request before merging               | On — 1 required approval            |
| Dismiss stale approvals on new commits              | On                                  |
| Require approval of the most recent reviewable push | On                                  |
| Require conversation resolution before merging      | On                                  |
| Restrict deletions                                  | On                                  |
| Block force pushes                                  | On                                  |
| Bypass list                                         | Empty — no one bypasses these rules |

## Ruleset: `dev`

| Setting                                             | Value                    |
| --------------------------------------------------- | ------------------------ |
| Target branches                                     | `dev` (by pattern)       |
| Require a pull request before merging               | On — 1 required approval |
| Dismiss stale approvals on new commits              | On                       |
| Require approval of the most recent reviewable push | On                       |
| Require conversation resolution before merging      | On                       |
| Restrict deletions                                  | On                       |
| Block force pushes                                  | On                       |
| Bypass list                                         | Empty                    |

## Merging strategy

- `feature/*`, `fix/*`, `chore/*` → `dev`: **squash and merge**
- `dev` → `main`: **merge commit** (no squash), keeps release history
- Delete the source branch after merge

## Pull request content

Every PR must include:

- **Description** — what changed and why
- **Related issue** — link/ID if applicable
- **Type of change** — feature / fix / chore
- **How it was tested**
- **Checklist**:
    - [ ] Tests added/updated and passing
    - [ ] Self-review done
    - [ ] Docs updated if needed

## Test coverage

- CI runs the test suite on every PR
- Minimum coverage: **80%**
- PRs that drop coverage below the threshold are blocked from merging

## Versioning

- Semantic Versioning (`MAJOR.MINOR.PATCH`)
- Version bumped and tagged on `main` at release time
- `dev` stays on the next `-dev` pre-release version between releases
