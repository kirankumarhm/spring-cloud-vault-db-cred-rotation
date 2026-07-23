# spring-cloud-vault-db-cred-rotation (part 1)

A minimal Spring Boot **4** (Java **21**) demo of **HashiCorp Vault dynamic
database credentials** with **live rotation on the HikariCP pool**. This is the
core rotation mechanism; [part 2](https://github.com/kirankumarhm/spring-cloud-vault-db-cred-rotation-part-2)
adds a JPA entity + REST controller on top.

> **Rotation technique:** on lease expiry the app flips the Vault lease from
> `RENEW` to `ROTATE`, receives a fresh credential, and hot-swaps it onto the live
> pool via the Hikari MXBeans (`setUsername`/`setPassword`) followed by
> `softEvictConnections()` -- no Spring context refresh, no restart.

## Architecture

```mermaid
graph TB
    subgraph App["Spring Boot 4 app (:8080)"]
        direction TB
        VC["VaultConfiguration<br/>lease listener + MXBean rotation"]
        Hikari["HikariCP DataSource"]
        VC -. "hot-swap user/password + softEvict" .-> Hikari
    end

    subgraph Vault["HashiCorp Vault (:8200)"]
        direction TB
        Auth["Token auth"]
        DBE["Database secrets engine<br/>role: myrole"]
    end

    PG[("PostgreSQL<br/>db: postgres")]

    App -->|"1 - token login"| Auth
    App -->|"2 - read database/creds/myrole"| DBE
    DBE -->|"3 - CREATE ROLE (short-lived user)"| PG
    Hikari -->|"4 - JDBC with dynamic creds"| PG

    classDef vault fill:#000,stroke:#ffd814,color:#fff
    classDef app fill:#6db33f,stroke:#2b6b2b,color:#fff
    classDef db fill:#336791,stroke:#1b3a54,color:#fff
    class Vault,Auth,DBE vault
    class App,VC,Hikari app
    class PG db
```

## Rotation sequence

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant Vault
    participant PG as PostgreSQL
    participant Pool as HikariCP

    rect rgb(238,246,238)
    note over App,PG: Startup
    App->>Vault: login (token)
    App->>Vault: read database/creds/myrole
    Vault->>PG: CREATE ROLE (short-lived user A)
    Vault-->>App: username/password (lease, mode=RENEW)
    App->>Pool: initialise pool with user A
    end

    rect rgb(246,240,232)
    note over App,PG: Lease expiry - rotation
    Vault-->>App: SecretLeaseExpiredEvent (mode=RENEW)
    App->>Vault: requestRotatingSecret()
    Vault->>PG: CREATE ROLE (short-lived user B)
    Vault-->>App: SecretLeaseCreatedEvent (mode=ROTATE) + new creds
    App->>Pool: setUsername/setPassword (MXBean) + softEvictConnections()
    Pool->>PG: new connections authenticate as user B
    end
```

## Prerequisites

| Tool | Version |
|------|---------|
| JDK | 21 |
| Maven | 3.9+ (or `./mvnw`) |
| PostgreSQL | running on `localhost:5432` (db `postgres`) |
| Vault | running & unsealed on `localhost:8200` |

## Configure Vault (one time)

```bash
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=<admin-token>

vault secrets enable database
vault write database/config/postgres \
  plugin_name=postgresql-database-plugin \
  allowed_roles="myrole" \
  connection_url="postgresql://{{username}}:{{password}}@localhost:5432/postgres?sslmode=disable" \
  username="postgres" password="postgres"

vault write database/roles/myrole \
  db_name=postgres \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';" \
  default_ttl="1m" max_ttl="2m"   # short TTLs so you can watch rotation
```

## Run

The Vault token is read from the environment -- **never commit it**.

```bash
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=<token>
./mvnw spring-boot:run
```

The app has no REST endpoint -- it demonstrates the rotation mechanism. Watch the
logs: a different Vault-issued username appears each time the lease hits `max_ttl`.

```bash
grep -iE 'New username|Soft evicting|Replace RENEW' <app-logs>
```

## Notes

- **Auth:** token-based (demo). For production prefer AppRole, Kubernetes, or
  cloud IAM auth.
- **Security:** the token is sourced from `VAULT_TOKEN`; nothing secret is stored
  in the repo. (An earlier revision committed a token -- it has been removed and
  should be treated as compromised and rotated.)
- **Modernization changes:** Boot 2.5 -> 4.0, Java 11 -> 21, Spring Cloud 2020.0
  -> 2025.1, `javax.*` -> `jakarta.*`, `bootstrap.yml` ->
  `spring.config.import=vault://`, committed token removed, and
  `VaultConfiguration` made `@ConditionalOnBean` so tests run without Vault.
