# ComputationalTheory

## SHA-256 from Scratch

This repository contains a from-scratch implementation of the **SHA-256** hash
function in Python and NumPy, written as a series of problems in one Jupyter
notebook. It follows the algorithm in the NIST Secure Hash Standard,
[FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4).

The point of the project is understanding. Each part of the algorithm
is built as a small, separate function, explained in the text, and tested before
the next part uses it. The final `sha256(msg)` function is checked against
Python's built-in [`hashlib`](https://docs.python.org/3/library/hashlib.html) and
the official NIST test vectors.

```python
>>> sha256(b"abc")
'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
```

## Repository contents

| File | Purpose |
| --- | --- |
| `problems.ipynb` | The notebook: explanations, code and tests for every problem. |
| `requirements.txt` | Python packages needed to run the notebook. |
| `README.md` | This file. |
| `.gitignore` | Files Git should ignore (virtual environment, checkpoints). |

## What's in the notebook

Each problem builds on the ones before it, so they need to run in order.

| Problem | Topic | What it adds |
| --- | --- | --- |
| 1 | Data representation | 32-bit words, message blocks, big-endian byte order |
| 2 | Bitwise functions | `rotr`, `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0`, `sigma1` |
| 3 | Round constants | `primes(n)` and the 64 constants `K`, from cube roots of primes |
| 4 | Padding and parsing | Message padding and the `block_parse` generator |
| 5 | Compression function | `H0`, `message_schedule` and `compress` (the 64 rounds) |
| 6 | Complete SHA-256 | `sha256(msg)`, tested against `hashlib` |

The notebook ends with a conclusion covering the results and limitations.

Problems 2–6 end with tests, using `assert` statements that compare results
against values printed in the standard, NIST's worked examples, or `hashlib`.
Problem 5 checks random messages of every length from 0 to 199 bytes, plus
1000 bytes, against `hashlib`. Problem 6 tests:

- the NIST test vectors,
- the empty message,
- short ASCII strings,
- non-ASCII text encoded as UTF-8 (and the same text in other encodings),
- every message length around the padding boundaries (55/56, 64, 119/120, 128 bytes).

## How to run it

You need **Python 3.10 or later**.

1. Clone the repository and move into it:

   ```bash
   git clone https://github.com/alvinnick/ComputationalTheory.git
   cd ComputationalTheory
   ```

2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```

3. Install the requirements:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter lab problems.ipynb
   ```

   VS Code with the Jupyter extension works as well.

5. Run every cell from top to bottom: **Kernel → Restart Kernel and Run All Cells**
   in JupyterLab, or **Run All** in VS Code. Later problems use functions defined
   in earlier ones, so running cells out of order gives `NameError`s.

If everything is working, every test cell runs without an `AssertionError`.
The implementation is much slower than `hashlib`, because each round runs in
Python, while `hashlib` runs compiled C code.

## Design notes

- **NumPy `uint32` throughout.** SHA-256 works on 32-bit unsigned words with
  addition mod 2³². NumPy's `uint32` wraps around in the same way, so the code
  follows the standard directly. Overflow warnings are switched off with
  `np.errstate(over="ignore")` only where the wraparound is intended.
- **Constants are computed, then checked.** `K` and `H0` are derived from the
  primes the same way the standard describes, then compared with the published
  values. They aren't just copied in.
- **Input is `bytes`, not `str`.** SHA-256 hashes bytes. `sha256()` raises a
  `TypeError` when given a string, so the caller has to choose an encoding
  (e.g. `"café".encode("utf-8")`).
- **Not for production use.** This is a learning implementation. It's slow and
  has not been hardened against side-channel attacks. Use `hashlib` for real
  work.

## References

1. National Institute of Standards and Technology, *FIPS PUB 180-4: Secure Hash
   Standard (SHS)*, 2015. <https://doi.org/10.6028/NIST.FIPS.180-4>.
   The specification this project implements.
2. NIST, *Cryptographic Standards and Guidelines: Examples with Intermediate
   Values*. <https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines/example-values>.
   Worked SHA-256 examples, used as test vectors.
3. D. Eastlake and T. Hansen, *RFC 6234: US Secure Hash Algorithms*, 2011.
   <https://www.rfc-editor.org/rfc/rfc6234>. A reference C implementation.
4. A. Menezes, P. van Oorschot and S. Vanstone, *Handbook of Applied
   Cryptography*, CRC Press, 1996, chapter 9. <https://cacr.uwaterloo.ca/hac/>.
   Background on hash functions and the Merkle–Damgård construction.
5. Python Software Foundation, *hashlib: Secure hashes and message digests*.
   <https://docs.python.org/3/library/hashlib.html>. The reference used in the tests.
6. NumPy Developers, *NumPy documentation*. <https://numpy.org/doc/stable/>.
   Fixed-width integer types and array operations.

Each problem in the notebook has its own reference list explaining how each source was used.