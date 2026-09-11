# Red Kite — Unraid templates

The Community Applications template for the [Red Kite](https://redkite.info) agent.

Red Kite watches a server by listening for it rather than by asking it. The agent says *"I am still
here"* to a hub outside the building every few minutes, and **the alarm is the absence of that
message, not the presence of one** — so a machine that loses power, loses its line, or is simply
switched off is noticed either way. Nothing is opened on your firewall, because nothing ever
connects inwards.

## What is here

| File | What |
|---|---|
| `redkite.xml` | The agent template: mounts, device rules and settings |
| `ca_profile.xml` | The repository profile Community Applications reads |

## Before you install it

**You need a hub.** Red Kite is self-hosted — you run the hub yourself, there is no account with
us, and we do not monitor anything for anybody. Start at [redkite.info](https://redkite.info); it
is free while it is in open beta.

Add this server on your hub first. It will show you an `rk_live_` token once, and that token is
what the template asks for.

## Installing without Community Applications

Copy `redkite.xml` into `/boot/config/plugins/dockerMan/templates-user/` on the server and it
appears on the Docker tab under **Add Container**, with every mount and device rule already set.

## Why the container asks for what it asks for

A monitoring container wanting the host's `/proc` deserves an explanation rather than a shrug, so
every mount is commented in `redkite.xml` itself. In short:

- **Everything is read-only.** The container writes nothing to the host at all.
- **`/proc` is the host's, not its own** — read at `/proc/1/mounts`. A container reading its own
  `/proc` reports perfect health for ever, about the wrong thing.
- **The device rules permit reading block devices and nothing else.** `b 8:* r`, `b 65:* r` and
  `b 259:* r` — the trailing `r` grants read, not write and not `mknod`. This container cannot alter
  a disk even in principle. It is **not** `--privileged`.
- **Sleeping disks stay asleep.** Every SMART read uses `-n standby`, and temperatures come from
  Unraid's own cached figures.

## The agent

Published in full and unobfuscated at
[redkite-info/redkite-agent](https://github.com/redkite-info/redkite-agent). It is a shell script;
read it before you run it, which is what it is there for.

**The agent never accepts instructions.** It sends and does not receive: no remote command
execution, no "run this script", no self-update that fetches code. Its entire network surface is one
outbound `POST` to your own hub.

## Licences, which are not the same for both parts

**This repository is MIT** — the templates, the metadata and these docs. Use it, fork it, correct
it, ship your own version of it.

**The agent is [PolyForm Shield 1.0.0](https://github.com/redkite-info/redkite-agent/blob/main/LICENSE.md)**,
which permits reading, running, changing and distributing it, but not using it to provide a
competing product. That is not an open source licence and is not presented as one.

The split is deliberate and the reason is practical: the packaging should be freely correctable by
anybody, and nothing about the licence on the product should get in the way of somebody fixing a
mount path.

## Something wrong?

Set the container's Console to `bash` and run:

```
redkite-unraid --diagnose
```

That prints everything the agent can and cannot see. It is safe to paste anywhere — the token is
redacted on the way out.

Then write to `contact@redkite.info`, which reaches an engineer rather than a ticket queue. Reports
of things Red Kite got wrong are more welcome than praise.
