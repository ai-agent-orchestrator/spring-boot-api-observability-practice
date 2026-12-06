# Spring Boot JPA N+1 Observability Practice

<!-- BACKEND_SERIES:START -->
## Spring Boot Development Series

Related public projects from Java/JDBC foundations through Spring Boot APIs, observability, and applied AI backends, including the Python companion and async-refactor design. **The bold row is this repository.** Every project link opens `main`.

| Focus | Project | What it covers |
| --- | --- | --- |
| Java 21 foundation | [Cafe Order: JDBC/MySQL and Virtual Threads](https://github.com/ai-agent-orchestrator/java21-cafe-order-virtual-thread/tree/main) | Order persistence, JDBC CRUD, foreign keys, and virtual-thread execution traces. |
| JSON request/response | [Spring Boot JSON RequestBody Practice](https://github.com/ai-agent-orchestrator/spring-boot-json-requestbody-practice/tree/main) | JSON-to-record DTO mapping, validation, controller/service separation, and virtual-thread request handling. |
| Error contracts | [Spring Boot API Error Contract Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-error-contract-practice/tree/main) | Predictable JSON errors for validation, business rules, and external API failures, with error codes and trace IDs. |
| Monitoring foundations | [Spring Boot REST API Monitoring Practice](https://github.com/ai-agent-orchestrator/spring-boot-rest-api-monitoring-practice/tree/main) | Actuator and Micrometer metrics, Prometheus collection, and the Grafana/alerting workflow. |
| **JPA N+1 experiment · current project** | **[Spring Boot JPA N+1 Observability Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-observability-practice/tree/main)** | Compare lazy loading with fetch join through Postman, SQL logs, and Prometheus SQL-count metrics. |
| Integrated security observability | [AI Agent Security Observability Lab](https://github.com/ai-agent-orchestrator/ai-agent-security-observability-lab/tree/main) | Develop the N+1 cost-signal baseline into agent behavior metrics, combined risk patterns, and a guardrail-ready policy checker. |
| Spring Boot + React integration | [Legal Procedure Viewer Assignment](https://github.com/ai-agent-orchestrator/legal-procedure-viewer-assignment/tree/main) | Legal reference APIs, a React viewer, JWT access rules, and Postman contracts. |
| Applied AI backend | [Legal AI Intake System](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/tree/main) | Legal intake workflows with layered security, staged cost accounting, failure handling, and an operator dashboard. |
| Python companion | [Legal Intake FastAPI Lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab/tree/main) | FastAPI intake, security actions, and legal marketing workflows alongside the Spring-based projects. |
| Async refactor design | [Spring Boot Virtual Threads + FastAPI asyncio](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor/tree/main) | Design, study notes, and phase specifications for virtual threads, asyncio, timeouts, and concurrency limits. Implementation is separate from this design repository. |

<!-- BACKEND_SERIES:END -->

This repository is a hands-on Spring Boot experiment that proves one backend lesson:

```text
An API response can look correct in Postman,
but the database can still be doing too much hidden work.
```

## Main Result

Postman was used to call two endpoints:

```text
GET /api/n-plus-one-practice/bad
GET /api/n-plus-one-practice/good
```

Both endpoints return a normal-looking API response.

But Prometheus shows a different internal cost:

![N+1 bad vs good SQL statement metric](docs/evidence/n-plus-one/2026-09-17-n-plus-one-bad-vs-good-prometheus.png)

```text
/bad
-> one HTTP request
-> ChatLog list query
-> LAZY User access during DTO conversion
-> repeated User SELECT queries
-> N+1 detected

/good
-> one HTTP request
-> fetch join loads ChatLog and User together
-> repeated User SELECT queries reduced
-> hidden SQL cost improved
```

## What I Actually Tested

The experiment created sample data:

```text
5 PracticeUser rows
5 PracticeChatLog rows
Each ChatLog has @ManyToOne(fetch = LAZY) PracticeUser
```

Then `/bad` used the normal lazy-loading path:

```text
practiceChatLogRepository.findAll()
-> DTO conversion calls chatLog.getUser().getName()
-> Hibernate loads each user one by one
```

Expected SQL pattern:

```sql
select ... from practice_chat_log ...
select ... from practice_user where id=?
select ... from practice_user where id=?
select ... from practice_user where id=?
...
```

Then `/good` used fetch join:

```text
practiceChatLogRepository.findAllWithUser()
-> join fetch loads ChatLog and User together
-> DTO conversion does not trigger repeated user SELECT queries
```

Expected SQL pattern:

```sql
select ...
from practice_chat_log ...
join practice_user ...
```

## Prometheus Query

```promql
sum by(uri) (
  increase(practice_api_sql_statements_total{uri=~"/api/n-plus-one-practice/(bad|good)"}[5m])
)
```

## Why This Matters

Postman proves the API works.

Prometheus proves whether the API is internally expensive.

```text
API success is not enough.
Backend observability must expose hidden internal cost.
```

## Practice Flow

```text
1. Create sample data with Postman
2. Call /bad
3. Check Hibernate SQL logs
4. Check Prometheus SQL statement metric
5. Call /good
6. Compare SQL statement count
```

## APIs

```http
POST /api/n-plus-one-practice/sample-data
GET  /api/n-plus-one-practice/bad
GET  /api/n-plus-one-practice/good
```

## Run

```powershell
.\gradlew.bat bootRun
```

Health check:

```http
GET http://localhost:8080/actuator/health
```

Prometheus endpoint:

```http
GET http://localhost:8080/actuator/prometheus
```

## Portfolio Summary

```text
This project demonstrates JPA N+1 detection with real request testing.
Postman shows the response.
Hibernate SQL logs reveal repeated queries.
Prometheus turns the hidden SQL cost into visible metrics.
Fetch join reduces that cost, and the improvement is measurable.
```
