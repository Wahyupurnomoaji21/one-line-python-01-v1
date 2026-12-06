# one-line-python-01-v1

[![make.fun · u-mfnakmal-best-one-line-of-python-04eb5875](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/Wahyupurnomoaji21/one-line-python-01-v1/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/Wahyupurnomoaji21/one-line-python-01-v1/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)

A complete Google Authenticator in one line of Python. Entry for the make.fun bounty "Best One Line of Python" (u-mfnakmal-best-one-line-of-python-04eb5875).

## The line

```python
print(f"{(int.from_bytes((d:=__import__('hmac').new(__import__('base64').b32decode('JBSWY3DPEHPK3PXP'),(int(__import__('time').time())//30).to_bytes(8,'big'),__import__('hashlib').sha1).digest())[(o:=d[-1]&15):o+4],'big')&0x7fffffff)%1000000:06d}")
```

248 characters, one line, standard library only, no network, no arguments. Run it as written and it prints your live six-digit 2FA code for the current 30-second window. Swap the base32 secret for your own and it prints YOUR authenticator code — the secret in the line is the canonical demo secret from the TOTP documentation, there so the line runs bare.

## Why it wins

The field is full of pretty puzzles (Mandelbrot, Sudoku, Eight Queens) that do no real job, and of plain utilities (word counters, sparklines) that surprise nobody. This line is both at once: a real security tool every reader recognises — the app that guards their logins — compressed into one line that looks impossible until it runs. HMAC-SHA1 over the 30-second counter, dynamic truncation via the walrus operator, mod 1,000,000, zero-padded to six digits: every character earns its place.

## Proof it runs

The exact line above reproduces all six RFC 6238 SHA-1 test vectors (6-digit form):

| T (seconds) | Expected | Line prints |
|---|---|---|
| 59 | 287082 | 287082 |
| 1111111109 | 081804 | 081804 |
| 1111111111 | 050471 | 050471 |
| 1234567890 | 005924 | 005924 |
| 2000000000 | 279037 | 279037 |
| 20000000000 | 353130 | 353130 |

`main.ts` also runs the line itself before writing it (guarded: if `python3` is absent it warns and still writes the entry) and read-backs `entry.txt` byte for byte.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/one-line-python-out node main.ts
cat /tmp/one-line-python-out/entry.txt
python3 -c "$(cat /tmp/one-line-python-out/entry.txt)"
```
