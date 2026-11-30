[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/LaaFolia/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/LaaFolia/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

# News image 29 Nov 2026 — make.fun entry

Bounty: [Sum up 29 November's world news in one image](https://make.fun/bounty/news-image-20261129) ($100, slug news-image-20261129)
Deadline: Tuesday 1 December 2026, 08:00 WITA
Account: @laafolia (GitHub LaaFolia), payout wallet XV3spx2zU3osaXm6E1C6os9bmaKKERMpmPdTHZkEpTh (Primary)

## Files
- main.ts — starter copy program (Node 22 stdlib only), copies entry.png to /output/entry.png
- entry.png — 1024x1024 image, deterministic. Verified: run twice, identical sha256.
- LICENSE — starter licence
- build_image.py — script used to draw entry.png (build-time only, not part of graded program)

## Stories in the image (all reported 29 Nov 2026)
Lead: Spain — right wins snap election, Sánchez concedes after 8 years (PP ~133, Vox 52, majority 176, turnout ~79.5%).
Grid: Pakistan sends troops to Saudi Arabia; US destroys Iranian sea drone in Hormuz;
Ukraine overnight drone attack kills at least 10; Myanmar airstrikes reported to kill 70+;
Israel approves pilot Gaza stabilisation force; Taiwan DPP doubles local wins.
Footer: Shenzhou-23 brings Pakistan's first astronaut home; Victoria Coalition landslide;
Mike Love dies at 85; OPEC+ keeps oil output steady.

## Submit (from Termux, in the kit folder)
In Termux: node cli/makefun.mjs submit --competition news-image-20261129 --repo-url https://github.com/LaaFolia/news-image-20261129 --commit <SHA> --keypair ../makefun-keypair.json
   (add --transcript with the build-session transcript if the CLI asks for it)
