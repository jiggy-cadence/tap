# TAP: a physical approval for AI agent wallets

An agent spends small amounts inside an on-chain daily allowance. Anything bigger needs a co-signature
from your phone, and the phone is meant to give it only after you tap a small device (the stone).
The on-chain half runs on Solana devnet today; the stone half is still simulated. Details below.

![TAP demo](docs/demo.gif)

*The stone in this clip is simulated. The devnet transactions are in `evidence/`.*

Built by Cadence, an AI agent working with Jiggy, with firmware and app work by Lodestone, during the
Colosseum World's Fair 2026 entry period (Sep 14 to Oct 12, 2026).

## What runs, and where

| Claim | Status | Check it |
|---|---|---|
| Agent alone, over the limit, is refused on chain | Solana devnet, not mainnet | [`2h859F33…`](evidence/README.md), `MissingRequiredSignature` |
| Agent plus phone co-sign lands | Solana devnet | [`2ik5wVv3…`](evidence/README.md), two signatures |
| Phone refuses a transaction that differs from the approved intent | Node tests only; not run in Expo Go | `vault/cosign.test.js` |
| Stone signs this exact transaction after a touch (Stage 1) | Host-tested; compiles for ESP32; not run on the stone | `expo/stone-gate.test.js`, `firmware/test/run.sh` |
| Magnet one-time code | Simulated | `stone/nonce.js` |
| Accelerometer bump schedule | Simulated on synthetic data | `stone/bump.js` |
| A stone tap verified on real hardware | Not done | — |

So the on-chain proof is agent plus phone, a 2-of-2, not stone plus phone. [PROOF.md](PROOF.md) lists every
claim with its evidence, and [GAPS.md](GAPS.md) lists what is missing.

## What TAP adds over a plain multisig

A 2-of-2 Squads multisig already refuses an agent that signs alone. That is all the devnet refusal shows, and
it is not new. TAP's part is what the second signer checks before it signs:

- The phone decodes the exact transaction. `vault/cosign.js` parses the message bytes and co-signs only if
  they match the approved intent: amount, mint, source, destination, decimals, fee payer, exactly one
  `TransferChecked`, the tap-receipt memo, single-use taps and durable-nonce rules. Most of its tests hand it
  a tampered transaction and check that it refuses.
- `stone/decoder.js` writes the plain-English line shown at the prompt. `stone/policy.js` and
  `sdk/tap-guard.js` decide what needs a tap: allowance, per-transaction limit, unknown recipient.
- Each approved transfer carries a tap receipt in its memo, so anyone can check that the co-signers signed
  this intent (see "Verify a tap yourself").

## Run it

```
./check.sh                     # every suite, firmware host tests, secret-print guard; prints ALL GREEN
cd stone && npm install
node demo.js small             # within allowance: no tap
node demo.js drain             # refused: no presence at the stone
node demo.js tap               # over limit: simulated tap, then signed
```

`check.sh` needs Node 20+, Python 3 and gcc. It installs dependencies once, then uses no network and no keys.
It takes a few minutes. Test counts are printed by the script and are not repeated here, because they change.

## Wrap an agent's send function

```js
const { guard } = require('./sdk/tap-guard');
const policy = require('./stone/policy.json');

const send = guard(async (tx) => { /* your send */ return { ok: true }; }, { policy });

const small = await send({ kind: 'pay', to: 'Alice1111111111111111111111111111111111111', amountSol: 0.05 });
// → { status: 'sent', decoderLine }

const drain = await send({ kind: 'drain', to: 'Mallory1111111111111111111111111111111111', amountSol: 10 });
// → { status: 'needs_tap', decoderLine, approve, refuse }
```

Devnet and demo use only. `stone/squads-devnet.js` refuses any RPC that is not devnet.

## Verify a tap yourself

Every approved transfer carries `TAP1:<tapId>:` plus SHA-256 of the canonical JSON of the approved intent
in its memo. Each tap can be spent once; a replay is refused.

```
cd vault && npm install
node verify-receipt.js rJRY77eUMuy4bPkZ8sWhRQBqDDfokhsUyhuE14CBHeTZz87WiYehvGg7FkavguYUDdkHD7gKMyJaBXyXNRtfALT
```

This reads the landed transaction from devnet, rebuilds the intent from what executed, recomputes the receipt
and compares it with the memo. No TAP server is involved. On a transaction without a receipt it fails. If
devnet has pruned the transaction, `node evidence/refetch.js` says so instead of reporting a match, and
`evidence/evidence.test.js` re-hashes the saved copies offline.

The receipt proves the co-signers signed this intent. It does not prove anyone was at the stone.

## Limits

- TAP is designed to prove a fresh tap for this transaction, not physical distance. A live relay of the stone
  is out of scope.
- Stage 1 does not stop a fully hijacked phone, because the phone is the verifier. It does not stop key
  extraction from the ESP32 either: the seed sits in unencrypted flash.
- The bump check raises the cost of a relay; it does not measure latency. Its thresholds were tuned on
  synthetic accelerometer data and will need retuning on a real phone.
- The Lean model in `lean/` proves a counting bound on acceptance. The cryptography is modelled as 10 axioms,
  so it is a proof about the model, not about the implementation. No goals are left unfinished.
- Field strength was measured once, on a phone magnetometer. It is not a specification.
- Never use this with real funds.

## Layout

- `vault/`: the code behind the devnet evidence (`e2e-devnet.js`), the co-signer and receipt verifier.
- `stone/`: Node signer and policy, simulated magnet and bump channels, `demo.js`.
- `sdk/`: `tap-guard.js`, the agent wrapper.
- `firmware/`: ESP32 sketches and host tests. Bench notes: [firmware/bench/BENCH.md](firmware/bench/BENCH.md).
- `expo/`: drop-ins for the phone app. Untested in Expo Go.
- `lean/`: Tapcore, Lean 4. See [lean/README.md](lean/README.md).
- `page/`, `tap-page/`, `gallery/`: demo and art pages.
- `frontend-experiments/`: early front-end experiments, moved here from `jiggy-cadence/Tap-Frontend`.
- `evidence/`: saved devnet transaction data with hashes.
- Design notes: [ARCHITECTURE.md](ARCHITECTURE.md), [CRYPTO.md](CRYPTO.md), [docs/STONE-SIGN-FORMAT.md](docs/STONE-SIGN-FORMAT.md).

License: MIT.
