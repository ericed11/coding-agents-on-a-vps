# Running Your AI Coding Work on a VPS Instead of Your Laptop

> How to move Claude Code, Codex, and the rest of your agent tooling onto a small always-on server, reach it privately, and work from it through a terminal, an editor, a desktop chat client, or your phone.

## What this guide describes

Most people run their coding agents on a laptop. That works until you close the lid. Long tasks stop, sessions die, and anything scheduled only runs when you happen to be awake and online.

Moving the work to a cheap VPS fixes that. The server holds your code and runs the agents. Your laptop and phone become windows onto it. Close the lid mid-task and the agent keeps going; open it again and the session is still there.

The design has two priorities:

1. **Keep everything unreachable from the public internet.**
2. **Make mistakes and destructive agent actions recoverable.**

Agents run shell commands. Some of those commands are wrong. A box you can restore matters more than a box you have tuned.

It intentionally avoids Kubernetes, a multi-server cluster, public dashboards, a custom secret broker, and other infrastructure that would add operational complexity before it solves a demonstrated problem.

This guide does not care whether you are starting a fresh project or moving years of existing work across. Both are covered, and neither is the point. The point is where the work runs.

**Hetzner is not a requirement.** It was simply the provider I was recommended, and it turned out to be cheap and reliable. Nothing here depends on it. Any VPS provider works. What the design actually needs is a stock Ubuntu server, an inbound firewall you control, and a console you can reach when you break something. The provider-specific parts are limited to two things, the cloud firewall and the automatic backups add-on, and both have direct equivalents elsewhere. If you use another provider, substitute their firewall and their snapshot feature and read the rest unchanged.

This is a description of one working setup, not a claim that every command is timeless. Check current documentation for Ubuntu, Tailscale, Herdr, Moshi, Claude Code, and Codex before running any of it.

---

## Before you start

- An account with a **VPS provider**, billing configured. This guide uses Hetzner Cloud as the worked example.
- A **Tailscale** account. The free tier covers a personal tailnet comfortably.
- A way to hold an **SSH key**. This guide uses the 1Password SSH Agent; a plain `ssh-agent` works just as well.
- A **Mac or Linux workstation**. The client steps assume macOS but translate directly.
- Accounts for whichever agents you use: **Claude Code**, **Codex**, or others.
- Optional, for the mobile path: an **iPhone** with Tailscale and Moshi.

Costs are the server, the backups add-on (usually a percentage surcharge on the server price), and later any off-provider backup storage. Check current pricing rather than trusting a number written in a guide.

Budget a few hours end to end. The stages are ordered so you always keep a working way back into the machine.

---

## Placeholder convention

Replace these locally. Never publish the filled-in version.

| Placeholder | Meaning |
|---|---|
| `<ADMIN_USER>` | Normal, non-root Linux user that owns the workspace |
| `<VPS_PUBLIC_IPV4>` | Public IPv4, used only during bootstrap and emergencies |
| `<CLIENT_PUBLIC_IPV4>` | Current public IPv4 of the machine you are bootstrapping from |
| `<VPS_TAILSCALE_IP>` | Private Tailscale `100.x.y.z` address |
| `<VPS_MAGICDNS_FQDN>` | Full Tailscale MagicDNS name, such as `workbox.example.ts.net` |
| `<WORKSPACE_NAME>` | Name of the project directory |
| `<WORKSPACE_ROOT>` | Canonical server path, such as `/home/<ADMIN_USER>/code/<WORKSPACE_NAME>` |
| `<DEV_PORT>` | Loopback port a development server listens on |
| `<OTHER_PORT>` | Loopback port of a second development server, if you run one |
| `<1PASSWORD_AGENT_SOCKET>` | 1Password SSH Agent socket path on the client |

---

## Architecture

```text
                         PUBLIC INTERNET
                               │
          public SSH, HTTP, HTTPS and app ports: BLOCKED
                               │
                    ┌──────────┴──────────┐
                    │  CLOUD FIREWALL     │
                    │ inbound allow:      │
                    │ UDP 41641 only      │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │ VPS                 │
                    │ Ubuntu / x86_64     │
                    │                     │
                    │ OpenSSH             │
                    │ Herdr               │
                    │ Claude Code         │
                    │ Codex               │
                    │ your code + Git     │
                    │ dev servers         │
                    └───┬─────────────┬───┘
                        │             │
       loopback only    │             │ outbound internet allowed
       127.0.0.1        │             ├── model APIs
       └── dev servers  │             ├── GitHub
                        │             ├── package registries
                 Tailscale Serve      └── websites/browser traffic
                 private HTTPS
                        │
               ┌────────┴────────┐
               │    TAILNET      │
               └──────┬─────┬────┘
                      │     │
              ┌───────▼─┐ ┌─▼──────────┐
              │ Laptop  │ │ iPhone     │
              │         │ │            │
              │ Herdr   │ │ Tailscale  │
              │ VS Code │ │ Moshi/Mosh │
              │ Codex   │ │ Herdr      │
              │ Browser │ │ Browser    │
              └─────────┘ └────────────┘
```

### The key networking idea

The cloud firewall is the outer wall. Tailscale is the private path through it.

The server keeps full outbound access to model providers, GitHub, package registries, and websites. The restriction is on unsolicited inbound traffic. Nothing you run listens on a public interface. Anything with a web UI binds to `127.0.0.1` and reaches you through Tailscale Serve.

Do not confuse **Tailscale Serve** with **Tailscale Funnel**:

- Serve: private to your tailnet.
- Funnel: public internet exposure.

This design uses Serve and never Funnel.

---

## Security model

### 1. Cloud firewall

Bootstrap state:

```text
TCP 22      source <CLIENT_PUBLIC_IPV4>/32  temporary SSH
UDP 41641   source any IPv4 and IPv6        Tailscale direct connectivity
everything else inbound                     blocked
outbound rules                              none, meaning outbound allowed
```

Final state, after SSH over Tailscale is proven:

```text
UDP 41641   source any IPv4 and IPv6        allowed
TCP 22 public                               blocked
TCP 80/443 public                           blocked
all application ports public                blocked
outbound                                    allowed
```

UDP 41641 improves the chance of a direct Tailscale path. Tailscale can relay if it has to, but this is the only public inbound rule worth keeping.

### 2. SSH authentication

- Generate a dedicated Ed25519 key in 1Password.
- Keep the private key in 1Password.
- Give the provider only the public key.
- Configure the client's OpenSSH to use the 1Password SSH Agent.
- Connect as root only during bootstrap.
- Create a normal user with `sudo` and test it in a second terminal before hardening SSH.
- Disable root login, password login, and keyboard-interactive login.
- Do not forward your SSH agent into the VPS.

1Password is not a requirement. Without it, generate the key with `ssh-keygen -t ed25519 -C "workbox"`, give it a passphrase, load it with `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`, and omit the `IdentityAgent` line below. Nothing else changes.

Your `~/.ssh/config`:

```ssh-config
Host workbox
  HostName <VPS_MAGICDNS_FQDN>
  User <ADMIN_USER>
  ServerAliveInterval 60
  ServerAliveCountMax 3
  ForwardAgent no

Host *
  IdentityAgent "<1PASSWORD_AGENT_SOCKET>"
```

Set this up properly and name the host well. VS Code and the Codex desktop app both read this file to discover remote hosts, so `workbox` becomes the name you pick from a menu in both of them.

Prefer the MagicDNS hostname over a raw `100.x` address. It is readable and avoids hardcoding a tailnet IP into every client.

### 3. SSH server hardening

Create a drop-in file under `/etc/ssh/sshd_config.d/`. **The filename matters here.** Ubuntu's main `sshd_config` includes that directory from the top of the file, included files are read in lexical order, and OpenSSH uses the *first* value it obtains for each keyword. Ubuntu cloud images ship a `50-cloud-init.conf` containing `PasswordAuthentication yes`, so a hardening file named `99-something.conf` loses to it and password login silently stays enabled.

Name the file so it sorts ahead of `50-cloud-init.conf`:

```bash
sudo tee /etc/ssh/sshd_config.d/01-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF
```

Validate the syntax, then check the *effective* merged configuration rather than trusting the file you just wrote:

```bash
sudo sshd -t
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication'
```

Expected:

```text
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
```

`sshd -T` is the only honest check at this step. If it still reports `passwordauthentication yes`, another drop-in is winning: list `/etc/ssh/sshd_config.d/` and resolve the conflict before going any further.

Then reload:

```bash
sudo systemctl reload ssh
```

Recent Ubuntu releases socket-activate SSH. Reloading `ssh` applies the authentication settings above. If you later change `Port`, `AddressFamily`, or `ListenAddress`, keep those settings in `sshd_config` or a file under `/etc/ssh/sshd_config.d/`, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

Keep the existing session open and prove a new `ssh workbox` session plus `sudo whoami` before closing the old one.

### 4. Secrets

Do not bulk-copy `.env` files, private keys, PEM files, browser sessions, or authentication artifacts onto the server. Recreate each one deliberately, once you know why the box needs it.

- Never put credentials in Git.
- Use `chmod 600` on secret files.
- Do not reuse your login key for unattended jobs.
- Authenticate headless tools through their supported device or browser flows.
- Give agents the narrowest credentials that let them do the job.

That last one matters more here than on a laptop. An agent on an always-on server with broad API tokens can do a lot of damage while you are asleep.

### 5. Disk encryption caveat

FileVault does not follow you to the VPS. The server disk is not encrypted at rest under your control, and the provider controls the underlying infrastructure. Restic can encrypt backups client-side, but that does not encrypt the live filesystem.

Decide whether that trust model is acceptable before you put sensitive material on the box.

### 6. Break-glass access

This design removes every public inbound path except Tailscale, which makes Tailscale a single point of failure for administrative access. Two things must be true before you delete the public SSH rule:

- **Key expiry is disabled on the server node, or the node is tagged.** Tailscale node keys expire every 180 days by default. Tagged devices have key expiry disabled by default, which is why tagging servers is the usual answer. Without this, the machine drops off the tailnet roughly six months later and there is no SSH path left to fix it.
- **You know how to reach the provider's web console.** It attaches to the server's virtual display and depends on neither SSH, nor Tailscale, nor the network stack.

The console is your recovery path when the tailnet is unreachable, when Tailscale fails to come up after a kernel upgrade, or when a firewall change goes wrong. Log into it once during the build, while nothing is broken, so the first time you use it is not during an outage.

---

## The interfaces

This is the part that makes a remote box feel like a local one. You are not picking one of these. They are four views of the same files, and you switch between them without anything being copied or synced.

### Herdr: the terminal

[Herdr](https://herdr.dev/) is a terminal multiplexer built around AI coding agents. Like tmux it keeps panes and sessions alive across disconnections, and on top of that it tracks whether each agent is working, blocked, done, or idle. It detects Claude Code, Codex, and several others by process name and output patterns.

That state awareness is the reason it beats plain tmux here. With five agents running you want to know which one is waiting on you, not scroll through five panes to find out.

Install it on both machines. From your laptop:

```bash
herdr --remote workbox
```

From a shell already on the VPS:

```bash
cd <WORKSPACE_ROOT>
herdr
```

Do not run `herdr --remote workbox` from inside workbox. Remote mode belongs on the client.

Use it for:

- agent sessions that survive closing the laptop;
- several agents from different providers side by side;
- long-running dev servers and logs;
- reattaching from another device;
- mobile access through Moshi.

### VS Code Remote SSH: files and workspace

VS Code stays on your laptop while its server, terminals, language tooling, and extensions run on the VPS.

1. **Remote-SSH: Connect to Host**, pick `workbox`.
2. Open `<WORKSPACE_ROOT>`.
3. Confirm the lower-left indicator reads `SSH: workbox`.
4. Confirm `pwd` prints the Linux path, not your old local one.
5. Install your extensions into `SSH: workbox` when VS Code offers.

This is the interface for the things a terminal is bad at. Dragging files in from your desktop, browsing a large unfamiliar tree, diffing, and reading through a change before you accept it. Drag and drop into the explorer uploads straight to the server.

The Ports panel forwards a VPS port to your laptop when you want something quickly and temporarily. For anything you open repeatedly, use Tailscale Serve instead.

### Codex desktop: your chats on the remote box

The Codex desktop app connects over SSH too, which means the chats running on your server show up in the desktop client rather than only as a terminal pane.

Open **Settings, then Connections**, add or enable the SSH host, and pick a remote project folder. The app reads your `~/.ssh/config`, so the `workbox` entry you already wrote appears on its own. From there you start new threads on the host or continue existing ones, and steer work with the normal desktop UI.

Two things to know:

- Codex must be installed and authenticated **on the VPS**, and `codex` has to be on the PATH of the remote user's login shell. The desktop app starts a remote app server through that shell. If `codex` lives in `~/.local/bin` and that is not on your login PATH, the connection fails in a way that looks like a network problem and is not.
- Remote threads have been reported not to reappear in the sidebar after restarting the desktop app, even though the sessions still exist on disk on the server. Check the current state of that before you rely on the sidebar as your history.

The nice property is that the terminal view and the desktop view are the same sessions on the same machine. Herdr for running several agents at once and watching which one needs you, the desktop client when you want to read a long exchange comfortably.

### Moshi: the phone

[Moshi](https://getmoshi.app/) is an iOS SSH and Mosh terminal with built-in Herdr and tmux support. The path is:

```text
iPhone Tailscale
      ↓
Moshi SSH/Mosh
      ↓
normal OpenSSH on workbox
      ↓
Herdr
      ↓
your agents, logs, shell
```

On the phone: install Tailscale and join the tailnet, install Moshi, turn on biometric protection for keys, and use a dedicated phone key from Moshi's Easy Pair.

On the VPS:

```bash
sudo apt install -y mosh
which mosh-server
moshi-hook host setup
```

Choose `<VPS_MAGICDNS_FQDN>` when it asks for an address, then scan the Easy Pair QR code. The public key lands in `<ADMIN_USER>`'s `authorized_keys` and the phone keeps the private half.

Mosh is what makes this usable on a phone. It survives switching between wifi and mobile data instead of dropping the session.

Do **not** open public Mosh ports for this. The traffic goes over Tailscale. Do **not** enable Tailscale SSH (`tailscale set --ssh=true`) unless you are deliberately redesigning the authentication model; this build uses normal OpenSSH through the Tailscale network.

The mobile path is the easiest part to leave half-finished, so verify each step:

```text
✓ mosh-server exists on the VPS
✓ Easy Pair completed
✓ Moshi connects using MagicDNS or the Tailscale IP
✓ the public IPv4 is not used by the saved connection
✓ Herdr opens from the phone
✓ the session survives a wifi to mobile-data switch
```

---

## Getting your code onto the box

### Starting fresh

Clone from Git and move on. Nothing in this guide requires an existing workspace.

```bash
mkdir -p ~/code && cd ~/code
git clone <your repo>
```

### Moving an existing workspace

If you have work that is not fully in Git, or a directory tree you have accumulated over years, copy it deliberately.

- Freeze the original during the cutover.
- Make the server copy canonical only after you have verified it.
- Copy source, Git history, documents, and databases.
- Rebuild dependencies on Linux rather than copying them.
- Do not copy `node_modules`, `.venv`, `.next`, caches, build output, or browser artifacts.
- Do not blindly copy secrets or session material.
- Preserve a dirty Git working tree as it is. Do not tidy it up during a migration.

Dry run first:

```bash
rsync -avhn --stats \
  --exclude='.DS_Store' \
  --exclude='node_modules/' \
  --exclude='.next/' \
  --exclude='.venv/' \
  --exclude='venv/' \
  --exclude='__pycache__/' \
  --exclude='.pytest_cache/' \
  --exclude='.mypy_cache/' \
  --exclude='dist/' \
  --exclude='build/' \
  --exclude='*.tsbuildinfo' \
  --exclude='.env' \
  --exclude='.env.*' \
  --exclude='*.key' \
  --exclude='*.pem' \
  --exclude='sessions.json' \
  "/path/on/laptop/<WORKSPACE_NAME>/" \
  workbox:code/<WORKSPACE_NAME>/
```

Review the whole dry-run list, paying attention to anything that looks like a credential. Then drop the `n` from `-avhn` and run it for real.

The `.env.*` exclusion also skips committed templates such as `.env.example`. Restore those from Git on the server rather than copying them over.

### Validate the copy

```bash
cd <WORKSPACE_ROOT>
du -sh .
git status --short
```

For SQLite databases, check integrity read-only:

```bash
python3 - <<'PY'
from pathlib import Path
import sqlite3

for path in sorted(Path('.').rglob('*.db')):
    try:
        db = sqlite3.connect(f"file:{path}?mode=ro", uri=True)
        result = db.execute("PRAGMA quick_check").fetchone()[0]
        db.close()
        print(f"{path}: {result}")
    except Exception as exc:
        print(f"{path}: ERROR: {exc}")
PY
```

Do not proceed if anything you care about reports something other than `ok`.

### Port the laptop assumptions

Have an agent do a read-only audit first, then fix what it finds. The usual suspects:

- `/Users/...` absolute paths;
- `launchd` plists and `caffeinate`;
- macOS Keychain assumptions;
- Finder or Dropbox desktop paths;
- copied macOS binaries;
- anything that assumes a GUI or an awake machine.

Create fresh virtual environments and reinstall Node dependencies from lockfiles. Then run your test suite on Linux before you call the move done.

---

## Keeping work alive

Herdr sessions and agent processes should survive you disconnecting. Enable lingering so the user session manager starts at boot and does not go away when you log out:

```bash
sudo loginctl enable-linger <ADMIN_USER>
loginctl show-user <ADMIN_USER> -p Linger
```

Expected:

```text
Linger=yes
```

If you have something that genuinely must run unattended, make it a `systemd --user` service rather than a pane in Herdr. Keep the unit file in Git, bind anything with a web UI to `127.0.0.1`, and put the full PATH in the unit, because systemd does not read your shell profile:

```ini
[Service]
Type=simple
WorkingDirectory=<WORKSPACE_ROOT>
Environment=PATH=/home/<ADMIN_USER>/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/bin/python3 <WORKSPACE_ROOT>/your_app.py
Restart=on-failure
RestartSec=5
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now your-app.service
systemctl --user status your-app.service
journalctl --user -u your-app.service -e
```

---

## Viewing a dev server privately

You will build things on this box that have a web UI, and you will want to look at them from your laptop browser.

Keep the server bound to loopback and put Tailscale Serve in front:

```bash
sudo tailscale serve --bg localhost:<DEV_PORT>
tailscale serve status
```

That gives you `https://<VPS_MAGICDNS_FQDN>/`, reachable from any device on your tailnet and from nowhere else. For a second service, use another HTTPS port:

```bash
sudo tailscale serve --bg --https=8443 localhost:<OTHER_PORT>
```

Adding the second route does not remove the first, but confirm that rather than assuming it. Record the version you built against with `tailscale version`; the CLI syntax has changed across releases. If these are rejected, check `tailscale serve --help` and keep the shape: an explicit `localhost:<port>` target, tailnet-only, background. Never substitute Funnel, which publishes to the public internet.

Two things that catch people out:

**`127.0.0.1` means the device running the browser.** A link to `http://127.0.0.1:<DEV_PORT>` on your laptop points at your laptop, not the server. If an app generates its own links, point them at the Serve URL.

**A proxy changes the browser-visible origin.** The browser sees HTTPS on a Tailscale hostname while your app sees HTTP on loopback, so apps with CSRF or Origin checks will reject requests. Add the exact Tailscale origin to the allowlist. Do not fix a `Bad Origin` error by turning the check off or using a wildcard.

---

## Backups

Agents delete things. Assume you will need to restore.

**Provider automatic backups** are the cheapest useful layer. Enable them before you put anything valuable on the box. Typically you get a daily backup rotating through a small number of slots, at a provider-chosen time, and a manual backup consumes a slot.

Know the limits:

- short rotating history;
- tied to the server and account lifecycle, so deleting the server can delete its backups;
- not provider-independent;
- a backup existing is not the same as a restore you have tested.

**Git** covers source and text. Commit more often than feels necessary when an agent is working.

**Off-provider Restic** is the upgrade, and it is optional. Do not count it as protection until it has actually run:

1. Choose a destination off this provider and a retention policy.
2. Generate a long random repository passphrase and store it in a password manager.
3. Use a dedicated credential with the narrowest scope that works.
4. Keep the config outside Git, mode `600`.
5. Initialize the repository.
6. Run the first backup by hand.
7. Run `restic check`.
8. Restore a representative set of files, and at least one database, to a temporary directory.
9. Validate what came back.
10. Remove the temporary restore.
11. Only now enable the timer and call it active.
12. Repeat the restore drill periodically.

> A configured timer is not a backup.

The recovery ladder:

```text
Small mistake                 → Git
Recent whole-server damage    → provider automatic backup
Older damage or provider loss → off-provider Restic
```

---

## Step-by-step build

Written so you can hand it to an AI assistant. One stage at a time, keep a working way in, report evidence at each checkpoint.

### Stage 1: Create the server

- A current x86 plan around 4 vCPU / 8 GB RAM is a comfortable starting point. Agent harnesses, language servers, browsers, and test suites are the load; the model inference happens in the provider's cloud. Memory pressure usually shows up first with several Chromium instances or multiple dev servers.
- Choose a region close to you. Latency to the server is what you feel day to day, not its distance from the model providers.
- Choose a current Ubuntu LTS image.
- Keep data on the system disk. Attached volumes have different backup behavior and need protecting separately.
- Enable automatic backups now, before anything valuable exists.
- Upload only the public half of a dedicated Ed25519 key.
- Prefer x86_64 for a first build to avoid architecture surprises.

Checkpoint: record plan, region, OS, disk, and backup status, without publishing IPs or fingerprints.

### Stage 2: Bootstrap firewall

- Allow TCP 22 only from `<CLIENT_PUBLIC_IPV4>/32`.
- Allow UDP 41641 from IPv4 and IPv6.
- Remove broad default SSH or ICMP rules you do not want.
- Leave outbound unrestricted.

Checkpoint: public SSH works only from your current IP.

### Stage 3: Ubuntu and Tailscale

Root, initial session only:

```bash
apt update
apt full-upgrade -y
apt install -y curl
```

Install Tailscale from its current official Linux instructions, join your tailnet, and record:

```bash
tailscale status
tailscale ip -4
```

Install Tailscale on your laptop and join the same tailnet.

Then disable key expiry for the server in the Tailscale admin console, or tag the node, which disables key expiry by default. Skipping this is the single most likely way to lose access to a machine built like this: once Stage 4 removes public SSH, an expired node key leaves no route in except the provider console.

Log into the provider's web console once now, while everything works.

Checkpoint: keep the public-IP SSH window open and prove a new SSH connection to `<VPS_TAILSCALE_IP>` in a second terminal.

### Stage 4: Remove public SSH

Only after the second-terminal Tailscale connection succeeds, key expiry is disabled, and you have used the web console once:

- delete the temporary public TCP 22 rule;
- keep UDP 41641;
- verify public-IP SSH now times out;
- verify SSH over Tailscale still works.

Checkpoint: public SSH fails, private path works.

### Stage 5: Normal account, then harden

```bash
adduser <ADMIN_USER>
usermod -aG sudo <ADMIN_USER>
mkdir -p /home/<ADMIN_USER>/.ssh
cp /root/.ssh/authorized_keys /home/<ADMIN_USER>/.ssh/authorized_keys
chown -R <ADMIN_USER>:<ADMIN_USER> /home/<ADMIN_USER>/.ssh
chmod 700 /home/<ADMIN_USER>/.ssh
chmod 600 /home/<ADMIN_USER>/.ssh/authorized_keys
```

Test a fresh connection and `sudo whoami`. Add the `workbox` entry to your SSH config. Then write `01-hardening.conf`, verify with `sshd -T`, reload, and test again before closing the root session.

Checkpoint: `ssh workbox` lands as `<ADMIN_USER>`, `sudo whoami` returns `root`, and `sshd -T` confirms root login and password auth are off.

### Stage 6: Base toolchain

Install Git, curl, wget, unzip, jq, ripgrep, build tools, Python with venv support, pip, process tools, Bubblewrap if Codex needs it, plus whatever Node and browser dependencies your projects use.

Put `~/.local/bin` on the interactive shell PATH, and remember it must also be on the **login shell** PATH for the Codex desktop app to find `codex` later.

Checkpoint: your CLI tools run as the normal user.

### Stage 7: Install and authenticate the agents

- Install Herdr on the VPS and on your laptop.
- Install Claude Code on the VPS.
- Install Codex on the VPS.
- Authenticate through the supported device or browser flows for a headless server.
- Do not copy raw auth files across unless official guidance says to.

Checkpoint: a harmless read-only task succeeds in each agent, on the VPS.

### Stage 8: Get your code onto the box

Clone fresh, or run the dry-run rsync, review it, transfer, then check Git and SQLite integrity and rebuild dependencies for Linux.

Checkpoint: the workspace is at `<WORKSPACE_ROOT>`, databases report `ok`, tests pass on Linux, and the original is untouched.

### Stage 9: Connect your interfaces

- `herdr --remote workbox` from the laptop.
- VS Code Remote SSH into `workbox`, extensions installed remotely.
- Codex desktop, Settings then Connections, SSH host `workbox`, remote folder selected.
- Enable lingering and confirm a Herdr session survives a disconnect.
- Optional: Tailscale and Moshi on the phone, Mosh and the host helper on the VPS.

Checkpoint: the same work is reachable from terminal, editor, desktop client, and phone, with no public inbound rule.

### Stage 10: Confirm backups

- Verify automatic backups are enabled and at least one exists.
- Note the rotation limit and that deleting the server can delete them.
- Take a manual backup before major changes.

Checkpoint: backups are visible and their limits are written down.

### Stage 11: Optional off-provider Restic

Treat it as a separate project with its own credentials and a real restore drill. Do not report it done because a script exists.

Checkpoint: manual backup, `restic check`, test restore, validation, cleanup, and timer enablement all pass.

---

## Operational checklist

### Daily use

```text
Laptop or phone wakes
→ Tailscale connects
→ herdr --remote workbox, or VS Code, or the Codex desktop app
→ your sessions are where you left them
```

### Health check

```bash
ssh workbox
systemctl --user --failed
tailscale status
tailscale serve status
```

### Before a major change

- commit anything you care about;
- confirm automatic backups are active;
- consider a manual backup;
- keep a working SSH session open during firewall or SSH changes;
- never combine firewall, SSH, and application changes into one unreviewed step.

### After a reboot

```text
✓ Tailscale online
✓ Linger=yes
✓ Serve routes present
✓ no failed user units
✓ Herdr reachable
```

---

## Common failure modes

### The server is unreachable entirely

Tailscale is the only inbound path, so expect this eventually. Open the provider's web console and work from there: check `tailscale status`, `systemctl status tailscaled`, and whether the node key expired. If it expired, reauthenticate with `tailscale up`, then disable key expiry so it cannot recur.

### `127.0.0.1 refused to connect`

`127.0.0.1` always means the device running the browser. Use the Serve URL, or forward the port through VS Code for a quick look.

### `Bad Origin` on a dev server

Your app has not approved the exact Tailscale HTTPS origin. Add that literal origin. Do not disable the check or use a wildcard.

### Codex desktop will not connect to the host

Confirm `codex` is installed, authenticated, and on the PATH of the remote user's **login** shell. The app starts its remote server through that shell, so a tool that only works in your interactive shell will not be found.

### Herdr command missing after install

Add `~/.local/bin` to PATH or start a new shell. Add it explicitly to any systemd unit too.

### Sessions die when you disconnect

Check `Linger=yes`. For anything that must not die, use a systemd user service rather than a terminal pane.

### Moshi cannot start a Mosh session

Confirm `mosh-server` exists, the phone is on the tailnet, and the saved host is MagicDNS or the Tailscale IP rather than the public address. Do not solve it by opening public UDP ranges.

---

## Copyable brief for an AI assistant

Replace the placeholders before using this. Keep the filled-in copy private.

```text
Set up a private Ubuntu VPS as my main machine for AI coding work, replacing my laptop as the place where agents actually run.

Goals:
- The VPS holds the canonical workspace at <WORKSPACE_ROOT>.
- Claude Code, Codex, and Herdr run on the VPS, not locally.
- No public SSH and no public web service remains after bootstrap.
- Normal outbound internet keeps working.
- Access is standard OpenSSH over Tailscale.
- My client uses a dedicated Ed25519 key in the 1Password SSH Agent.
- Day-to-day access uses the SSH alias workbox and the non-root user <ADMIN_USER>.
- Herdr, VS Code Remote SSH, and the Codex desktop app all reach the same files.
- Dev servers bind to 127.0.0.1 and are reachable only through Tailscale Serve.
- Do not use Tailscale Funnel.
- Provider automatic backups are enabled and verified.
- Off-provider Restic is a later, optional phase unless I authorize it and supply the destination and passphrase.

Safety constraints:
- Work one stage at a time and stop at every checkpoint.
- Before changing firewall or SSH settings, keep a session open and prove a second path.
- Never remove the temporary public SSH rule until SSH over Tailscale succeeds, key expiry is disabled on the server node, and the provider web console has been tested.
- Never leave key expiry enabled on the server node; it removes all access roughly 180 days later.
- Never write an sshd drop-in that sorts after 50-cloud-init.conf, and always confirm hardening with sshd -T rather than by reading the file.
- Never bind a service to 0.0.0.0.
- Never open public HTTP, HTTPS, application, or broad Mosh ports.
- Never enable Tailscale SSH; use normal OpenSSH over Tailscale.
- Never disable CSRF or Origin checks, or replace them with wildcards.
- Never copy, print, commit, or invent credentials.
- Never reset, clean, or discard an existing dirty Git working tree.
- Use dry runs before transferring or deleting files.
- Do not call a backup complete until a restore test passes.

Execution order:
1. Record the chosen server, region, OS, backup setting, and firewall.
2. Bootstrap SSH from <CLIENT_PUBLIC_IPV4>/32 and allow UDP 41641.
3. Install Tailscale and prove SSH to <VPS_TAILSCALE_IP> in a second terminal.
4. Disable Tailscale key expiry on the server node, verify the provider web console works, then remove public TCP 22 and verify the public route fails.
5. Create <ADMIN_USER>, prove SSH and sudo, add the workbox alias, then harden sshd via /etc/ssh/sshd_config.d/01-hardening.conf and verify with sshd -T.
6. Install the base Linux toolchain, with ~/.local/bin on both the interactive and login shell PATH.
7. Install and authenticate Herdr, Claude Code, and Codex on the VPS using headless flows.
8. Clone fresh, or dry-run and perform a sanitized workspace transfer, then validate Git and SQLite and rebuild dependencies.
9. Remove laptop-specific assumptions: absolute paths, launchd, caffeinate, Keychain, GUI dependencies.
10. Enable lingering and confirm Herdr sessions survive disconnection.
11. Connect VS Code Remote SSH and the Codex desktop app to the workbox host.
12. Configure tailnet-only Tailscale Serve for any dev server I need in a browser, preserving CSRF and Origin checks.
13. Verify automatic backups and document their limitations.
14. Optionally set up Herdr access from the phone through Tailscale and Moshi.
15. If separately authorized, implement off-provider Restic and complete a restore drill.

At each checkpoint report:
- what changed;
- commands used, with secrets redacted;
- test evidence;
- current firewall rules and listening sockets;
- backup status, distinguishing configured from restore-tested;
- any manual action still required.

Do not silently expand scope. If current tool syntax differs from this brief, consult the official documentation, explain the difference, and preserve the architecture and safety boundaries above.
```

---

## Final perspective

The useful outcome is not a pile of server infrastructure. It is that the machine doing your work is not the machine you carry around.

```text
Tailscale connects
→ your sessions are still running
→ agents kept working while the laptop was shut
→ terminal, editor, desktop client, and phone all see the same files
→ mistakes have a way back
```

One understandable always-on box, private inbound access, persistent agent tooling, and recovery layers that are real rather than merely configured.

---

## License

This guide is released into the public domain under [CC0 1.0 Universal](LICENSE). No attribution required. Copy it, adapt it, publish your own version.

It describes one working setup and is provided as-is. Verify current documentation for Ubuntu, Tailscale, your VPS provider, Herdr, Moshi, Claude Code, and Codex before running any of it on a machine you care about.
