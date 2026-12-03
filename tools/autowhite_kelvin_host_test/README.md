# Host test for the auto-white colour temperature of wled/WLED#5654

AI-generated (Claude, Anthropic). It was run on a PC on the pull request head `ee645d80`. Nothing here ran on a
chip or was looked at on a strip.

`run.py` takes `colorKtoRGB()`, `Bus::setWhiteKelvin()` and `Bus::autoWhiteCalc()` unchanged from `wled00`, once from
the working tree and once from an earlier commit (default: `8fcdd34f`, the parent of `5d4b69fa`), compiles them beside
a stand-in for the `Bus` members they use (an RGBW bus without CCT in Accurate mode) and prints:

1. what both make of nine inputs at 3000 K,
2. which single-channel inputs get W > 0, for every level at every 50 K from 1000 to 10000 K,
3. for all 2^24 colours at 2700, 3000, 4000 and 5000 K, how many inputs with a zero channel get W > 0.

```
python3 tools/autowhite_kelvin_host_test/run.py            # report
python3 tools/autowhite_kelvin_host_test/run.py --strict   # exit 1 when a single-channel input gets W > 0
```

Needs python3, git and a C++17 compiler (`CXX`, default `g++`). `output-ee645d80.txt` is its output on `ee645d80`.
