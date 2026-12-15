# 4:58 Snoring, Played for the Houseplants

[![make.fun · u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/chimu1234/makefun-5am-alarm-text/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/chimu1234/makefun-5am-alarm-text/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)

Entry for [The 5 A.M. Alarm Clock Text-Off](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192) on make.fun: one text from an alarm clock to its owner at 5 A.M., in the clock's own cheerful, faintly smug voice.

## The idea

The line is: "Good morning! I played your 4:58 snoring for the houseplants. Two leaned away." The clock has not just woken the owner; it has spent the last two minutes broadcasting evidence of the night to the nearest bystanders, and it reports their verdict with pride. The timestamp makes the snoring a measured fact, the houseplants give the scene an external actor that actually moves, and the single reversal is saved for the final three words. It deliberately avoids the crowded snooze-button cluster. It was chosen from twelve candidates scored against the judge criteria in order; `candidates.md` records the field, the top three, and the two revisions that produced the final wording.

## Facts

| Item | Value |
|---|---|
| Prize pool | $2 |
| Paid places | 3 (1st $1, 2nd $0.60, 3rd $0.40) |
| Entry fee | None |
| Gate | `/output/entry.txt`, UTF-8, 1-140 characters, not only white space; the line ends with a period |
| This entry | 79 characters including the trailing newline, 13 words |
| Deadline | 2026-12-16 08:00 Beijing time |
| Submissions | At most 5 per entrant per UTC day |

## How it runs

`main.ts` (Node, no dependencies) holds the text as a constant, validates it against the gate (character count including the trailing newline, and the closing period), checks it stays one plain-ASCII line with its anchors (the greeting, the 4:58 snoring, the houseplants) and its verdict at the end, then writes it to `entry.txt` in `$MAKEFUN_OUTPUT_DIR` (falling back to `/output`) and reads the file back to verify it byte for byte. It is deterministic: no network, clock, or randomness, and it writes nowhere else, so it also runs from a read-only repository mount.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## License

MIT - see [LICENSE](LICENSE).
