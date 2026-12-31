---
title: The proxy service — a second way out for Replicator's fetches
date: 2026-12-31
status: draft for the operator's review, with the six decisions marked (operator); not built
issue: "#1 (requirements: CannObserv/replicator#451)"
---

# The proxy service

## Intent

Some sites refuse Replicator's address. This service gives Replicator a second way out: it accepts a
`CONNECT` on one tailnet port, and carries the traffic through a proxy provider to the site.

The contract is Replicator's: the 19 requirements that end
[its design](https://github.com/CannObserv/replicator/blob/main/docs/plans/2026-12-31-451-proxy-routes-design.md#requirements-on-the-proxy-service).
This doc says how each is met, and settles what was left to this service.

**The rule the rest serves:** traffic leaves by the exit it was promised, through a provider, or the
service says no. It never substitutes another exit, another route or a direct connection.

### Non-goals

- Choosing which host takes a route, or when. Archiver does that.
- Politeness, retries and the destination check. Those are Replicator's.
- Any other caller, or any other protocol.
- Rights and platform terms (CannObserv/archiver#410, question 8). They come before any large batch.

### What would make this a failure

- A site is reached from this VM's own address.
- One delivery leaves by two exits and nobody is told.
- A passing fault is answered `403` or `404`, which closes a command for good.
- A provider's bill nobody expected.

## Decided by the operator, 2026-12-31

1. **Exits:** fixed addresses leased to us are preferred. Rotating pools are supported too.
2. **A YouTube test is a requirement for any provider we take on,** before anything is built on it.
3. **Routes live on the host,** not in this public repo.
4. **Spending:** a prepaid or capped provider account, and 50 GiB a month per route here.
5. **Each exit's address is checked hourly,** through the provider.
6. **Names:** port `9000`, node `proxy`, tag `tag:proxy`, VM `co-proxy` (`co-proxy.exe.xyz`).

**Still open:** a rotating route is billed by the gigabyte. Most providers list $3.50 to $8, so
50 GiB is about $190 to $430 a month. Proposed: **10 GiB for a rotating route,** until its use is known.

**Contacting a provider, opening an account and sending traffic through one each need the operator's go.**
So far, only public documentation has been read.

## Evidence

Measured on loopback on 2026-12-31: Python 3.14.8 on a Mac, a throwaway relay, and a made-up provider
that speaks TLS. Nothing left the host.

| Probe | Result |
|---|---|
| Relay from plain `CONNECT` to a provider over TLS | Works. About 1 CPU second per GiB, so 12 GiB costs about 12 s |
| 100 tunnels at once | None refused. Peak memory of the process 208 MiB, about 1.8 MiB a tunnel |
| Bytes the client sends before our `200` | Reach the site intact |
| One side closes only its sending half | Can't be passed on over TLS: asyncio reports it unsupported. The other direction stays open until a time limit |
| An HTTPS request of our own, inside a TLS tunnel | Works, so the service can check an exit's address |
| FastAPI on uvicorn, sent a `CONNECT` | `404` or `400`, and the tunnel's bytes are lost |

Read on 2026-12-31, with the operator's go: the public documentation of nine providers. The operator has
the names and the shortlist. This repo doesn't, for the same reason it doesn't hold the routes.

| Question | What nine providers say |
|---|---|
| Is video allowed? | **Often not.** One forbids YouTube on its leased addresses, one blocks streaming sites by default, one restricts "streaming" without naming YouTube, and one sells YouTube access separately. The rest don't say |
| Can a rotating exit fail instead of changing? | Yes at eight, always as an option. By default, seven change it silently |
| Does that exit last 4 hours? | Up to 24 hours or more at five. One stops at 2 hours, and one drops it after 60 idle seconds |
| Does the reply name the exit's address? | At two |
| How is a lost exit reported? | `410`, `502`, `503` or a code of their own. Some use `502` for other faults too |
| Does the gateway speak TLS? | For addresses leased to one customer, two document it. One says it doesn't |
| May the target be a bare address? | None says so plainly for `CONNECT` |
| Is `200` sent only once the site is reached? | None says |
| Is TLS to the site left alone? | One has unverified accounts install its own certificate, which would let it read the traffic |

## Approaches

**What answers the `CONNECT`**

| | Verdict |
|---|---|
| **A small asyncio listener of our own (chosen)** | The hard parts are the exit promise, the exact statuses and the spending limit. All are ours to write whatever carries the bytes. Same language, tests and deploy as the rest of the cohort |
| Squid | Can't do it: its documentation says added reply headers [don't apply to successful `CONNECT` replies](https://www.squid-cache.org/Doc/config/reply_header_add/), and every `200` must carry `Proxy-Exit-Id` |
| Envoy | Can [forward a `CONNECT`](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/upgrades). Exits, statuses and spending would still need our code beside it, plus a binary nobody in the cohort runs. Not tested |
| FastAPI | Can't do it (above) |

**What kind of exit**

| | Fixed, leased addresses **(preferred)** | A rotating pool with "sticky" sessions **(supported)** |
|---|---|---|
| One exit for 4 hours | By construction | Where the provider can hold a session that long, and fail instead of changing it |
| Knowing the exit changed | We know the address, and can check it | From the reply where the provider names the address; elsewhere from the hourly check |
| Price | By the address, often with traffic included | By the gigabyte |
| Whose connection it is | The provider's own | Often a private person's device |
| Getting past a site that refuses datacenters | **Less certain** | More likely |

## Decisions

### 1. Two kinds of exit

A route has one provider and one kind of exit. Kinds are never mixed in a route, so its name always means
one price and one behaviour. Archiver can be given a second route if a host needs the other kind.

| | `fixed` | `session` |
|---|---|---|
| An exit is | one address leased to us, and the login or port that selects it | one session at the provider, made for one token |
| A route has | a list, two to start | as many as there are live tokens |
| Its address is | in the config | learned at the first check |
| Used | wherever it works | where no leased address gets through |

**A provider's rotating pool can be used only if it can:**
- **fail when an exit is lost,** and not replace it. That option is always on;
- **keep a session for 4 hours,** however long the gaps.

Without both, requirements 8 and 9 can't be met, so the route isn't added.

### 2. One exit per token

- **A new token gets an exit:** on a `fixed` route, the one with the fewest live tokens; on a `session`
  route, a new session with a random name. The choice is saved before the `200`, and holds for 4 hours
  from the first connection.
- **It's kept on disk,** in SQLite in the service's state directory. A restart or a new exit in the list
  therefore moves nobody. A lost file costs one retry: Replicator sees the exit id change.
- **`Proxy-Exit-Id` is a random label,** never the address. A fixed exit gets its own when it's added to
  the config; a session gets one when it's made. A replaced address is a new exit with a new label.
- **An exit is lost** when it's taken out of the config, when the provider says so, or when it's found to
  have another address. Its tokens then get `410`. New tokens go to the other exits, or to a new session. A
  `fixed` route with none left is `503`.
- **The check:** one small HTTPS request through the exit to the provider's own "what is my address" page.
  A fixed exit is checked hourly. A session is checked when it's made, then hourly while its token lives.
  A failed check isn't a lost exit; a different address is.
- **Where the provider names the address on each reply,** that is compared every time, and a change is
  caught at once. Elsewhere, a silent swap can go unseen for up to an hour.
- **Where a lost exit and an unreachable site get the same reply,** the answer is `502`, and the exit is
  checked straight away. If it's gone, the token's next connection gets `410`.

### 3. Routes and credentials

`/etc/proxy/routes.toml` holds the routes, and one root-only file per route holds its password, handed
over by systemd. Neither is in this repo, which is public: the list says how we reach sites that refuse
us. The repo ships an example and `proxy routes check`, which validates the file and prints no secret.

```toml
[routes.video-us]
exits = "fixed"
gateway = "gateway.example.net:443"   # always TLS, certificate verified
dial = "address"                      # or "name", where the provider takes only names
site_unreachable = ["502"]            # provider replies that mean 502 here
host_refused = []                     # that mean 403 here; empty until one is seen
exit_lost = []                        # that mean 410 here
exit_header = ""                      # the reply header naming the exit's address, if there is one
check_url = "https://ip.example.net/"
monthly_gib = 50

[[routes.video-us.fixed]]
id = "k3f9wq"
address = "198.51.100.7"
username = "account-ip-198.51.100.7"

[routes.video-us-2]
exits = "session"
username = "account-session-{session}-hold-240m-no-switch"
exit_lost = ["410"]
monthly_gib = 10
# gateway, dial, check_url and the rest as above
```

- **A reply can be matched by status alone, or by a status and a header,** since some providers put the
  reason in a header.
- **`{session}` may be in the username or the password.** Providers differ.
- **The gateway must speak TLS.** Otherwise our password and every site's name cross the internet in the
  clear. A provider without it needs the operator's decision.
- **A bad file stops the start,** naming the line, never a value. A change takes a restart.

### 4. What a connection goes through

In this order; the first that fails answers.

| Check | Answer |
|---|---|
| The request's headers arrive within 10 s, in at most 16 KiB | closed, no answer |
| The token, compared in constant time | `407` |
| The method is `CONNECT` | `405` |
| `Proxy-Route` and `Proxy-Exit` are there and well formed, and the target is an address | `400` |
| The route exists | `404` |
| The port is 443 and the address is public | `403` |
| The service isn't stopping, the route is under its limit, and fewer than 256 tunnels are open | `503` |
| The token's exit still exists | `410` |
| The exit can reach that kind of address (IPv6) | `502`, so Replicator tries the next one |
| The gateway answers within 5 s | `503` |
| The provider opens the tunnel within 12 s | `504` |
| The provider doesn't report the exit lost, or name another address | `410` |

- **17 s in all,** inside the 20 s Replicator allows.
- **`400` and `405` aren't in Replicator's table,** which makes a command wait on anything unlisted.
  That's right: both mean a bug, and neither should close a command.
- **Only a provider reply listed in the config becomes `403`.** Everything unrecognised is `503`, with an
  alert, and is added to the list once someone has read it.
- **The site's name is sent on only when `dial = "name"`.** It's never looked up here.
- **Two tokens may be valid at once,** so the shared token can be replaced without a gap.

### 5. Carrying the traffic

- **Bytes are copied both ways, unread,** with a small buffer, so a slow reader slows the sender.
- **A tunnel idle for 10 minutes is closed,** as is one open for 6 hours. The requirements are 5 minutes
  and 4 hours.
- **When the client stops sending,** the site may still be answering, so the tunnel stays until the idle
  limit. When the provider's side ends, what remains is delivered and the tunnel closes.
- **No retry of any kind.**

**One log line per connection,** when it ends: time, route, exit token, exit id, host name, port, bytes
each way, duration, and how it ended. The host name is the one Replicator sent. It's logged as data, with
anything but a valid name replaced. The shared token, passwords and usernames are never logged; a test
plants each and searches the output.

### 6. Spending and bandwidth

- **The provider's account is the real limit (operator):** prepaid, or with a hard cap.
- **Here, a monthly limit per route (operator):** 50 GiB, counted both ways and saved each minute. At 80% it alerts. At 100%
  new tunnels get `503`; open ones finish, so it can overrun by what they still carry.
- **Our own host is a limit too.** exe.dev counts outbound traffic for the whole account:
  [200 GB a month](https://exe.dev/docs/billing/personal) on a personal plan, or
  [50 GB per vCPU](https://exe.dev/docs/pools) on a work plan. Everything Replicator downloads through
  here leaves this VM once. Whether traffic between two of our VMs counts isn't stated, so assume it
  does. 50 GiB is about 100 videos of 500 MiB.

### 7. Health and alerts

**`GET /health` on loopback only,** same port number. It gives `revision`, `status`, `open_tunnels`, and
for each route its state, exits and month's use. No provider is named. The deploy reads `revision`; the
patch run's `inflight` line reads `open_tunnels`.

| co-status monitor | Reports |
|---|---|
| `co-proxy-live`, every minute | `ok` only if a connection to our own tailnet port, sent without a token, is answered `407`. Silence is the alarm |
| `co-proxy-routes`, every 5 minutes | `alert` with the fault: `route-down` (the gateway failed for 10 minutes, or refused our login), `exit-lost`, `provider-reply` (one we don't recognise), `budget` |

### 8. The host

- **VM:** `co-proxy`, Ubuntu 26.04, Python 3.14. The service needs little: 1 GiB of memory covers 256
  tunnels. Size it as its siblings are, because agents work there too.
- **Listens on** the tailnet address, port 9000, and nowhere else but the loopback health check. It waits
  for the address at boot, and fails if none comes.
- **Tailnet:** `tag:replicator` to `tag:proxy` on `tcp:9000`, and nothing else reaches that port.
- **Runs as** its own user, with a read-only system, no access to `/home`, and a raised file limit.
- **A development copy** listens on loopback, port 9001, against a fake provider. It never has a
  provider's credentials.

### 9. Restarts, deploys and patching

A restart cuts every tunnel, and a download can last hours.

- **On stop:** new connections get `503`, and open tunnels have 5 minutes to finish.
- **A deploy refuses while tunnels are open,** unless told to go ahead.
- **A patch run doesn't wait.** It reads `open_tunnels`, and stops if it isn't 0.
- **What a cut costs:** Replicator tries again. A plain download resumes; a YouTube one starts from its
  lookup and continues its partial file.

## The 19 requirements

| | Met by |
|---|---|
| 1, 2, 3 | Decisions 4 and 8 |
| 4, 5, 7 | Decisions 3 and 4. The code has one place that opens a connection, and it takes a gateway, never a target. A test holds that |
| 6 | `dial` per route, and `Proxy-Dialed` on every `200` |
| 8, 9, 10 | Decisions 1 and 2. **9 has a limit:** a swap the provider doesn't announce can go unseen for up to an hour |
| 11 | **Depends on the provider:** some may answer `200` before they reach the site. Stage C, step 4 |
| 12, 13 | Decision 4 |
| 14, 15 | Decision 5 |
| 16 | Decision 5 here. **Also depends on the provider's own limits.** Stage C, step 5 |
| 17 | The limit is 256 tunnels in all, none per token |
| 18, 19 | Decision 5 |

## Taking on a provider

**Every provider passes this before a route uses it (operator),** the first and any later one. A failure at
any step ends it. Each stage needs its own go.

**A. From the documentation.** It must:
- offer addresses leased to us alone, or a rotating pool that meets decision 1;
- offer its gateway over TLS;
- leave TLS to the site alone, for our kind of account;
- accept `CONNECT` on port 443, to a bare address or at least to a name;
- keep a tunnel open for 4 hours, and not close one idle for less than 5 minutes;
- be prepaid, or have a hard cap;
- say where its addresses come from. If from people's devices, they agreed to it.

**B. In writing, before paying:** that YouTube is allowed as a target, on the product we'd buy. Silence in
the documentation isn't a yes.

**C. With an account, by hand:**
1. **YouTube:** one public video's page and one format, through one exit. This comes first.
2. **A bare address** as the target.
3. **The address seen** by the provider's check page is the leased one, or stays the same through a session.
4. **An address where nothing listens:** does the provider still say `200`? If it does, requirement 11
   can't be met, and that goes to CannObserv/replicator#451.
5. **Long tunnels,** to a server of ours: idle for 5 minutes, and open for 4 hours.
6. **The failure replies:** a wrong password, a refused host, an unreachable site and, for a session, a lost
   exit. These fill in the route's lists, and become the fake provider's.

**If no leased address gets through to YouTube,** a rotating pool is tested next. If neither does, that goes
to CannObserv/replicator#451 before anything is built for YouTube. Other sites may still need a route.

**D. Between the two VMs, once both exist:** speed over the tailnet, and what a restart of `tailscaled`
does to an open tunnel.

## Order of work

1. This design, approved.
2. A provider, through stages A to C above.
3. The scaffold, once gregoryfoster/skills#958 ships.
4. The listener, the relay and the fake provider.
5. Exits of both kinds, state and the hourly check.
6. Limits, health and alerts.
7. The host: units, deploy, patching. Then stage D.
8. The operator gives Replicator the address, the port and the token.

Steps 4 to 7 are one issue each, filed once this is approved. Step 4 needs no account, so it can run
beside step 2.

## Not verified

- Anything a provider's documentation says: it was read, not tested. Prices are list prices.
- That any provider's exit gets past YouTube, or that any will agree to it.
- Speed or `CONNECT` over the tailnet. Every probe was on loopback, and on a Mac, not the VM.
- Whether exe.dev counts traffic between our own VMs.
- Replicator's own dialler, which isn't built yet.
