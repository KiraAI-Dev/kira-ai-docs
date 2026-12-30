# KiraAI installation guide for AI agents

Respond in the user's language. Install, start and verify KiraAI on the intended target. If you cannot access the target terminal, give guided steps and clearly state what remains unverified.

## 1. Inspect first, without changing anything

- Identify the target OS, version, CPU architecture, shell, permissions, writable directory, available space and network access. Distinguish desktop, server, container and Termux. If the intended machine is unclear, ask.
- This guide covers only local source, Docker and Termux. Leave standalone mobile apps and launcher-managed installations to the user. If one is the target, stop without making changes.
- Check the chosen directory, existing KiraAI processes, services, containers, data and port 5267. Reuse a working installation and go to verification. For a stopped installation, use its original start method. Ask before repairing, updating or replacing an existing installation. Never overwrite data, recreate an existing venv or stop unrelated processes.
- For source installs check `uv --version` first, then look for existing compatible Python interpreters (`py -0p` on Windows, `python3 --version` or `python --version` where available). Check Git and, where applicable, Docker CLI and daemon access. Complete the checks before installing anything.
- Respect the requested deployment method. For automatic selection follow the Termux steps inside Termux, prefer Docker on a server with a working daemon and Docker Compose, otherwise use local source on Windows, macOS or Linux. Ask before switching an explicit method, elevating privileges or changing system settings.

## 2. Use only the selected method

### Local source (Windows, macOS, Linux)

Choose one path based on the environment checks. Use a Python version supported by the selected KiraAI release (Python 3.10+, preferably 3.11). Never install project packages globally.

1. If uv is already available, prefer it. Reuse a compatible installed interpreter by passing its path to `--python` in place of 3.11. If none is installed, uv can provision Python.
2. If uv is unavailable but a compatible Python is installed, use it directly with venv and pip. Do not install uv or ask for permission to switch to Python just because uv is missing.
3. Only if neither is available, follow https://docs.astral.sh/uv/getting-started/installation/ for a user-level uv installation and recheck the environment.

For a fresh install, resolve the latest stable release tag from https://github.com/KiraAI-Dev/KiraAI/releases/latest and substitute it for RELEASE_TAG. Use a new directory. If Git is missing, extract that release's source archive instead. Confirm main.py and requirements.txt exist at the project root.

```sh
git clone --depth 1 --branch RELEASE_TAG https://github.com/KiraAI-Dev/KiraAI.git KiraAI
cd KiraAI
```

Keep pip in the virtual environment for plugin dependencies. Use KiraAI's default listening address for a new installation and preserve existing configuration. Keep authentication enabled. Run the matching commands from the project root in a traceable terminal. Stop at any failed step.

#### With existing uv

Create the environment with `uv venv venv --python 3.11 --seed`, adjusting the interpreter as described above.

Windows PowerShell:

```powershell
uv pip install --python .\venv\Scripts\python.exe -r requirements.txt
uv run --no-project --python .\venv\Scripts\python.exe main.py
```

Linux / macOS:

```sh
uv pip install --python ./venv/bin/python -r requirements.txt
uv run --no-project --python ./venv/bin/python main.py
```

#### With existing Python when uv is unavailable

Replace PYTHON with the compatible interpreter identified above (for example, `py -3.11` on Windows or `python3` on Linux/macOS). If venv support is missing, identify the matching OS package before proceeding.

Windows PowerShell:

```powershell
PYTHON -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe main.py
```

Linux / macOS:

```sh
PYTHON -m venv venv
./venv/bin/python -m pip install -r requirements.txt
./venv/bin/python main.py
```

### Docker

Check `docker info` and `docker compose version` first. If either is unavailable, explain the required action. For a fresh deployment, enter a new writable directory and download the official Compose file from KiraAI's main branch. Never overwrite an existing deployment. Use only the command for the current shell.

Linux / macOS:

```sh
curl -fsSL --max-time 60 -o docker-compose.yml https://raw.githubusercontent.com/KiraAI-Dev/KiraAI/refs/heads/main/docker-compose.yml
```

Windows PowerShell:

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/KiraAI-Dev/KiraAI/refs/heads/main/docker-compose.yml -OutFile docker-compose.yml -TimeoutSec 60
```

Stop if the download fails. Inspect the downloaded file for the image, supported architecture, container name, port mapping and data mount. Create the mapped host data directory (currently `./data`). If the host port is occupied, change only the host side of the mapping in the new local copy to a free port. Run these commands from the deployment directory, stopping on any error:

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
```

### Termux

Check for an existing Debian environment with proot-distro. If missing, install proot-distro with Termux pkg and install Debian with `proot-distro install debian`. Enter with `proot-distro login debian`, repeat the environment checks inside Debian and follow the Linux source steps there. Check native dependencies against https://docs.kira-ai.top/deployment/termux.html if needed.

## 3. Verify and hand over

- Inspect startup logs and the actual listening address. For Compose deployments run `docker compose ps` and `docker compose logs --tail 100` in the deployment directory. Check the WebUI on the actual host and port (default 5267). Confirm it returns the KiraAI interface, not just an open port. Report a usable hostname or IP address and explain which network interfaces are listening.
- Allow time for first-run WebUI downloads. For HTTP 503 inspect release download errors, network and version matching. Diagnose errors, retry safe fixes and recheck. If blocked, report the failed step and error. Never claim success without verification.
- Give the method, version, install and data paths, verified URL, process or container details, and exact restart and stop instructions (Ctrl+C and the actual launch command used, or `docker compose restart` / `docker compose stop` from the deployment directory). Explain how to finish WebUI setup, configure a model provider and connect a chat adapter. Have users enter secrets directly in the UI.
