# pi-sandbox

A small Docker sandbox for running the [`pi` coding agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent)
against your repos. The agent runs in a locked-down container with **no direct
internet access** — all egress is forced through a Squid proxy that only allows
an explicit allowlist of hosts (by default, just your LLM endpoint).

## Install

Copy the config into place and put the launcher on your `PATH`:

```sh
# 1. config (compose file, Dockerfiles, squid.conf)
mkdir -p ~/.local/share/pi-sandbox
cp conf/* ~/.local/share/pi-sandbox/

# 2. launcher
mkdir -p ~/.local/bin
cp script/pi-docker ~/.local/bin/
chmod +x ~/.local/bin/pi-docker
# make sure ~/.local/bin is on your PATH
```

## Run

Point it at your LLM endpoint and run from inside the repo you want to work on:

```sh
export OPENAI_BASE_URL=https://llm.your-domain.se/v1
export OPENAI_API_KEY=sk-...

cd /path/to/your/repo
pi-docker            # any extra args are passed straight to `pi`
```

The current directory is mounted at `/workspace`. The host that backs
`OPENAI_BASE_URL` is added to the proxy allowlist automatically.

## Useful environment variables

| Variable           | Default                          | Purpose                                                        |
| ------------------ | -------------------------------- | ------------------------------------------------------------- |
| `OPENAI_BASE_URL`  | *(required)*                     | LLM endpoint; its host is allowlisted automatically.          |
| `OPENAI_API_KEY`   | *(required)*                     | LLM API key.                                                  |
| `PI_ALLOWED_HOSTS` | *(empty)*                        | Extra hosts to allow through the proxy (comma/space separated). |
| `PI_WORKSPACE`     | `$PWD`                           | Repo to mount at `/workspace`.                                |
| `PI_SANDBOX_DIR`   | `~/.local/share/pi-sandbox`      | Where the config lives.                                       |
| `PI_STATE_DIR`     | `~/.local/state/pi-sandbox`      | Persisted agent home, npm, and cache dirs.                    |
| `PI_MEM_LIMIT`     | `4g`                             | Container memory cap.                                         |
| `PI_CPUS`          | `2`                              | Container CPU cap.                                            |
| `PI_PIDS_LIMIT`    | `2048`                           | Container process cap.                                        |

## Notes

- Need to reach another host (e.g. a package registry or internal API)? Add it
  with `PI_ALLOWED_HOSTS`, e.g. `export PI_ALLOWED_HOSTS="registry.npmjs.org,github.com"`.
- The allowlist is regenerated on every run, so anything not listed is denied.
- State (agent config, npm cache) persists across runs in `PI_STATE_DIR`.
