# The Funniest One-Line Excuse for Forgetting a Birthday

[![make.fun bounty](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/kongkong070/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/kongkong070/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)

A tiny Python program that writes one line — a funny, human excuse for
forgetting a birthday — to `/output/entry.txt`.

The excuse blames a badly labelled phone reminder: past-me wrote
"buy batteries" instead of the birthday, so present-me obeyed the
label, bought 48 AA batteries, and now has to apologise holding the
evidence.

## Run

```sh
python3 -P -s main.py
```

This writes the single line (148 characters, within the 200-character
gate) to `/output/entry.txt`. Set `OUTPUT_DIR` to write elsewhere for
local testing. The output is deterministic: every run produces exactly
the same bytes.

## License

MIT — see [LICENSE](LICENSE).
