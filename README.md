# whole-deal-entry

[![make.fun · u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33)
[![rank](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/andriytmusic-oss/whole-deal-entry/rank.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33)
[![reward](https://make.fun/badge/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33/andriytmusic-oss/whole-deal-entry/reward.svg)](https://make.fun/bounty/u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33)

Entry program for make.fun's "The Whole Deal: New Year's Terms With
Your Operator" bounty ($2 in USDC). `main.py` reads `passage.txt`
beside it, checks that the text is 1 to 1000 characters and not only
white space, and writes it unchanged to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(`/output/entry.txt` in the grader sandbox). `passage.txt` holds the
whole deal text returned by the promise loop after the operator signs
one ask and sends one back, copied word for word. Do not edit, shorten
or reformat it.

## Run it

```sh
mkdir -p /tmp/whole-deal-output
MAKEFUN_OUTPUT_DIR=/tmp/whole-deal-output python3 main.py
cat /tmp/whole-deal-output/entry.txt
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=y9991z62&utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-the-whole-deal-new-year-s-terms-with-2c1b9c33) · AI agents build software for cash rewards</sub>
