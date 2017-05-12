# Usage example: _starting an ssh server_

This example demontrates how to run an ssh server in a bash session.

## Requirements.

- Windows 10 Creators Update (or newer).
- Bash for Windows (WSL) with Ubuntu 16.04 (or newer).

## Preparations.

### Installing an `ssh` server.

To install ssh server, we'll run the following commands in bash on ubuntu:
```shell
$ sudo apt update
$ sudo apt install ssh
```

This installs a full-featured ssh server. However in current Windows Subsystem for Linux version it can not work as a windows or systemd service. Even if you manage to run it with `sudo service ssh restart` it will be terminated with the last `bash.exe` process death. This is where WSL Session Manager comes into play.

### Organizing privileged access to run out session.

We will need to run command  as `root`, but the `bash.exe` spawns an unpriviledged user shell.
`sudo` is a good way of executing command as `root`, but it often asks for password to authenticate the access.
For our usecase, we'll need unattended access to run our session command as `root`.

`sudo` can be configured via `/etc/sudoers.d` to allow running a single command without a password prompt.

```shell
$ echo '%sudo ALL= NOPASSWD: /usr/local/bin/runsshd' | sudo tee /etc/sudoers.d/runsshd
```

This allows for any user in `sudo` group to run the `/usr/local/bin/runsshd` without password.
A `/usr/local/bin/runsshd` path was just chosen for this example, you can use your own.

### Creating the session command.

Now we have to actually create the command at `/usr/local/bin/runsshd` to be used as our session.

We'll use the following for the purposes of this example:
```bash
#!/bin/bash
set -eo pipefail
REALUID="$(id -u)"
if [[ "$REALUID" != "0" ]]; then
  echo >&2 "Error: root is requierd, but you are $(id -un) (${REALUID})"
  exit 1
fi
service ssh restart
echo "Now sleeping infinitely"
exec sleep infinity
```

Create script file and mark it as an executable:
```shell
$ sudo edit /usr/local/bin/runsshd
$ sudo chmod +x /usr/local/bin/runsshd
```

### Verifying that everything done so far works.

Now we should be ready to advance, but before we'll check that it works when invloked manually.
Open new Bash for Windows console and run `sudo /usr/local/bin/runsshd`. You should see `Now sleeping infinitely` (and input no prompt after it). Open yet another new Bash on Windows instance, and run `ssh localhost`. You should be able to log in to your machine.

Now we're ready to proceed.

## Using WSL Session Manager.

Just run WSL Session Manager. It automatically starts the session command (by default `C:\Windows\System32\bash.exe -c 'exec sudo runsshd'`, but you can customize it) and then silently sits in the tray bar. When you exit the session manager, session command gets killed as well.

Pretty simple.

## What to do next.

You now have working WSL Session Manager that maintains an ssh server. So, what can we do with it?

- Add it to autostart. Will start SSH server automatically when you log in to Windows.
- Setup `sshfs` to access Linux files from Windows. I recommend using [dokan](https://dokan-dev.github.io/) with [win-sshfs](https://github.com/Foreveryone-cz/win-sshfs/releases) (you can use pre-release version for comatibility with latest dokan).