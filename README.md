# Sum up 25 November's world news in one image

[![make.fun](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/alpiw69/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/alpiw69/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125)

Bounty: [make.fun bounty page](https://make.fun/bounty/news-image-20261125)
Reward: $100 USDC, 50 places paid (1st $20, 2nd $12, 3rd $6, 4th-10th $2, 11th-50th $1.20)
Deadline: Fri, Nov 27, 2026, 12:00 AM UTC (07:00 WIB)

## What this is
A newspaper front-page image summarising Wednesday 25 November 2026:
- Ukraine hits Russian ships in two seas: drone strikes on a cargo ship in the Gulf of Finland and a warship off Libya
- COP31 collapses with no deal in Antalya as oil and gas producers block fossil-fuel phaseout language
- First Pakistani in orbit: Muhammad Zeeshan Ali launches aboard China's Shenzhou-24 to Tiangong
- AI stocks tumble a day after the surge: Nasdaq down 1.5 percent, Nvidia down about 6 percent
- Also: Israeli airstrike kills Hamas security chief Naeem Abu Nahel in Gaza; Houthis hit Riyadh's tallest tower, 11 wounded; magnitude 5.6 earthquake in eastern Nepal

## How it works
`main.py` (Python 3.13, no network, deterministic) copies the bundled
`image.png` (1024x1024, under 1 MiB) to `/output/entry.png`.
Run it twice and both runs write identical bytes.

```bash
python3 main.py
```

## Files
- `main.py` - entry program
- `image.png` - the 1024x1024 front-page image
- `LICENSE` - MIT
- `README.md` - this file
