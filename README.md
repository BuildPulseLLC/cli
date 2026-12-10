# BuildPulse CLI

`bp` is the BuildPulse command line. It opens a terminal inside a running CI job on BuildPulse runners, or runs one command there and gives you its output.

## Install

Homebrew (macOS and Linux):

```sh
brew install buildpulsellc/tap/bp
```

Or download the archive for your platform from the [latest release](https://github.com/BuildPulseLLC/cli/releases/latest), unpack it, and put `bp` on your `PATH`. Archives are published for macOS (Intel and Apple silicon), Linux (x64 and arm64) and Windows (x64). To check a download:

```sh
sha256sum -c checksums.txt --ignore-missing
```

`bp ssh` and `bp exec` also need the [AWS Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html), which carries the terminal. You do not need an AWS account or AWS credentials.

Check the install:

```sh
bp --version
```

## A terminal inside a running job

```sh
bp ssh https://github.com/your-org/your-repo/actions/runs/123/job/456
```

`bp` shows a short code and opens a BuildPulse page in your browser. If the page shows the same code, approve it there, and the terminal connects. You land inside the job's container, in its working directory, as the same user your steps run as.

One approval covers that job for up to 30 minutes, so later `bp ssh` and `bp exec` runs for the same job connect without another click.

## One command inside a running job

```sh
bp exec https://github.com/your-org/your-repo/actions/runs/123/job/456 -- ls -la
```

`bp exec` prints only the command's output and exits with the command's exit code. Exit code 124 means the command ran out of time (`--timeout`, 120 seconds by default), and 125 means `bp` itself could not run it. It is built for scripts and coding agents: after one approval by a person, an agent can run commands in that job for up to 30 minutes.

## Before it works

- The job runs on BuildPulse runners and is still running.
- An owner or admin has turned on Debug shell in the organization's settings on buildpulse.io.
- You are signed in to BuildPulse with GitHub and have write access to the repository.
- Your organization allows you to connect. By default that is its owners and admins, and the person who started the run. An owner or admin can widen it to everyone with write access.

Every session is recorded for the organization's owners and admins.

## Documentation

[buildpulse.io/docs/runners/debug-shell](https://buildpulse.io/docs/runners/debug-shell)

## Help

Email support@buildpulse.io.
