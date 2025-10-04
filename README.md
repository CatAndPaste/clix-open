# Clix App
[![Docs](https://img.shields.io/badge/docs-mkdocs%20material-informational)](https://CatAndPaste.github.io/clix-open/)
[![OpenAPI](https://img.shields.io/badge/openapi-3.1-6BA539)](./docs/api/openapi.json)

![Python](https://img.shields.io/badge/python-3.12-blue)
[![License](https://img.shields.io/badge/license-Proprietary-blue)](./LICENSE)


B2B application to provide small businesses with Telegram bot + dashboard to manage clients, time-slots, collect stats. Dashboard is 2 levels: /admin (owner-level / admin) and /dash (business / customer level). General dashboard functionality is available through management Telegram bot which is thin layer on top of `web/api`.

### Strict logic boundaries: 
- Web Applications (`web/admin`, `web/consumer`) serve pages and content, validate requests
- All changes / actions go through `web/api` (`web/api/routes` are for HTTP-only (processing requests, validation), `web/api/handlers` is the business logic)
- Web Applications serve under 3 pathes: `/` (static content), `/admin` (admin | OP | owner), `/dash` (business | customer level)
- API is REST. Served under `/api/admin` (admin), `/api/customer` (business level)
- Webhooks are served under `/webhook/admin/`, `/webhook/customer/` (e.g., `/webhook/customer/telegram/12` -> Telegram updates for bot id 12, `/webhook/admin/telegram` -> Telegram updates for management bot, `/webhook/admin/payments/yoo` -> YooKassa updates, etc.)

## Project Structure:
  - `app`
    - `main.py` is the entry point
    - `telegram-bot` - thin wrapper on `web/api` functionality, no `webhook`/HTTPs implementations in there, look `web/webhook/telegram`
    - `web` - FastAPI application
      - `admin` - admin (OP) users functionality, higher level handlers
      - `api` - general commands, low-level handlers, single source of truth
      - `customer` - customer (business) users functionality, higher level
  - `telegram-bot-manager` - manager / factory for business Telegram bots
    - `main.py` is the entry point
  - `shared` - shared code between containers (db factory, models, general utils)

### .env required structure:
```ini
# db settings
POSTGRES_USER=user
POSTGRES_PASSWORD=123...ANC
POSTGRES_DB=name
POSTGRES_HOST=clix_db
POSTGRES_PORT=5432

# redis settings
...

# general settings
HOSTNAME=domain.zone
BOT_TOKEN=123:...ABC

# db backup settings
BACKUP_INTERVAL=12
BACKUP_MAX_FILES=10
```
## Links
#### [Documentation](/docs/index.md)
#### [Changelog](CHANGELOG.md)