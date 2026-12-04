# FinTrade Java server in Docker

On macOS, Docker Desktop runs the Linux containers for you; you do not need to
create a separate Linux VM. Compose starts the Java server and its MySQL
database in separate containers. The database data persists in a Docker volume.

1. Start Docker Desktop. Copy `.env.example` to `.env` in the repository root
   and choose values for the database and root passwords. These credentials
   are for the Docker database and are independent of Homebrew MySQL.
2. From the repository root on your Mac, build and start the server:

   ```bash
   docker compose up --build
   ```

The server listens on TCP port `9090`, published to your Mac. Run the client
natively on macOS in another terminal:

```bash
FINTRADE_SERVER_HOST=127.0.0.1 bash python-client/run.sh
```

Stop the server with `Ctrl+C`.
