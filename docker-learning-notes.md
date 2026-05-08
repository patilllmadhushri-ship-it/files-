# Docker Learning - Pi.dev Setup

## What I Was Trying to Do

I needed to run pi.dev (a coding agent) inside a Docker container so I could use it consistently across different environments. The goal was to package everything - the pi installation, custom branding, and API credentials - into a container.

## Starting Point

I had pi working locally on my Windows machine, but wanted it containerized. The main challenge was figuring out how to:
- Install pi inside the container
- Pass in the Kimi API key securely
- Keep my custom branding extension
- Mount my project folders so I could work on files

## Building the Dockerfile

I started with a basic Node.js image since pi runs on Node:

```dockerfile
FROM node:20-slim
```

Then installed pi globally:
```dockerfile
RUN npm install -g @mariozechner/pi-coding-agent
```

The tricky part was handling the API key. I didn't want to hardcode it in the Dockerfile, so I used an environment variable and created an entrypoint script that generates the auth.json file at runtime:

```bash
if [ -n "$KIMI_API_KEY" ]; then
  mkdir -p /root/.pi
  echo "{\"kimi\": {\"type\": \"api_key\", \"key\": \"$KIMI_API_KEY\"}}" > /root/.pi/auth.json
fi
exec pi
```

This way the API key only exists when the container runs, not in the image itself.

## Adding Custom Branding

I wanted my QuickCall Agent branding to show up in the container too. I copied the extension file into the image:

```dockerfile
COPY quickcall-branding.ts /root/.pi/agent/extensions/
```

Pi automatically loads extensions from that directory, so it just worked.

## Volume Mounting

To work on actual project files, I needed to mount my Windows folders into the container. The syntax I used:

```powershell
docker run -it -e KIMI_API_KEY=xxx -v C:\my-project:/workspace pi-dev-harness
```

The `-v` flag maps my local folder to `/workspace` inside the container. Any files I create in pi show up in my Windows folder immediately, which is perfect for using VS Code alongside Docker.

## Issues I Hit

**Problem 1: Auth file location**
Initially I tried putting auth.json in `/root/.pi/agent/auth.json` but pi actually looks in `/root/.pi/auth.json` (one level up). Took me a while to find this.

**Problem 2: File encoding**
When creating files with PowerShell, I had to remember `-Encoding UTF8` or the TypeScript extension file would have weird characters.

**Problem 3: Volume mount syntax**
On Windows, I had to use `${PWD}` instead of `$(pwd)` in PowerShell. Different shells have different syntax for "current directory".

**Problem 4: Docker Desktop not running**
Got "cannot find pipe" errors until I realized Docker Desktop wasn't started. Now I always check the system tray first.

## What Works Now

Final working setup:

**Build the image:**
```powershell
docker build -t quickcall-agent .
```

**Run with volume mount:**
```powershell
docker run -it --rm -e KIMI_API_KEY=sk-xxx -v ${PWD}:/workspace quickcall-agent
```

The `--rm` flag cleans up the container after I exit, which keeps things tidy.

## Key Learnings

**About Docker:**
- Images are built once, containers run from images
- Environment variables passed with `-e` flag
- Volume mounts with `-v` let you share files between host and container
- `--rm` automatically removes container when you exit
- Entrypoint scripts run when container starts

**About Pi:**
- Auth goes in `/root/.pi/auth.json`
- Extensions go in `/root/.pi/agent/extensions/`
- System prompts go in `.pi/APPEND_SYSTEM.md` or `.pi/SYSTEM.md`
- Pi auto-loads extensions and custom prompts on startup

**About Windows + Docker:**
- PowerShell uses `${PWD}` for current directory
- Docker Desktop must be running
- File paths use forward slashes in volume mounts even on Windows

## What I'd Do Differently

If I were starting over, I'd:
1. Test the entrypoint script locally first before putting it in Docker
2. Keep a simple test project folder ready for quick volume mount tests
3. Write down the auth.json location immediately instead of trying different paths

## Useful Commands I Use

```powershell
# Build image
docker build -t quickcall-agent .

# Run with current folder mounted
docker run -it --rm -e KIMI_API_KEY=xxx -v ${PWD}:/workspace quickcall-agent

# List images
docker images

# Remove image
docker rmi quickcall-agent

# Check if Docker is running
docker ps
```

## Files I Created

- Dockerfile - main build instructions
- entrypoint.sh - runtime setup script
- quickcall-branding.ts - custom header extension
- .dockerignore - what to exclude from image

All of these are in `C:\quickcall-docker\` on my machine.

## Next Steps

Want to try:
- Multi-stage builds to keep image smaller
- docker-compose for running multiple services
- Mounting specific files instead of whole folders

But the current setup works well for daily coding work.
