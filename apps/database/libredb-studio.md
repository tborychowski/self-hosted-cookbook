# LibreDB Studio

- Open source (MIT) SQL IDE that runs in the browser: PostgreSQL, MySQL, SQLite, SQL Server, MongoDB, Redis, ClickHouse and many more.
- editor with completion, ER diagrams, schema compare, charts, and an optional AI assistant (works with a local Ollama too)
- a few engines are read-only, see the [list](https://github.com/libredb/libredb-studio/blob/main/docs/DATABASE_PROVIDERS.md)
- it is a client only, the databases run elsewhere (a small sample database is included)

<br>

- [Homepage](https://libredb.org)
- [Docs](https://github.com/libredb/libredb-studio/tree/main/docs)
- [Github Repo](https://github.com/libredb/libredb-studio)


## docker-compose.yml
```yml
services:
  libredb-studio:
    image: ghcr.io/libredb/libredb-studio:latest
    container_name: libredb-studio
    restart: unless-stopped
    mem_limit: 1g
    environment:
      STORAGE_PROVIDER: sqlite
      # only for plain http on a trusted network, remove it behind https
      AUTH_COOKIE_SECURE: "false"
    ports:
      - "3123:3000"
    volumes:
      - ./data:/app/data
```

## First login
Sign in as `admin@libredb.org`. The password is generated on the first start and printed once:
```sh
docker compose logs libredb-studio | grep Password
```
