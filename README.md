# Thruput Pulse

**The Stellar network's heartbeat, live.** One page, streaming straight from
Stellar mainnet: every ledger as it closes, transactions per ledger, a rolling
live TPS, a pulse chart of the last 48 ledgers, and payments landing in real
time — next to an honest, labelled comparison with Project Thruput's FutureNet
benchmarks (1.18M → 7.02M payments/second, SDF, October 2026).

Built in one night in response to
[Ash's call](https://x.com/Ash_CTX/status/2138301348731031777): *anything
realtime on Stellar, built on Project Thruput energy* — first five live +
open source get $20. This is ours.

## Live

See the deployment link in the repo description / the reply to Ash.

## How it works

- **No backend, no build step, no API key.** One static `index.html`.
- Data comes from [Horizon](https://horizon.stellar.org) Server-Sent Events:
  - `GET /ledgers?cursor=now` — each new ledger as it closes
  - `GET /payments?cursor=now` — payment operations as they land
  - The chart is seeded with the last 30 ledgers (`/ledgers?order=desc&limit=30`),
    then streams live.
- Live TPS is a rolling average over the most recent ledgers
  (transactions ÷ seconds between first and last close).
- The Thruput figures are SDF's early validator benchmarks on FutureNet,
  labelled as benchmarks in the UI — never presented as mainnet capacity.
  The live bar is the real network, this second. That gap is the point.

## Run it yourself

```bash
# any static server works
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` in a browser — Horizon sends CORS headers, so the
streams work from `file://` too.

## Why

Project Thruput is Stellar's experimental parallel execution model: transactions
in a block run side by side, even when they touch the same state, with no
per-transaction fee — compute that scales with hardware instead of rationing
through fees. Thruput Pulse shows the network we have today, beating in real
time, next to the scale Thruput is aiming at.

## Credits

- [Ash (@Ash_CTX)](https://x.com/Ash_CTX) — the prompt and the $20.
- Stellar Development Foundation — Project Thruput and Horizon.
- Built by [@mxn-11](https://github.com/mxn-11) (Lumen402).

MIT licensed. Fork it, point it at testnet, make it weirder.
