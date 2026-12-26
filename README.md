# budoux-blood: a port of the Python library budoux in Blood

budoux-blood is an independent port of part of the Python library [budoux](https://github.com/google/budoux) 0.11.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: line breaks between phrases for Japanese, Chinese and Thai. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/nlp.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Parser` with `parse` and `parse_boundaries`, your own models, and the four parsers for Japanese, simplified and traditional Chinese and Thai with the models of the original

**Limits:** No HTML and no command line. The scores of your own model must be whole numbers. The combining marks are those of Unicode 14, as in Python 3.11. The port looks up each run of characters once and not for each weight, which is a part of its gain.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/budoux-blood.git
cd budoux-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("budoux")
```

## Tests

3 tests in Blood, and 5845 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Split 8 Japanese sentences | 0.382 | 0.0328 | 12 times faster |
| Split 3 Chinese paragraphs | 0.258 | 0.0189 | 14 times faster |
| Split a Japanese text of 1,740 characters | 4.26 | 0.111 | 38 times faster |
| Make a parser from a model | 0.0443 | 0.602 | 14 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can budoux-blood replace the Python library budoux?

Only for the part it covers: `Parser` with `parse` and `parse_boundaries`, your own models, and the four parsers for Japanese, simplified and traditional Chinese and Thai with the models of the original. No HTML and no command line. The scores of your own model must be whole numbers. The combining marks are those of Unicode 14, as in Python 3.11. The port looks up each run of characters once and not for each weight, which is a part of its gain. For input it does not cover it stops with an error. You build it yourself, and importing budoux still loads the original.

### Is budoux-blood faster than budoux?

In the main task (Split 8 Japanese sentences) this project measured 0.382 ms for the original and 0.0328 ms for the Blood version, which is 12 times faster. 1 of the 4 measured tasks was slower.

### Does budoux-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
