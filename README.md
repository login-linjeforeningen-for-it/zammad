<div align="center">

<img src="https://s3.login.no/beehive/img/logo/logo-white-small.svg" alt="Login logo" width="80" height="80" />

<h1>Zammad</h1>

<p>
  <img src="https://img.shields.io/badge/Zammad-fd8738?style=flat-square&logo=zammad&logoColor=white" alt="Zammad" />
  <img src="https://img.shields.io/badge/Docker-fd8738?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

</div>

---

Helpdesk for Login, running on [Zammad](https://zammad.com) with Authentik LDAP authentication.

## Getting Started

1. **Configure environment**

   Create a `.env` file. See the [Zammad Docker docs](https://docs.zammad.org/en/latest/install/docker-compose.html) for all variables.

2. **Start**

   ```bash
   docker compose up -d
   ```

## Configuration

Key variables (defaults are in `compose.yaml`):

| Name                  | Default                    | Notes                          |
|-----------------------|----------------------------|--------------------------------|
| `POSTGRES_DB`         | `zammad_production`        | PostgreSQL database name       |
| `POSTGRES_HOST`       | `zammad-postgresql`        | PostgreSQL host                |
| `POSTGRES_USER`       | `zammad`                   | PostgreSQL username            |
| `POSTGRES_PASS`       | `zammad`                   | PostgreSQL password            |
| `REDIS_URL`           | `redis://zammad-redis:6379` | Redis connection URL          |
| `AUTHENTIK_TAG`       | `2026.2.1`                 | Authentik LDAP image tag       |

## Project Structure

- `compose.yaml` - Zammad, PostgreSQL, Memcached, Redis, and Authentik LDAP proxy services
