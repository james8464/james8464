# James Durup

I study AI, data and management (AIDAMS) at ESSEC and CentraleSupélec. At BS-Finance I coordinate four teams building €2,500 model portfolios from shortlists of 8–10 stocks. We compare equal weighting, Markowitz optimisation, Monte Carlo simulation and a rules-based strategy.

I'm available for **paid remote work** in coding, design and project coordination alongside uni. I'm looking for a **data science or financial AI internship in London or Paris** between 14 June and 26 August 2027.

[Email me](mailto:james.durup@essec.edu) · [LinkedIn](https://www.linkedin.com/in/james-alexander-durup-85738831a/) · [Medium](https://medium.com/@james.durup01) · [Original projects](https://github.com/james8464?tab=repositories&type=source)

## Is the figure right?

Try `FY2024 net income = $96,995m` in [**Filing Check**](https://james8464.github.io/filing-check/) with Apple selected. The checker finds the figure on page 29 of the annual report, in the 2023 column.

[Compare Apple and Microsoft](https://james8464.github.io/filing-check/#compare) across 111 combinations of company, year and metric, all drawn from 59 reported figures. [Source and tests](https://github.com/james8464/filing-check)

## Does running the model's calculation help?

I tried this on 1,147 financial questions in [**FinQA Reliability Lab**](https://github.com/james8464/finqa-reliability). Replacing GLM's stated answer with the result of its own calculation fixed 120 answers and introduced 18 errors. For Qwen it fixed five and introduced 63.

[![Change in accuracy in percentage points when running each model's calculation. GLM +8.89, Hy4 −0.87, DeepSeek −0.96, Qwen −5.06.](assets/finqa-results.svg)](https://james8464.github.io/finqa-reliability/)

[Allow a little more rounding](https://james8464.github.io/finqa-reliability/) and GLM's gain falls from 8.89 to 1.83 percentage points. For [82 of the 120 fixes](https://james8464.github.io/finqa-reliability/explore.html), both answers now pass. [One-page research note](https://github.com/james8464/finqa-reliability/blob/main/FinQA-Research-Note.pdf)

## Can Finn count squats with my feet out of shot?

[Play the Finn replay](https://james8464.github.io/finn/), jump to rep four and choose **Feet hidden**. Finn counts all six squats in both simulated clips. It can follow the hips even when it can't see enough to judge depth.

[**Finn**](https://github.com/james8464/finn) counts reps on iPhone and sends cues to Apple Watch. I led product and design in our [team of four](https://github.com/james8464/finn/blob/main/CONTRIBUTORS.md). We came second in a two-day build challenge. [Slides](assets/Finn.pdf)

## Other projects

| Project | Something to try |
| --- | --- |
| [Talos](https://github.com/james8464/Talos) | Compare local and hosted models on Mac. [Score two replies blind](https://github.com/james8464/Talos/raw/refs/heads/main/comparison.html) in the offline worksheet. |
| [Cap](https://github.com/james8464/Cap) | [Try the screenshot question](https://github.com/james8464/Cap#try-a-screenshot-locally) and check a model's answer against the calculator. |
| [Keldin](https://github.com/james8464/Keldin) | Generate a practice paper, [follow a question through marking](https://github.com/james8464/Keldin#follow-a-question-through-marking) and check the print layout. |
| [Memorix](https://github.com/james8464/Memorix) | [Paste four flashcards](https://github.com/james8464/Memorix#pasting-a-list) and spot the missing answer and duplicate. |
| [Pseudocode PrettyPrint](https://github.com/james8464/Pseudocode-PrettyPrint) | Format pseudocode for a report or [trace a loop by hand](https://github.com/james8464/Pseudocode-PrettyPrint#trace-a-loop). |
| [Casio Notes](https://github.com/james8464/notes-addin-casio-fx-cg50) | [Preview a long note](https://james8464.github.io/notes-addin-casio-fx-cg50/prepare/) and search text files on an fx-CG50. |
| [Camera for macOS](https://github.com/james8464/macOS-Camera) | [Pick a few takes](https://github.com/james8464/macOS-Camera#find-a-few-takes) from this session's last 12 captures and reveal them in Finder. |
| [POWERS](https://github.com/james8464/powers-mod) | Try your [first three powers](https://github.com/james8464/powers-mod#first-awakening-and-controls) in a Minecraft mod. |

## Open source

My [ffn patch](https://github.com/pmorissette/ffn/pull/504) was merged. It rescales a price table even if one asset has no data for the whole period. Its column stays empty.

Two finance patches are still open.

- [PyPortfolioOpt #788](https://github.com/PyPortfolio/PyPortfolioOpt/pull/788) rejects invalid prices. In my test a negative quote turned a $10,000 long-only allocation into a short position of 1,000 shares.
- [QuantStats #599](https://github.com/ranaroussi/quantstats/pull/599) handles numeric and duplicate column names in returns calculations.

Other merged fixes cover [streamed token counts](https://github.com/Hoaiduc195/rhinotape/pull/64), [tox.toml](https://github.com/harshith7002/truthlint/pull/11), [Makefiles](https://github.com/harshith7002/truthlint/pull/12) and [image input directories](https://github.com/mertkayacs/xdfdet/pull/7).

I used Codex to help develop and test the financial projects and patches above. The [research repository](https://github.com/james8464/finqa-reliability) describes its role in the study.
