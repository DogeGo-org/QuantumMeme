# QuantumMeme

Hide a quantum-safe signature in a meme, put an 80-byte fingerprint on a normal Dogecoin payment, and let the other person check that it was you.

[QuantumMeme](https://github.com/DogeGo-org/QuantumMeme) is one page, [`docs/index.html`](docs/index.html), plus the Dogecoin logo beside it. It runs in the browser. It does not talk to a node, and it does not spend coins.

This follows the spirit of the [post-quantum signature commitment proposal](https://github.com/edtubbs/libdogecoin/blob/0.1.5-dev-pqc-carrier/doc/spec/bip-post-quantum-signature-commitments.mediawiki): the full signature stays off the chain, and the transaction carries only a commitment. The off-chain carrier here is a PNG, because Dogecoin is a meme. The fingerprint is an `OP_RETURN` output that Dogecoin nodes already relay. No soft fork and no hard fork.

## What this does not do

The coins still unlock with the ordinary secp256k1 signature. A quantum-safe fingerprint on a payment does not stop someone who can forge that old signature from spending the coins. Making every node require the quantum signature would be a later consensus change, the proposal’s second step. Today this page only lets you publish the proof.

The page is an unaudited demo. A mainnet key it creates can hold real DOGE. The private key stays in the tab, and the picture refuses to contain it. Closing the tab forgets the key.

## Try it

Open [`docs/index.html`](docs/index.html) in a current browser. The page loads its cryptography from [esm.sh](https://esm.sh) and its fonts from Google, so it needs a network connection the first time.

Or serve the folder yourself:

```bash
python -m http.server
```

Then open `http://127.0.0.1:8000/docs/`.

On GitHub, set Pages to deploy from the `docs` folder on the default branch. The site root is then this page.

The steps stay locked until the one before them is finished:

1. **Much Learn:** why the signature is too big for Dogecoin script, and why only a fingerprint goes on the payment.
2. **Such Meme:** pick a PNG or JPEG. The saved file is always a PNG. A JPEG, a screenshot, or a resize destroys the hidden bits.
3. **Very Key:** a real Dogecoin address. Testnet is the DogeGo reboot, testnet4, and addresses start with `T`. Mainnet addresses start with `D`.
4. **So Proof:** one click makes a fresh ML-DSA-65 key, has the Dogecoin key sign it, signs the picture, and hides the proof in the pixels.
5. **Attach Tx:** download `quantummeme-proof.png` and copy the 80-byte fingerprint onto any payment.
6. **Wow Check:** the other person drops that PNG here. If they also paste the fingerprint from the transaction, the page checks that this address attached this proof to that payment.

## Attach the fingerprint

The `data` field is the 80-byte hex only, not the `6a4c50` script prefix. Keep a change output. Amounts are DOGE. The page prints a ready-to-edit command for both nodes after you make a proof.

| Node | How | Testnet | Mainnet |
| --- | --- | --- | --- |
| [Dogecoin Core](https://github.com/dogecoin/dogecoin) ([downloads](https://github.com/dogecoin/dogecoin/releases)) | `dogecoin-cli` | `-testnet4` | no network flag |
| [DogeGo](https://dogego.org) ([node and wallet](https://github.com/qlpqlp/dogego/releases)) | Dashboard Console at `http://localhost:2013/`, or JSON-RPC | `dogego node -network testnet`, port `44555` | `dogego node -network mainnet`, port `22555` |

`-testnet` is the older Dogecoin chain. DogeGo does not ship a separate `dogego-cli` program. The same methods are `listunspent`, `createrawtransaction`, `signrawtransactionwithwallet`, and `sendrawtransaction`.

## What is inside a proof

The signature is ML-DSA-65 (FIPS 204): a 1952-byte public key and a 3309-byte signature. The ML-DSA context is the ASCII string `QuantumMeme/v2`.

The Dogecoin key is a compressed secp256k1 key, encoded as a normal P2PKH address. It signs SHA-256 of this text, including the trailing newlines:

```text
QuantumMeme/v2
doge-key-endorses-ml-dsa-65
pq-pub-sha256:<64 hex bytes of SHA-256(ML-DSA public key)>
address:<Dogecoin address>
```

That endorsement is what tells the other person this address made the proof.

The picture stores the proof in the least significant bit of each RGB channel. Alpha is unused. A picture that is not square is letterboxed on `#ffe14a` to at least 256 pixels on a side, and the digest commits to that square canvas. The hidden bytes start with the ASCII magic `QMM1`, then a big-endian length, then UTF-8 JSON:

```json
{
  "format": "QuantumMeme/2",
  "manifest": {},
  "publicKey": "<base64 ML-DSA public key>",
  "signature": "<base64 ML-DSA signature>",
  "context": "<base64 QuantumMeme/v2>"
}
```

The manifest is canonical JSON in this key order: `v`, `alg`, `std`, `net`, `addr`, `pkh`, `dogePub`, `dogePubSha256`, `pqPubSha256`, `pqid`, `endorsement`, `img`, `w`, `h`, `pad`, `note`, `txid`, `time`, `canon`. The picture digest is SHA-256 of the RGBA bytes after the RGB least-significant bits are cleared.

## The 80-byte fingerprint

`OP_RETURN` here is `6a4c50` plus these 80 bytes. `createrawtransaction` wants the 80 bytes alone in `"data"`.

| Bytes | Field |
| --- | --- |
| 0–3 | ASCII `QMM1` (`51 4d 4d 31`) |
| 4 | Version `02` |
| 5 | Network tag: `04` testnet4, `03` mainnet |
| 6–25 | Hash160 of the compressed Dogecoin public key |
| 26–45 | `pqid`, RIPEMD160(SHA-256(raw ML-DSA public key)) |
| 46–77 | SHA-256 of the canonical manifest JSON |
| 78–79 | Reserved `00 00` |

Pictures made while this demo was still called QuantumDoge used magic `QDG1` and context `QuantumDoge/v2`. This page still checks those.

## Libraries

All of this stays in the browser tab:

- [`@noble/post-quantum`](https://github.com/paulmillr/noble-post-quantum) for ML-DSA-65
- [`@noble/secp256k1`](https://github.com/paulmillr/noble-secp256k1) for the Dogecoin key and endorsement
- [`@noble/hashes`](https://github.com/paulmillr/noble-hashes) for RIPEMD-160
- [`@scure/base`](https://github.com/paulmillr/scure-base) for Base58Check
- Web Crypto for SHA-256

The Dogecoin logo in `docs/dogecoin-logo.png` is the [Dogecoin Core](https://github.com/dogecoin/dogecoin) pixmap.
