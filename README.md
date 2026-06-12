# tjverify

Independent, offline verifier for [trackjet.world](https://trackjet.world)
verifiable timelines (`tjvt1`) and the Merkle transparency log (`tjmt1`).

Single-file PHP (>= 8.0), **zero dependencies, zero network** — you feed it
the proof JSON, it does the math on your machine.

## Why

TrackJet seals every tracked shipment's event history into a SHA-256
hash chain at ingest time (`tjvt1`), and periodically publishes the
Merkle root of **all** sealed timeline heads as an append-only public
log (`tjmt1`, RFC-6962-style). That makes two strong claims checkable
by anyone — without trusting TrackJet's word:

1. **Chain structure** — the seal list for your shipment is an unbroken
   hash chain anchored in a genesis derived from your own tracking
   number.
2. **Public inclusion** — your timeline's head is included in a
   published, append-only root. If TrackJet (or anyone) silently
   rewrote a past timeline, its head would change, its old inclusion
   proof would stop folding to the published root, and any holder of
   that old proof could prove the rewrite.

## Install

```sh
curl -O https://raw.githubusercontent.com/snowtime01/tjverify/main/tjverify
chmod +x tjverify
```

## Use

```sh
# 1. fetch your proofs (public endpoints, no API key)
curl -s https://trackjet.world/api/v1/shipments/<uuid>/proof      > proof.json
curl -s https://trackjet.world/api/v1/shipments/<uuid>/inclusion  > inclusion.json

# 2. verify the chain structure (genesis needs YOUR tracking number)
./tjverify chain proof.json --tracking 00340434xxxxxxxxxxx

# 3. verify public inclusion — pin a root you fetched earlier for an
#    independent check (otherwise the root embedded in the proof is used)
./tjverify inclusion inclusion.json --root <hex64-from-/api/v1/transparency/roots>
```

Exit codes: `0` valid · `1` invalid · `2` usage error.

## What it does NOT check

The canonical event bytes never leave TrackJet's servers (privacy by
design), so `tjverify chain` validates the chain *structure* (genesis,
link continuity, head) — the byte-level event comparison runs
server-side and its verdict is included in the proof. The inclusion
proof is what makes the whole story independently auditable: the head
is anchored in a public, append-only log.

## Spec

- `tjvt1`: `h(0) = SHA256("tjvt1:" + uuid + ":" + tracking)`,
  `h(n) = SHA256(h(n-1) + canonical(event_n))`.
- `tjmt1`: `leaf = SHA256(0x00 + uuid + ":" + head)`,
  `node = SHA256(0x01 + left + right)`, odd nodes promoted unhashed
  (Certificate-Transparency style). Hex digests throughout.

## License

MIT

## Try it now

The repo ships a real proof you can verify immediately:

```sh
./tjverify inclusion examples/inclusion-example.json
# RESULT: VALID — this timeline head is included in the published tree.
```
