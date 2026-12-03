# The lmu-osc-bot Account

Code

Our shared machine account for reaching GitHub from the OSC server

**`lmu-osc-bot`** is a machine account — a GitHub account that belongs to the OSC rather than to a person. Its primary purpose is to run `git pull` and `git push` against our repositories **from the OSC server**, so that no one has to put a personal GitHub account’s credentials on the server.

It is a shared account, so use it only for what it exists for: Git operations on the server. For your own work on your own machine, keep using your personal GitHub account.

## Access

**Felix and Malika** hold the login details, including the 2FA setup. Ask either of them if you need to use the account, although this should only be relevant if you are the one responsible for managing the OSC server i.e. the team technical developer. The finer details of how the account and its SSH key are configured are in the [`server-admin-howto`](https://gitlab.lrz.de/lmu-open-science-center/server-admin-howto) repository on [LRZ GitLab](../../lrz-gitlab/index.llms.md).

See [OSC Server](../../misc-topics/osc-server.llms.md) for the server itself.

Back to top
