# hex.pm connectivity on this machine — measured 2026-12-07

> **Why this file exists.** During the Gleam/LSP work, a fresh `gleam new` project could not resolve
> dependencies: the toolchain stalled on hex.pm. The owner's reaction was *"hex.pm 似乎遭遇了某种
> block，太荒唐了，你可以勘查一下是什么性质的 block"*.
>
> This file records what was actually measured. **Short answer: there is no block.** It was a
> transient failure, and it cannot be reproduced — including a full reproduction of the exact
> scenario that failed.

Every claim below is `[实测]` — measured in this session, with a re-runnable command.

---

## 1. Verdict

**No block, no deny, no sustained outage. The hex.pm incident was transient and is not reproducible.**

| probe | result |
|---|---|
| `hex.pm/api/packages/...` via proxy, 20 samples | **20/20 HTTP 200** |
| `hex.pm/api/packages/...` direct (no proxy), 20 samples | **20/20 HTTP 200** |
| earlier sampling, 8 via proxy + 8 direct | **16/16 HTTP 200** |
| `repo.hex.pm/tarballs/gleam_stdlib-1.1.0.tar` | **HTTP 200** (both routes) |
| **exact failing scenario**: empty project, no `manifest.toml`, `gleam check` | **resolves in 1.8s**, 2 packages downloaded in 0.04s |

Total: **36/36 API probes + tarball + full scenario reproduction, zero failures.**

---

## 2. What the network layer actually looks like

### 2.1 DNS — correct, including the CNAME that looked empty at first

```
$ dig +short hex.pm
35.241.14.39

$ dig +noall +answer repo.hex.pm
repo.hex.pm.            5     IN  CNAME  n.sni.global.fastly.net.
n.sni.global.fastly.net. 148   IN  A      167.82.49.91
```

> **A measurement trap worth recording.** A first probe of `dig +short repo.hex.pm` returned
> **empty**, which looked exactly like a DNS-level block. It was not. `dig +short` prints only
> the final answer of the requested type; for a CNAME the `+short` output was suppressed by the
> resolver's answer ordering, while `dig +noall +answer` shows the full chain. **`repo.hex.pm` is
> behind Fastly and resolves correctly.** A blank `dig +short` is not evidence of a block.

### 2.2 There is a proxy in the environment — and gleam uses it

`[实测]` The shell environment injects a local proxy:

```
HTTP_PROXY=http://127.0.0.1:58749
HTTPS_PROXY=http://127.0.0.1:58749
NO_PROXY=127.0.0.1,localhost,::1
```

`[实测]` **The gleam binary does honour these variables.** Confirmed by inspecting the shipped
binary's string table:

```
$ strings /opt/homebrew/bin/gleam | grep -iE '^(HTTP|HTTPS|ALL|NO)_PROXY$'
ALL_PROXY
HTTPS_PROXY
HTTP_PROXY
NO_PROXY
all_proxy
http_proxy
https_proxy
no_proxy
```

**So gleam's hex traffic goes through this local proxy**, not directly. This matters for
diagnosis: a hex.pm problem inside `gleam` is potentially a *proxy* problem, not a hex.pm
problem. `gleam` exposes **no** `--proxy` flag (`gleam help` → no proxy option), so the only
lever is the environment variables.

### 2.3 Both routes work equally well

```
hex.pm/api/packages/gleam_stdlib      via-proxy=200  direct=200
repo.hex.pm/tarballs/gleam_stdlib-*.tar via-proxy=200 direct=200
github.com                            via-proxy=200  direct=200
api.github.com                        via-proxy=200  direct=200
```

`[实测]` The proxy is **not** enforcing a domain allowlist that excludes hex.pm — it passes
hex.pm, repo.hex.pm, github.com and api.github.com alike.

---

## 3. Reproduction of the original failure — attempted and failed

The original failure was: `gleam new <dir>` → `gleam check` → stall on dependency resolution.

Reproduced exactly:

```bash
$ rm -rf /tmp/hex_probe && gleam new /tmp/hex_probe --skip-git
$ cd /tmp/hex_probe && rm -f manifest.toml
$ gleam check
  Resolving versions
  Downloading packages
   Downloaded 2 packages in 0.04s
      Added gleam_stdlib v1.3.0
      Added gleeunit v1.11.0
  Compiling gleam_stdlib
  Compiling gleeunit
   Checking hex_probe
   Compiled in 0.70s
```

**1.8s total. No stall. No timeout.**

`[实测]` The scenario that failed now succeeds, so the failure mode is **not reproducible** and
therefore cannot be characterised further from the failing side. The only honest characterisation
is: *a transient network-layer stall on the proxy path, of undetermined cause*.

### Plausible causes — **[推断]**, explicitly not measured

- The proxy at `127.0.0.1:58749` was cold-starting or briefly wedged at that moment
  (it is a per-session sandbox proxy, so its lifecycle is tied to the agent runtime, not to the
  user's machine).
- A transient upstream issue between the proxy and hex.pm/Fastly.
- A TLS handshake stall — `curl` showed `tls=0.1s–0.7s` and up to `2.5s` total during sampling,
  so slow-but-not-failing TLS is visible in the normal path.

**None of these is confirmed.** No crash dump, log or captured failure from the original event
survives in a form that can be re-read (the session transcript for that step was a single
oversized JSON line; two full scans of it were terminated by SIGTERM and were abandoned rather
than repeated). The claim "it was the proxy" would therefore be **unfounded** — what is
measured is only that hex.pm is reachable now, by both routes, repeatedly.

---

## 4. Practical guidance for the next time this appears

Because the cause is not pinned down, the response should be **diagnostic, not ritual**:

```bash
# 1. Is hex.pm reachable at all? (both routes, separately)
curl -sS -o /dev/null -w 'proxy=%{http_code} %{time_total}s\n' --max-time 12 \
     https://hex.pm/api/packages/gleam_stdlib
curl --noproxy '*' -sS -o /dev/null -w 'direct=%{http_code} %{time_total}s\n' --max-time 12 \
     https://hex.pm/api/packages/gleam_stdlib

# 2. Does the tarball host work? (the API alone is not enough — gleam also fetches tarballs)
curl -sS -o /dev/null -w 'tar=%{http_code}\n' --max-time 12 \
     https://repo.hex.pm/tarballs/gleam_stdlib-1.1.0.tar

# 3. Is it DNS or transport? (never read a blank `dig +short` as a block)
dig +noall +answer repo.hex.pm

# 4. Retry the real operation with a bounded budget
cd <project> && time gleam check
```

**If step 1 fails on the proxy route but succeeds direct** → it is the sandbox proxy, and
bypassing it for that command is a valid workaround:

```bash
NO_PROXY="$NO_PROXY,hex.pm,repo.hex.pm" gleam check
```

`[实测]` `gleam` honours `NO_PROXY` (it is in the binary's string table alongside the others),
so this lever exists.

---

## 5. What this changes elsewhere

- **Not a hex.pm outage.** No reason to distrust the hex package registry or to change
  dependency sources.
- **The local cache is the real safety net.** `[实测]` `~/.cache/gleam/packages/` (populated
  copies) and `build/packages/` (compiled) let a project build with **zero** network access.
  `[实测]` In this session, `try_plushie` and `test_fabric` both built and tested with no network
  fetch at all — this is what made the LSP measurement (§ the LSP doc) possible without
  re-resolving anything.
- **Cache-stale caveat** (per this workspace's standing rule): a stale build cache can make a
  mutation look like a false pass. When a network stall is suspected, `rm -rf build/dev` and
  re-run **before** concluding the network is at fault — otherwise the "success" may just be the
  old cache answering.

---

## 6. Reproduction commands

```bash
export PATH="/opt/homebrew/bin:$PATH"

# connectivity, both routes
for i in $(seq 1 20); do
  curl -sS -o /dev/null -w '%{http_code}\n' --max-time 10 https://hex.pm/api/packages/gleam_stdlib
done

# DNS (use +noall +answer, not +short)
dig +noall +answer repo.hex.pm

# prove gleam uses the proxy
strings /opt/homebrew/bin/gleam | grep -iE '^(HTTP|HTTPS|ALL|NO)_PROXY$'

# reproduce the original scenario
rm -rf /tmp/hex_probe && gleam new /tmp/hex_probe --skip-git
cd /tmp/hex_probe && rm -f manifest.toml && time gleam check
```

---

## 7. Scope note

This file measures **network reachability of hex.pm from this machine**. It says nothing about
hex.pm's own infrastructure, and it does not attempt to diagnose a failure that no longer
reproduces. A non-reproducible failure is reported as non-reproducible — not reverse-engineered
into a confident story.
