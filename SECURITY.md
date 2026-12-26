# Security Policy

This policy covers every repository in the VibePod organization that doesn't
have its own `SECURITY.md`.

## Supported versions

Security fixes land in the latest release of `vibepod-cli` and in the latest
published `vibepod/*` images (proxy, dashboard and agent images). Please
upgrade and check that the problem is still there before you report it.

## Reporting a vulnerability

Please don't open a public issue, discussion or pull request for a
vulnerability.

Report it privately instead: open the **Security** tab of the affected
repository and choose **Report a vulnerability**. If you aren't sure which
repository is affected, use
[vibepod-cli](https://github.com/VibePod/vibepod-cli/security/advisories/new).

Please include:

- the VibePod version (`vp version`) and the image tags involved;
- your operating system and container engine (Docker or Podman, rootless or
  not);
- the steps to reproduce, and what an attacker gains.

## What to expect

- We aim to acknowledge a report within 7 days.
- We'll keep you updated while we work on a fix, and agree on a disclosure
  date with you.
- Once a fix is released, we publish a GitHub security advisory and credit
  you, unless you'd rather stay anonymous.

## Scope

In scope:

- ways for a process inside an agent container to affect the host or other
  containers beyond what the documentation says it can;
- credentials leaking from VibePod's own stores, logs or dashboard;
- ways around the proxy's network filter or strict network mode;
- problems in the CLI, the proxy, the dashboard, the board and the
  VibePod-built images.

Out of scope:

- vulnerabilities in the agents themselves or in upstream base images, which
  should go to their maintainers (tell us too if VibePod makes them worse);
- behavior the documentation describes as intended, for example that the
  proxy records the traffic it forwards in its local database.
