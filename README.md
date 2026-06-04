# Codex Oracle MCP on WSL

This repository documents a working WSL 2 setup for using [`@steipete/oracle`](https://github.com/steipete/oracle) as a browser-backed MCP server in Codex.

The setup runs Oracle against a real Google Chrome session inside WSL. For normal Codex use, Chrome is started in an Xvfb display so the MCP server can use ChatGPT in the background. A separate launcher is provided for first-time login and browser debugging.

## What This Repo Contains

```text
.local/bin/oracle-codex-mcp
  MCP server entrypoint used by Codex. It exposes consult, continue, and sessions tools and keeps model/browser policy inside the server.

.local/bin/oracle-ensure-hidden-chrome
  Starts or reuses a local Chrome DevTools endpoint on 127.0.0.1:9222 using Xvfb. This is the hidden browser path used by the MCP server.

.local/bin/oracle-wsl-browser
  Manual login/debug launcher. It starts Chrome in the normal WSL GUI path and runs Oracle against that Chrome instance.

.oracle/config.json
  Oracle browser-mode configuration.

codex/config.toml
  Codex MCP server configuration snippet.

codex/AGENTS.md
  Agent instructions to merge into your Codex home config so Codex knows how to use Oracle elsewhere.
```

## Prerequisites

This guide assumes Ubuntu on WSL 2.

Install the base packages:

```bash
sudo apt update
sudo apt install -y \
  ca-certificates \
  curl \
  dbus-x11 \
  gnupg \
  nodejs \
  npm \
  python3 \
  wget \
  x11-utils \
  xauth \
  xvfb
```

Install Oracle:

```bash
npm install -g @steipete/oracle
```

Check that Node, npm, and Oracle are available:

```bash
node --version
npm --version
oracle --version
```

If the Oracle install fails with Node engine or syntax errors, install a newer Node.js release and retry the global install.

Install Google Chrome inside WSL:

```bash
wget -q -O /tmp/google-linux-signing-key.pub https://dl.google.com/linux/linux_signing_key.pub
sudo gpg --dearmor --yes -o /usr/share/keyrings/google-chrome.gpg /tmp/google-linux-signing-key.pub
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] https://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update
sudo apt install -y google-chrome-stable
```

`x11-utils` is required because the hidden Chrome helper uses `xdpyinfo` to check whether the Xvfb display is ready.

## Install The Repo Files

From this repository:

```bash
mkdir -p ~/.local/bin ~/.oracle ~/.codex

cp .local/bin/* ~/.local/bin/
chmod +x ~/.local/bin/oracle-*

cp .oracle/config.json ~/.oracle/config.json
```

Make sure `~/.local/bin` is on your `PATH`:

```bash
echo "$PATH" | tr ':' '\n' | grep -F "$HOME/.local/bin"
```

If that command prints nothing, add this to your shell profile:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then restart the shell or source the profile.

## Log In To ChatGPT

Both helper scripts use the same browser profile by default:

```text
~/.oracle/browser-profile
```

Run the login/debug launcher:

```bash
oracle-wsl-browser --browser-model-strategy ignore --browser-input-timeout 120000 -v -p "HI"
```

If no Chrome DevTools endpoint is already listening on the configured port, Chrome should open through WSL. Complete the ChatGPT login, handle any account or Cloudflare prompts, and let Oracle send the test prompt.

If another Chrome is already reachable on `127.0.0.1:9222`, the launcher will reuse it. For first-time login, close any existing Oracle/Chrome instance on that port or use a different `ORACLE_WSL_CHROME_PORT`.

Once this profile is authenticated, the MCP server can reuse it through the hidden Xvfb browser path. Close the visible login/debug Chrome before normal MCP use if you want the hidden helper to start its Xvfb Chrome instead of reusing the visible browser.

## Configure Codex

Merge the contents of [`codex/config.toml`](codex/config.toml) into `~/.codex/config.toml`:

```toml
[mcp_servers.oracle]
command = "oracle-codex-mcp"
args = []
enabled_tools = ["consult", "continue", "sessions"]
default_tools_approval_mode = "approve"
startup_timeout_sec = 30
tool_timeout_sec = 3600

[mcp_servers.oracle.env]
ORACLE_ENGINE = "browser"
```

If `oracle-codex-mcp` is not on `PATH`, use an absolute command path:

```toml
command = "/home/<user>/.local/bin/oracle-codex-mcp"
```

Then merge [`codex/AGENTS.md`](codex/AGENTS.md) into your Codex agent instructions, usually `~/.codex/AGENTS.md`.

The AGENTS instructions tell Codex to use Oracle as a second-opinion tool during regular work, while keeping Codex responsible for local investigation, implementation, and final judgment.

Oracle receives prompts and any attached files through ChatGPT. Do not attach secrets or credentials, as usual.

## Verify The Setup

Check the hidden browser helper:

```bash
oracle-ensure-hidden-chrome
curl --noproxy '*' -fsS http://127.0.0.1:9222/json/version
```

The `curl` command should return Chrome DevTools metadata containing a `webSocketDebuggerUrl`.

Check that Codex sees the MCP server:

```bash
codex mcp list
codex mcp get oracle
```

Inside Codex, the Oracle server should expose these tools:

```text
oracle.consult
oracle.continue
oracle.sessions
```

You can also run a dry-run consult from Codex. It should validate the prompt and file attachments without sending a real request to ChatGPT.

## How The MCP Server Behaves

The MCP server owns the Oracle browser policy. Codex should provide only the tool arguments defined by the MCP server:

For `oracle.consult`:

```text
prompt
files
dryRun
slug
```

For `oracle.continue`:

```text
session
prompt
files
dryRun
```

For `oracle.sessions`:

```text
id
```

Model selection, browser mode, archive mode, concurrency, remote Chrome, and timeouts are controlled by `.oracle/config.json`, the MCP wrapper, and environment variables. For Codex/MCP runs, wrapper flags and `ORACLE_MCP_*` environment variables take precedence over `~/.oracle/config.json`. Do not rely on Codex tool calls to override those.

Successful consults with a slug return MCP session info when the wrapper can resolve the saved Oracle session. For follow-ups, use the returned `Session` value. A ChatGPT conversation URL can also be passed directly when session resolution fails.

## Troubleshooting

### Chrome Does Not Start

Run:

```bash
oracle-ensure-hidden-chrome
```

Then inspect:

```text
~/.oracle/chrome-wsl.log
~/.oracle/xvfb-wsl.log
```

Confirm these commands exist:

```bash
command -v google-chrome
command -v Xvfb
command -v xdpyinfo
```

### Codex Cannot Find The MCP Server

Confirm the wrapper is executable and discoverable:

```bash
command -v oracle-codex-mcp
ls -l ~/.local/bin/oracle-codex-mcp
```

If needed, use the absolute path in `~/.codex/config.toml`.

### Browser Automation Gets Stuck

ChatGPT UI changes, expired login sessions, Cloudflare prompts, or account prompts can block automation. Re-run the manual launcher, resolve the prompt in Chrome, then try Codex again:

```bash
oracle-wsl-browser --browser-model-strategy ignore --browser-input-timeout 120000 -v -p "HI"
```

## Notes

This is a personal replication guide for a working Codex + Oracle + WSL setup. I use it this way, and I'm just sharing what I did. It may very well be unoptimized. It intentionally keeps the browser automation local to WSL and keeps the MCP server interface small. Initial login is still manual, and browser-backed automation can break when ChatGPT or Oracle CLI behavior changes.
