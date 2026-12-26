# pyteomics-blood: a port of the Python library pyteomics in Blood

pyteomics-blood is an independent port of part of the Python library [pyteomics](https://github.com/levitsky/pyteomics) 5.0.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: peptide masses and protein digestion. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`mass.fast_mass` with ion types and charges, and `parser.cleave`, `icleave`, `xcleave` and `num_sites` with all rules of `expasy_rules`

**Limits:** One-letter sequences only. Of your own rules, only simple ones work: one residue with fixed text before and after it. The `psims_rules` names, your own mass tables, modifications, file formats and everything else are missing. The original remembers earlier results of `cleave`, and the port does not. Masses may differ in the last digits (1e-13), because newer Python versions add numbers differently.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pyteomics-blood.git
cd pyteomics-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pyteomics")
```

## Tests

4 tests in Blood, and 1415 cases with the same result as the original. The port refused 6 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Digest 20 new proteins with trypsin | 1.96 | 0.83 | 2.4 times faster |
| Semi-specific digestion of a new protein | 0.154 | 0.0925 | 1.7 times faster |
| Masses of 500 peptides, one call each | 0.742 | 0.999 | 1.3 times slower |
| Digest the same protein again | 0.000512 | 0.0203 | 40 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pyteomics-blood replace the Python library pyteomics?

Only for the part it covers: `mass.fast_mass` with ion types and charges, and `parser.cleave`, `icleave`, `xcleave` and `num_sites` with all rules of `expasy_rules`. One-letter sequences only. Of your own rules, only simple ones work: one residue with fixed text before and after it. The `psims_rules` names, your own mass tables, modifications, file formats and everything else are missing. The original remembers earlier results of `cleave`, and the port does not. Masses may differ in the last digits (1e-13), because newer Python versions add numbers differently. For input it does not cover it stops with an error. You build it yourself, and importing pyteomics still loads the original.

### Is pyteomics-blood faster than pyteomics?

In the main task (Digest 20 new proteins with trypsin) this project measured 1.96 ms for the original and 0.83 ms for the Blood version, which is 2.4 times faster. 2 of the 4 measured tasks were slower.

### Does pyteomics-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
