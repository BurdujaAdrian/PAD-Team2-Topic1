# Postman Collections

One subfolder per service. Each holds that service's Postman collection (v2.1) and, if needed, a local environment file.

```
collections/
├── base-service/
│   ├── base-service.postman_collection.json
│   └── base-service.local.postman_environment.json
├── crafting-service/
├── discovery-service/
├── exam-service/
├── game-service/
├── player-service/
├── resource-service/
├── world-service/
└── zombie-service/
```

## Import

In Postman (or the VS Code extension): **Import** → select the `*.postman_collection.json` file, and the `*.postman_environment.json` file if there is one. Select the environment in the top-right before sending requests.

## Run from the terminal

```
npx newman run collections/base-service/base-service.postman_collection.json -e collections/base-service/base-service.local.postman_environment.json
```

## Base, Crafting and Discovery

Base and Crafting run as several replicas without a port of their own, so their collections send every request to the Gateway (`baseUrl` = `http://localhost:8000`), which forwards to the Broker for instance selection. The whole stack has to be running (`docker compose up -d` in the CPR). Each collection starts with a **Discovery** folder that checks the instances are registered (`discoveryUrl` = `http://localhost:8500`).

Both end with **Lab 5** folders, before **Cleanup**. **Lab 5 - Cache** writes between two reads and checks the second read is not stale. **Lab 5 - Two-Phase Commit** (Base: reinforce, Crafting: craft) checks that a committed action changes both Resource and the service, and a refused one changes neither. Base's **Lab 5 - Saga (Facility Upgrade)** checks a completed and a compensated upgrade; it reads the sagas from the Broker (`brokerUrl` = `http://localhost:8600`), the only requests in these collections that do not go to the Gateway.

The Discovery collection checks the registry itself and walks a made-up instance through register, refresh, conflict and deregister. Its **Failures** folder reports that instance the way the Broker does when its circuit breaker removes one (`POST /api/registry/instances/{id}/failures`) and checks that Discovery takes it out of rotation but keeps it registered; with Telegram configured, each run sends one alert about `postman-test`. To see which instance answered each request, follow `docker logs -f cpr-broker`.

## Exam and World

Exam and World also run as two replicas without a port of their own, so their collections and environments point at the Gateway (`baseUrl` = `http://localhost:8000`). Both replicas share one database, so a run that creates something through one replica and reads it through the other still passes.

Each collection ends with a **Lab 3 – replicas** folder (`discoveryUrl` = `http://localhost:8500`): it checks that Discovery lists at least two healthy replicas with their load, then sends the same request twice and checks that `X-Service-Instance` identifies the answering replica (load-based routing may choose the same replica again). The folder before it, **Status at baseUrl**, answers with the Gateway's own status when run through the Gateway; a replica's status is what Discovery reports.

```bash
npx newman run collections/exam-service/exam-service.postman_collection.json \
  -e collections/exam-service/exam-service.local.postman_environment.json
```

Lab 5 adds one folder to each. Exam's **Lab 5 – two-phase commit** passes Mathematical Analysis with a fresh player and checks that the attempt is submitted and the East Wing is unlocked in World, the two changes the two-phase commit makes together; it also checks that World's `/internal` routes are not reachable through the Gateway. World's **Lab 5 – two-phase commit (participant)** calls those routes through the Broker (`brokerUrl` = `http://localhost:8600`) and walks one transaction through prepare, abort and the refusals that follow, for a course that opens no section, so the map does not change. Neither folder unlocks the North Wing, which World's *Locked rooms* folder needs locked, so the two collections can run in any order.

## Conventions

- Name files `<service-name>.postman_collection.json`.
- Use a `{{baseUrl}}` variable for the host; never commit credentials or tokens.

## Lab 4 shared integration

Import `lab4/lab4-shared.postman_collection.json`. Defaults are Gateway 8000,
Broker 8600 and Discovery 8500. Set `logToken` locally to the value in your `.env`;
do not save credentials in Git. Run the disposable topic registration and cleanup
requests together. Download logs with Postman's **Send and Download** option.
The Broker now owns balancing/breakers; strict round-robin alternation is no
longer expected. Zombie/Resource business collections retain the Gateway URL.

### Resource gRPC events

The Resource HTTP collection no longer posts World events through Gateway. See
[Resource's gRPC demo guide](resource-service/README.md) and its protobuf message
example for publishing `section-unlocked` to Broker port 50050 and checking the
result through Gateway. The terminal alternative is `python3 scripts/demo_resource_event.py`.
