# Battle Bees

A Go bot for Hive Arena. 

## Set up the server and bot

Install Go 1.26, Git, `curl`, and Docker. Start Docker before building the image. From the directory where you keep your projects, clone the official server and the bot into sibling folders:

```bash
git clone https://github.com/hivehelsinki/hive-arena.git hive-arena-upstream
git clone https://github.com/Nadezda-K/hive-areena-battle-bees-bot.git
cd hive-areena-battle-bees-bot
```

Check that your bot compiles and build its Docker image from the bot repo:

```bash
go build -o /tmp/battle-bees ./battle-bees
docker build -t battle-bees .
```

Run the Docker build from the repo root. The root `Dockerfile` builds the Go code in `battle-bees/`.

If Docker reports permission denied on its socket and you have sudo access, prefix the `docker` commands with `sudo`.

## Run a local match with Go

In terminal 1, start the server from the official Hive Arena checkout and leave it running. From the Battle Bees repo:

```bash
cd ../hive-arena-upstream
go run ./server -dev
```

In terminal 2, open the Battle Bees repo and create a one-player game:

```bash
curl -fsS 'http://localhost:8000/newgame?map=random&players=1'
```

Copy the `id` value from the JSON response. Replace `YOUR_GAME_ID` below with that value. Run the report command after the bot finishes.

```bash
GAME_ID='YOUR_GAME_ID'
go run ./battle-bees localhost:8000 "$GAME_ID" BattleBees
curl -fsS "http://localhost:8000/report?id=$GAME_ID" -o match-report.json
```

## Watch a saved match

After downloading `match-report.json`, run these commands from the Battle Bees repo. You can watch a saved replay with the server stopped.

```bash
cd ../hive-arena-upstream
go run ./viewer --file ../hive-areena-battle-bees-bot/match-report.json
```

Press **Space** to play or pause and **Left/Right** to step through turns. To watch the Docker test, replace `match-report.json` in the command with `docker-match-report.json`.

## Build and test with Docker (Not checked this part)

Tihs checks that bot can run the way the Hive Arena ladder will launch it.

With the `battle-bees` image built, run these commands from the Battle Bees repo to build and start the Arena server in Docker:

```bash
docker build -t battle-bees-arena ../hive-arena-upstream
docker network create battle-bees-test
docker run -d --rm --name battle-bees-server --network battle-bees-test \
  -p 127.0.0.1:8001:8080 battle-bees-arena
```

Create a fresh game on the Docker server. It uses host port `8001`, so you can leave the Go server running on `8000`.

```bash
curl -fsS 'http://localhost:8001/newgame?map=random&players=1'
```

Copy the new `id` and replace `YOUR_GAME_ID` below. The bot uses `battle-bees-server:8080` to reach the server from inside Docker.

```bash
GAME_ID='YOUR_GAME_ID'
docker run --rm --network battle-bees-test --read-only --tmpfs /tmp \
  --cap-drop ALL --user 65534:65534 --security-opt no-new-privileges \
  --cpus 1 --memory 256m --pids-limit 64 \
  -e ARENA_HOST=battle-bees-server:8080 \
  -e ARENA_GAME_ID="$GAME_ID" -e ARENA_NAME=BattleBees battle-bees
curl -fsS "http://localhost:8001/report?id=$GAME_ID" -o docker-match-report.json
```

When you're done, stop the Docker server and remove the test network:

```bash
docker stop battle-bees-server
docker network rm battle-bees-test
```

## Change the bot strategy

Edit `think` in [`battle-bees/main.go`](battle-bees/main.go#L13).

```go
func think(state *arena.GameState, player int) []arena.Order
```

The starter calls `think` every turn. `state` contains what the bot can see, and `player` identifies which units it controls. Return the orders you want to issue that turn. For a first change, try sending a bee carrying flowers back toward its hive. Start a new local game after each change. Rebuild the image before testing Go changes in Docker.

[Hive Arena game rules](https://github.com/hivehelsinki/hive-arena/blob/main/docs/rules.md) · [Official Docker instructions](https://github.com/hivehelsinki/hive-arena/blob/main/docs/docker.md)


## Structure

```text
hive-areena-battle-bees-bot/
├── Dockerfile
├── go.mod
├── go.sum
├── arena/             # Shared game types
├── example-agent-go/  # Original starter for reference
└── battle-bees/       # Your bot
    ├── main.go        # Edit think here
    └── agent.go       # Arena server communication
```
