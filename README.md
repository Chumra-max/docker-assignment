# Encrypted Credentials (PostgreSQL + Docker)

A command-line password manager for one person on one computer. This is the DevOps assignment version, migrated from SQLite to PostgreSQL.

Original project (Self-Written): https://github.com/Chumra-max/Encrypted-Credentials/tree/main

> **Learning project, work in progress.** It has not been security reviewed, so don't trust it with real passwords.

## Features

- Add, retrieve, edit and delete credentials
- Change the master password (everything is re-encrypted with the new key)
- Modular code, so features are easy to add and maintain

## Security

- Credential names and login details are encrypted **in the app**, before they reach PostgreSQL.
- The key is derived from your master password and a random salt (scrypt, via `hashlib`) and used with Fernet.
- The master password and key are never stored. If you forget the password, the data cannot be recovered.
- Table names, the number of entries and their approximate sizes are not hidden.

## Run it

You need Docker with Compose. Clone this repository, then create a `.env` file in the project folder (it is not committed):

```
DB_PASSWORD=choose-a-strong-password
DB_HOST=db
```

Build and start:

```bash
docker compose build
docker compose run --rm app
```

The first run asks you to set a master password. Later runs ask for it.

## How it fits together

| Service | Job |
|---|---|
| `app` | The Python program |
| `db` | PostgreSQL 16, which stores the encrypted data |

**Communication:** Compose puts both containers on a private network. The app reaches the database by its service name (`DB_HOST=db`), and waits for its healthcheck to pass before starting.

**Volume:** the database files live in the `postgres_data` volume, so entries survive container removal. `docker compose down -v` deletes the volume and everything in it.

## Docker Hub

Image: https://hub.docker.com/r/5pect3r/encrypted-vault

## Screenshots

See the [`screenshots/`](screenshots/) folder.

Note : nginx:latest in the docker images list is unrelated

## AI use

Because of the short deadline, Claude helped with the PostgreSQL migration, the encryption method was decided by me (`database.py`) and wiring it into `main.py` (login and menu loop). The rest of the application was written by hand for learning. I have studied the AI-assisted parts and take responsibility for them.
