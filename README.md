<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <img alt="runway" src="docs/logo-light.svg" width="520">
  </picture>
</p>

<p align="center"><b>A keeper that decides which payment streams to throttle when a treasury runs short, under a bounded on-chain mandate.</b></p>

<p align="center">
  <img alt="streams: Superfluid" src="https://img.shields.io/badge/streams-Superfluid-0369a1?style=for-the-badge&labelColor=1f2328">
  <img alt="executes via: KeeperHub" src="https://img.shields.io/badge/executes%20via-KeeperHub-3a4048?style=for-the-badge&labelColor=1f2328">
</p>

<p align="center">
  <a href="#the-agent-holds-a-mandate-not-the-keys">A mandate, not the keys</a> •
  <a href="#it-has-actually-run">It has actually run</a> •
  <a href="#running-it">Running it</a>
</p>

[![ci](https://github.com/Yoh5/runway/actions/workflows/ci.yml/badge.svg)](https://github.com/Yoh5/runway/actions/workflows/ci.yml)

**A keeper that decides who keeps getting paid when a Superfluid treasury runs short — and executes that decision through KeeperHub under a mandate it cannot exceed.**

A treasury pays people with Superfluid streams. Money leaves the account every second, and
Superfluid announces nothing while it drains: no event, no log to index, no threshold
crossing. When the available balance hits zero, anyone may liquidate the sender and take
the locked buffer. Every stream from that treasury collapses in the same block. Payroll
stops for everyone at once, with no warning.

The real problem is not "top up" — often there is nothing to top up with. It is:

> **When there is not enough for everyone, who keeps being paid at the full rate?**

That has a deterministic answer once someone writes the policy down. Getting to it means
reading chain state, ranking recipients, computing rates that fit a budget, and posting N
exact on-chain calls. Runway does the first three. KeeperHub does the fourth.

## The agent holds a mandate, not the keys

Runway never holds the treasury's private key and cannot be given it. It operates through
Superfluid's own access-control list, which the treasury grants in one transaction and
revokes in one transaction:

```
updateFlowOperatorPermissions(token, flowOperator, permissions = 6, flowRateAllowance)
```

Everything the agent may do is in that one call, and it is enforced by the CFA contract,
not by Runway's own code:

| Bound | How it is enforced |
| --- | --- |
| **Update and delete only, never create** (`permissions = 6`, deliberately not `7`) | The CFA reverts a `createFlow` from this operator. The agent can throttle or close a stream; it can never open one to an address of its own choosing. |
| **A total flow-rate allowance** | Set to the sum of the committed rates. The agent can restore what was agreed and cannot exceed it. |
| **One token, one operator address** | The grant names both. It confers nothing on any other token or any other key. |
| **Revocable at any time, without Runway's cooperation** | The treasury calls the same function with `permissions = 0`. |

Inside those bounds the policy narrows things further, in a YAML document the treasury
owns: a tier per recipient (`critical`, `standard`, `discretionary`), a **floor** below
which each stream is never taken, and the runway thresholds that decide when to act. When
the floors together still exceed the budget, Runway does not choose for you — it stops at
the floors and escalates the remainder to a human.

## What one tick does

1. **Read** — balance, deposit, and every stream's live rate off the chain. If any read
   fails, the tick fails; it never decides on partial facts.
2. **Decide** — a pure function of those facts and the policy. `hold`, `reduce` (shed
   discretionary first, then standard, then critical, each stopping at its floor), or
   `restore` once the runway has recovered past a hysteresis band.
3. **Execute** — one `superfluid/update-flow` per adjusted stream through KeeperHub's
   direct-execution API, every parameter literal, each carrying an idempotency key derived
   from the work rather than the attempt.
4. **Verify** — read every adjusted stream back off the chain. A mined receipt proves a
   transaction landed; only a read proves the stream changed rate.
5. **Escalate** — on incomplete reads, a rejected mandate, an unknown write outcome, or a
   budget the floors cannot meet. Silence is never the answer to a case the policy does not
   cover. The escalation is posted to the policy's webhook, retried with a widening delay
   under a hard timeout, and recorded with the delivery outcome either way.

The run is recorded as JSON and rendered to a self-contained HTML report (no scripts, no
remote resources, everything escaped).

## It has actually run

One live demonstration on Ethereum Sepolia, 2026-09-08. The treasury was unwrapped down
until the runway fell from 214 hours to 23, crossing the breach threshold. Runway shed all
three streams to their floors in three transactions:

| Stream | Rate before | Rate after | Transaction |
| --- | --- | --- | --- |
| Discretionary | 57860765330 | 11572153066 | [`0xc58483cd…a0200d5a`](https://sepolia.etherscan.io/tx/0xc58483cd49462cb70e92859ce3518d10d2e6a2a7e39aaddf6f9c04af0a200d5a) |
| Standard | 86791147994 | 21697786998 | [`0x39c9773b…661e9f99`](https://sepolia.etherscan.io/tx/0x39c9773b806775cf2a6597258b10463117eec1a03fcb854817fbe3d4661e9f99) |
| Critical | 144651913324 | 86791147994 | [`0xfe79cb4a…bd99da66`](https://sepolia.etherscan.io/tx/0xfe79cb4a00f8a98030e89e4183d598876f2413934aab495115a056cabd99da66) |

All three landed, all three rates were read back off the chain at their floors, and the
`floors-exceed-budget` escalation was raised for the 79664745201 wei/sec the floors could
not close. Wei per second, so the numbers are exact rather than rounded.

The figures live in **[docs/EVIDENCE.md](docs/EVIDENCE.md)**, and they are not typed by
hand: `pnpm test:evidence` parses every hash, link, block number and rate back out of the
captured run record and fails if the document disagrees. That gate shipped red — the
document carried a sentinel no real value could equal — so no number could be written into
it before a real run produced one.

## Design decisions worth knowing about

- **Reads fail closed.** A partial read raises `ReadIncompleteError` listing every failure.
  A treasury keeper that guesses when the chain is unreachable is worse than one that stops.
- **A floor of zero is a trap, and the policy says so.** A rate-zero stream does not exist
  on Superfluid, so reopening it needs `createFlow` — which this mandate deliberately
  withholds. Any stream that must stay restorable needs a non-zero floor. Runway can never
  reopen what it closed, and the policy comments say that at the exact line where someone
  would otherwise write `"0"`.
- **KeeperHub serves two response contracts, and which one you get is conditional.** The
  original body carries `success: true` with a receipt already re-verified; the newer one
  carries `executionId` and `status: "completed" | "failed" | "unconfirmed"` and no
  `success` field at all. The executor recognises both, records which one answered, and
  treats `unconfirmed` as poll-only rather than as a refusal — a hash on a failing body
  still means a transaction reached the chain. The live run came back on the newer
  contract, so a keeper reading only `success` would have reported three failures on three
  writes that had landed.
- **An absent field is not a `false` and not a zero.** A missing `sponsored` reads as "not
  stated"; missing gas figures read as "not reported", never as "this write cost nothing".
- **No number in the documentation is trusted unless a test reads it off its source.**

## Running it

Requires Node 22+, pnpm 10, an RPC endpoint, a KeeperHub organisation API key with
`mcp:write`, and a treasury that has granted the mandate above.
[docs/SETUP.md](docs/SETUP.md) is the full runbook, including every signature the treasury
must produce and how to verify each one landed.

```bash
pnpm install
cp .env.example .env    # then fill it in; nothing is read from anywhere else

pnpm check-config       # env presence and policy sanity, prints no secret values
pnpm resolve            # resolves token, host and deposit off chain
pnpm verify-rates       # live rate vs committed rate vs floor, per stream
pnpm conformance        # live checks: the API, the mandate, the recorded executions
pnpm verify-record      # re-decide every recorded run from its own facts
pnpm plan-restore       # how much to wrap before a tick would restore, and what it would decide

pnpm tick policies/treasury.sepolia.yaml --dry-run   # decide, execute nothing
pnpm tick policies/treasury.sepolia.yaml             # decide and write
```

`--dry-run` reads the chain and prints the decision it would act on. It posts nothing.

### Reading the chain twice

`SEPOLIA_RPC_URL` accepts several comma-separated endpoints. With one, nothing changes.
With two or more, every read is asked of all of them and the tick proceeds only when they
agree — a failing endpoint is tolerated, a disagreeing one stops the tick with no decision
taken.

Every read in a tick is pinned to one block — the lowest height the endpoints report, the
only block all of them certainly have. Unpinned, the facts smear: a balance from one block
divided by an outflow from another, each read true and the pair not. Pinning is also what
makes agreement meaningful, since two endpoints at different heights would otherwise
disagree about a rate that never changed.

This is not caution for its own sake: one endpoint once answered "not found" for a
transaction the others had. A replica running behind announces itself in no way at all, and
a keeper that believes the first answer it receives can throttle someone's pay on a stale
view of the chain. Two against one is still a disagreement, because replicas lag in groups
and a flow rate is not a vote.

### Checking that it all still holds

A green test suite proves the code agrees with itself. It says nothing about a route that
was renamed last week, a mandate the treasury revoked this morning, or an execution record
that no longer resolves. `pnpm conformance` asks the live deployment and the live chain:

```
PASS  keeperhub-route-exists            route present, anonymous caller refused with http 401
PASS  keeperhub-unknown-action-refused  an unknown action is a 404, so the 401 above is authentication and not a catch-all
PASS  keeperhub-execution-retrievable   3 recorded execution(s) still retrievable, same hashes
PASS  mandate-permissions               permissions 6: update and delete, never create
PASS  mandate-allowance                 allowance 289303826648 wei/sec against 289303826648 committed
PASS  forwarder-deployed                CFAv1Forwarder holds 11346 characters of bytecode
```

Every probe is read-only: the two POSTs carry no credentials and an empty body, so nothing
it does can move a rate or spend gas, and it is safe to run on a schedule. It exits
non-zero when a check fails. `mandate-permissions` fails on a mandate that was *widened*
as loudly as on one that was revoked — a create bit is the one thing this keeper must
never hold.

### Checking the record against itself

A run record says what happened. `pnpm verify-record` says something stronger: that what
happened **follows** from what was seen, by a rule anyone holding the policy file can apply
themselves. It re-runs the decision function over the facts each record carries and
compares the result to the decision that record claims.

```
policy: policies/treasury.sepolia.yaml
digest: sha256:fa0d02fba4c143282b4a7c296c6e949c8b411b662612e690002e3ab05c174229

PASS  2026-09-08T22:39:55.519Z  reduce, 3 adjustment(s), 3 write(s), all mapped
PASS  2026-09-09T00:27:00.475Z  reduce, 0 adjustment(s), 0 write(s), all mapped
```

It also checks the direction an auditor cares about: **every write maps to an adjustment
the decision named**. A transaction with no decision behind it is the one thing a record
must never be able to hide. The converse passes — a decided adjustment that was never
executed means the executor refused, and refusing to write is always safe.

Every run from here on stamps two things it could not otherwise prove: the **digest of the
policy** it decided under, so a policy edited afterwards cannot make an honest record look
wrong or a dishonest one look right, and the **build that decided it** — `RUNWAY_VERSION`
when a deployment sets one, otherwise the commit, marked `-dirty` when the working tree had
uncommitted changes, because that commit is precisely not what ran. Where git cannot answer
the record says `unknown` rather than guessing. The two runs above predate both fields and
carry neither; that is stated rather than filled in.

### The half that has not fired

`restore` is implemented and property-tested, and it has never run on chain. Saying so is
cheaper than implying otherwise, and `pnpm plan-restore` is what turns the run that would
change it into a decision rather than a guess: it reads the live balance and rates, prints
the balance the policy's band actually requires — measured at the committed rates, not at
today's degraded ones — and hands that balance to the real `decide()` so the printed
outcome cannot drift from what a tick would do.

It reads the available balance raw rather than through the chain reader, which clamps a
negative one to zero on purpose. The demo treasury on Sepolia is currently **insolvent**:
it was drained to stage the breach on 8 September, the shed took every stream to its floor,
and nobody refilled it, so the balance has been below zero for days and anyone may
liquidate it. The three rates are still exactly at their floors — that part is unchanged
and still verifiable — but a wrap has to refill the hole before a single wei counts toward
the band, and sizing one against the clamped number would understate it by exactly that
hole.

### Where escalations go

`escalation.webhook` in the policy reads `${ESCALATION_WEBHOOK}` and is resolved from the
environment at load time: an alert endpoint is a bearer token in URL form, so it belongs in
`.env` beside the API keys rather than in a committed file.

Both write paths — `pnpm tick` without `--dry-run`, and the scheduled `POST /tick` — refuse
to start when that variable is unset or points at a placeholder host, before a single chain
read. An agent that can throttle someone's pay must be able to tell a human when it stops.
A dry run escalates to nobody, so it runs with either.

Delivery is at-least-once: retried on a network error, a 429 or a 5xx, never on a 4xx, and
abandoned after the attempt budget rather than holding the tick open. A Discord or Slack URL
receives the body that destination accepts; anything else receives the raw `{kind, detail}`.
An escalation that still could not be delivered is recorded `delivered: false`, printed as a
loud line by the CLI, and shown in the report — the one thing that never happens is a
breach nobody was told about.

### On a schedule

A keeper that only runs when someone types a command is a calculator. `pnpm serve` starts
an HTTP trigger with two routes -- `GET /health` and `POST /tick`, the latter behind a
shared-secret header -- so a KeeperHub scheduled workflow can drive the tick with nobody
at the keyboard: a Schedule trigger, an HTTP Request node, and the keeper does the rest.

It refuses before it acts: an unknown path, an unknown method, a missing or wrong token
and a tick already in flight are each rejected before the runner is reachable, and the
policy comes from the environment rather than from the request, so holding the token does
not let anyone point the keeper at a different treasury. Every response states its outcome
in the body as well as the status code, because KeeperHub's HTTP Request step returns the
parsed body and never looks at the status -- so a failed tick is only visible to the
workflow that triggered it if the failure is written inside the body.

[docs/SCHEDULING.md](docs/SCHEDULING.md) has the setup, the workflow configuration and
what to expect from a hosted instance.

```bash
pnpm test           # 197 tests, including the invariant properties
pnpm test:evidence  # the documentation gate, run separately on purpose
pnpm typecheck && pnpm check
```

The evidence gate is excluded from `pnpm test` deliberately: a red test living inside the
main suite teaches people to ignore red.

CI runs the four checks that need no credentials — types, lint, tests, evidence — plus
`pnpm verify-record`. `pnpm conformance` is deliberately not in CI: it needs an API key and
a live network, and a workflow that needs a secret to pass is a workflow that fails for
everyone who forks the repository. It is meant to run on a schedule, against the real
deployment, by whoever operates the keeper.

## What this is not

- Not a liquidation bot. It acts before liquidation is possible, on the treasury's behalf,
  never against a third party.
- Not a yield product. It moves no funds into or out of any position.
- Not a Superfluid dashboard. It answers one question and executes one class of response.
- Not a replacement for a treasurer. When the policy cannot be satisfied, it escalates
  instead of choosing quietly.

## Layout

`src/policy` is the decision engine and is pure — no I/O, no clock, no network, which is
why the invariants can be property-tested. `src/chain` reads. `src/keeperhub` writes.
`src/runner` sequences a tick and raises escalations. `src/report` renders. `scripts/` holds
the operational tools: configuration checks, stream planning, rate verification, evidence
capture. The design document behind all of it is
[docs/superpowers/specs/2026-09-06-runway-design.md](docs/superpowers/specs/2026-09-06-runway-design.md),
and it is the authority: where the code and the spec disagreed during the build, one of the
two was amended on purpose and the reason recorded.

## How this was built

Spec first, then a task-by-task plan, then test-driven implementation with a review pass
per task and a whole-branch review at the end. The design document, the plan and the
progress ledger are all in the repository, including the rulings where reality contradicted
the plan — a decision engine that returned `hold` on zero outflow and so could never
restore, two fixtures that were arithmetically unsatisfiable, a property test measured at
0.1% assertion reach, and a `main()` at module scope that would have broadcast real
transactions on import.

Development was AI-assisted, with Claude Code. Every on-chain action was decided and signed
by a human: the six setup signatures in [docs/SETUP.md](docs/SETUP.md), the mandate grant,
and the funding. The agent's authority on chain is exactly the `permissions = 6` grant
described at the top of this file and nothing else — which is, in the end, the same claim
this project makes about any keeper.

Two of the bugs fixed here were found by a KeeperHub maintainer reviewing our documentation
of *their* API, not our code: an executor that turned a missing `sponsored` field into a
positive claim that a write was unsponsored, and one that classified `success: false` as a
refusal when it can accompany a transaction that is on chain. Both are in
[docs/EVIDENCE.md](docs/EVIDENCE.md), stated rather than quietly corrected.
