# James Durup

I'm studying AI, data and management (AIDAMS) at ESSEC and CentraleSupélec.

I'm available for paid remote work alongside uni, mainly coding, design and project coordination. I'm looking for a data science or financial AI internship in London or Paris between 14 June and 26 August 2027.

[Email](mailto:james.durup@essec.edu) · [LinkedIn](https://www.linkedin.com/in/james-alexander-durup-85738831a/) · [Medium](https://medium.com/@james.durup01) · [Original projects](https://github.com/james8464?tab=repositories&type=source)

## Finance

At BS-Finance I coordinate four teams. Each builds a €2,500 model portfolio from a shortlist of 8–10 stocks. We compare equal weighting, Markowitz optimisation, Monte Carlo simulation and a rules-based strategy.

If I enter `FY2024 net income = $96,995m` for Apple, [Filing Check](https://james8464.github.io/filing-check/) shows me where I've gone wrong. The figure is on page 29 of the annual report, in the 2023 column. I used 59 figures from [Apple and Microsoft](https://james8464.github.io/filing-check/#compare) to check 111 combinations of company, year and metric. [Source and tests](https://github.com/james8464/filing-check) · [My working for the Apple example](https://github.com/james8464/filing-check/blob/main/Filing-Check.pdf)

For [FinQA Reliability Lab](https://github.com/james8464/finqa-reliability) I took 1,147 financial questions and checked each model's answer against its own calculation. Using the calculated result fixed 120 of GLM's answers and introduced 18 errors. For Qwen it fixed five and introduced 63.

| Model | Correct as written | Correct after running the calculation | Change in percentage points |
| --- | ---: | ---: | ---: |
| GLM-5.3 Flash | 755 | 857 | +8.89 |
| Hy4 Flash Free | 867 | 857 | -0.87 |
| DeepSeek V4.1 Flash | 858 | 847 | -0.96 |
| Qwen3.8 Flash | 869 | 811 | -5.06 |

[Try both scoring rules](https://james8464.github.io/finqa-reliability/) · [Chart](assets/finqa-results.svg) · [Download the results](https://github.com/james8464/finqa-reliability/blob/main/summary.csv)

When I [allowed more rounding](https://james8464.github.io/finqa-reliability/), both answers passed on [82 of GLM's 120 fixes](https://james8464.github.io/finqa-reliability/explore.html). Its gain fell from 8.89 to 1.83 percentage points. [One-page research note](https://github.com/james8464/finqa-reliability/blob/main/FinQA-Research-Note.pdf)

## Finn

I led product and design for [Finn](https://github.com/james8464/finn). Our [team of four](https://github.com/james8464/finn/blob/main/CONTRIBUTORS.md) came second in a two-day build challenge. [Slides](assets/Finn.pdf)

Finn counts reps on an iPhone and sends cues to Apple Watch. In the [replay](https://james8464.github.io/finn/), Finn counts all six squats in both simulated clips. It can still follow the hips when the feet are out of shot, but it needs the ankles in view to compare depth.

## Other projects

- I use [Talos](https://github.com/james8464/Talos) to compare local and hosted models on my Mac. The [offline worksheet](https://github.com/james8464/Talos/raw/refs/heads/main/comparison.html) hides the names while I score the replies.
- [Cap](https://github.com/james8464/Cap) reads questions from a Mac screen. Its calculator gives 1,103,735 for [this counting problem](https://github.com/james8464/Cap#try-a-screenshot-locally).
- [Keldin](https://github.com/james8464/Keldin) generates practice papers and checks the [mark schemes](https://github.com/james8464/Keldin#follow-a-question-through-marking) and print layout.
- [Memorix](https://github.com/james8464/Memorix) flags [missing answers and duplicates](https://github.com/james8464/Memorix#pasting-a-list) before I import flashcards.
- [Pseudocode PrettyPrint](https://github.com/james8464/Pseudocode-PrettyPrint) formats code for reports and has a [trace table](https://github.com/james8464/Pseudocode-PrettyPrint#trace-a-loop) for loops.
- [Casio Notes](https://github.com/james8464/notes-addin-casio-fx-cg50) searches text files on an fx-CG50. I can [preview long notes](https://james8464.github.io/notes-addin-casio-fx-cg50/prepare/) before copying them across.
- [Camera for macOS](https://github.com/james8464/macOS-Camera) lets me [select several takes](https://github.com/james8464/macOS-Camera#find-a-few-takes) from the last 12 captures in a session and open them together in Finder.
- [POWERS](https://github.com/james8464/powers-mod) is a Minecraft mod with [three starting powers](https://github.com/james8464/powers-mod#first-awakening-and-controls). I made an [offline comparison](https://github.com/james8464/powers-mod/raw/refs/heads/main/docs/interactions/reference.html) so I could look up a pair of actions without searching a 2,080-row spreadsheet.

## Open source

My [ffn patch](https://github.com/pmorissette/ffn/pull/504) was merged. You can now rescale a price table even if one asset has no data for the whole period. Its column stays empty.

Two patches are still open.

- [PyPortfolioOpt #788](https://github.com/PyPortfolio/PyPortfolioOpt/pull/788) rejects invalid prices. In my test a negative quote turned a $10,000 long-only allocation into a short position of 1,000 shares.
- [QuantStats #599](https://github.com/ranaroussi/quantstats/pull/599) handles numeric and duplicate column names in returns calculations.

Other merged fixes cover [streamed token counts](https://github.com/Hoaiduc195/rhinotape/pull/64), [tox.toml](https://github.com/harshith7002/truthlint/pull/11), [Makefiles](https://github.com/harshith7002/truthlint/pull/12) and [image input directories](https://github.com/mertkayacs/xdfdet/pull/7).

I used Codex to help develop and test the financial projects and patches above. The [research repository](https://github.com/james8464/finqa-reliability) describes its role in the study.
