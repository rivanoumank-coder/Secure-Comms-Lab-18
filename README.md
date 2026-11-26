# LFSR Stream Cipher Cracker

A known-plaintext attack that recovers the key of a two-LFSR stream cipher and
decrypts an encrypted PNG image (`flag.enc`). Written for Lab 18 — LFSR Cracking.

## Overview

The challenge file `flag.enc` is a PNG image encrypted by XOR-ing it with a
keystream produced by two linear-feedback shift registers (LFSRs). Everything
about the cipher is public except the registers' starting states (the key).

This implementation recovers that key by exploiting two facts:

- **Known plaintext:** every PNG begins with the same fixed 16-byte header, so
  XOR-ing those bytes against the ciphertext recovers the first 16 keystream
  bytes for free.
- **Divide and conquer:** the small register (12 bits) is brute-forced over all
  4,096 states; for each guess the large register (19 bits) is *derived* rather
  than guessed, because an LFSR's first output bits reveal its own seed. This
  cuts the search from ~2^31 to ~2^12 and runs in under a second.

## Cipher parameters

| Component | Length | Taps | Notes |
|-----------|--------|------|-------|
| Register 1 | 12 bits | 2, 7 | counted from the left, 1-indexed |
| Register 2 | 19 bits | 5, 11 | counted from the left, 1-indexed |
| Combine | — | — | `(byte1 + byte2) mod 255` |
| Byte packing | — | — | LSB-first |
| Encryption | — | — | `keystream XOR image` |

Each register is clocked 8 times to produce one output byte.

## Requirements

- Python 3 (standard library only — no external packages)

## Usage

1. Place `flag.enc` in your `Downloads` folder (or edit the path in the script).
2. Run the stages in order. In a Jupyter notebook, run one cell per stage; from a
   terminal, run the full script:

   ```bash
   python3 crack.py
   ```

3. The recovered image is written to `flag.png` in the same folder.

## How it works (stage by stage)

1. **Read** `flag.enc`.
2. **Recover keystream** — XOR the first 16 bytes with the known PNG header
   (`89 50 4e 47 0d 0a 1a 0a 00 00 00 0d 49 48 44 52`).
3. **Model one LFSR step** — output the rightmost bit, XOR the taps for feedback,
   shift right, insert feedback on the left.
4. **Build the keystream generator** — clock each register 8 times per byte and
   add the two output bytes mod 255.
5. **Attack loop** — for every 12-bit seed: compute register 1's output, subtract
   it from the keystream to expose register 2's output, read register 2's seed
   from its first 3 output bytes, then verify against all 16 known bytes.
6. **Decrypt** — generate a full-length keystream from both recovered seeds and
   XOR it against the whole file to produce `flag.png`.

## A note on conventions

The original diagram leaves three details ambiguous: how taps are counted, how 8
bits pack into a byte (MSB- vs LSB-first), and the modulus (255 vs 256). The
attack was wrapped in a short sweep over these options. An initial attempt packed
the output bits most-significant-first and could not reproduce the keystream; the
sweep then identified **taps from the left (1-indexed), LSB-first, mod 255** as
the only one of the combinations that works. The known-plaintext bytes double as a
correctness check — a wrong convention simply cannot reproduce them — so resolving
this is automatic rather than guesswork.

## Result

Both seeds are recovered and the file decrypts to a valid PNG whose first 16
bytes match the expected header:

- Register 1 seed: `[1, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0]`
- Register 2 seed: `[0, 1, 0, 0, 1, 0, 1, 1, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1]`

## Security takeaway

LFSRs are linear: their output reveals their internal state, and combining two of
them by addition does not hide this, because the sum can be peeled apart one
register at a time. A secret with billions of nominal possibilities collapses to
a few thousand real choices — the same weakness that broke CSS on DVDs.
