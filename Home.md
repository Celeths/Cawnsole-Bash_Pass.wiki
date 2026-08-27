# Bash Pass

## What is Bash Pass?
Bash Pass is a system tool for parasitizing active system sessions; it latches onto a host session and uses the host session's own credentials to "burrow in", letting your shell behave as if it was originally sourced from that session. 

## How Does Bash Pass Work?

Bash Pass detects active system sessions with `loginctl`, then grafts the selected session's environment (`user`, `uid`, `tty`, and session type) into a fresh interactive shell running as the target user. The shell behaves as if it was originally sourced[ from the target](url) session.

When the target session ends, or Bash Pass itself is closed, all non-detached processes started through it are ended as well.

#### Security Notice
Bash Pass is basically a backdoor to your system sessions. The only real security measure Bash Pass has is the requirement of root access to run, *but that is more of a necessity for functionality than a security measure*. The program is insecure by design. That means YOU are the security measure. Do not let strangers use this app on your system. Don't be a dunce in general. 

## Index

### [Requirements](Celeths/Cawnsole-Bash_Pass/wiki/Requirements)
### [Requirements](/Cawnsole-Bash_Pass/wiki/Requirements)
### [Requirements](/wiki/Requirements)
### [Requirements](wiki/Requirements)

### Installation

### Using Bash Pass

#### Arguments

#### Use Case Examples

### Notices

### License

### Disclaimer
