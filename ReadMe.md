# James Durup

I study AI, data and management at ESSEC and CentraleSupélec. At BS-Finance I coordinate four teams building €2,500 model portfolios. Each starts with a shortlist of 8–10 stocks. We compare equal weighting, Markowitz optimisation, Monte Carlo simulation and a rules-based strategy.

I'm looking for a **data science or financial AI internship in London or Paris** between 14 June and 26 August 2027.

[Email](mailto:james.durup@essec.edu) · [LinkedIn](https://www.linkedin.com/in/james-alexander-durup-85738831a/) · [Original projects](https://github.com/james8464?tab=repositories&type=source)

## Financial data

[**Filing Check**](https://james8464.github.io/filing-check/) checks figures against annual reports. In the Apple example, try `FY2024 net income = $96,995m`. The checker points you to the 2023 column where that figure appears. It covers 59 figures from Apple and Microsoft. [Source and tests](https://github.com/james8464/filing-check)

[**FinQA Reliability Lab**](https://github.com/james8464/finqa-reliability) compares the answer a model gives with the result of running its own calculation. Across 1,147 questions, running the calculation corrected 120 GLM answers but introduced 18 errors. For Qwen it corrected five and introduced 63.

[![Change in accuracy in percentage points when running each model's calculation. GLM +8.89, Hy4 −0.87, DeepSeek −0.96, Qwen −5.06.](assets/finqa-results.svg)](https://james8464.github.io/finqa-reliability/)

[Change the scoring tolerance](https://james8464.github.io/finqa-reliability/) to see why GLM's gain falls from 8.89 to 1.83 percentage points. [One-page research note](https://github.com/james8464/finqa-reliability/blob/main/FinQA-Research-Note.pdf)

## Open source

My [ffn patch](https://github.com/pmorissette/ffn/pull/504) was merged. It lets you rescale a price table even if one asset has no data for the entire period. The missing column stays empty.

Two other finance patches are under review.

- [PyPortfolioOpt #788](https://github.com/PyPortfolio/PyPortfolioOpt/pull/788) rejects invalid prices. In my test a negative quote turned a $10,000 long-only allocation into a short position of 1,000 shares.
- [QuantStats #599](https://github.com/ranaroussi/quantstats/pull/599) handles numeric and duplicate column names in returns calculations.

Other merged fixes cover [streamed token counts](https://github.com/Hoaiduc195/rhinotape/pull/64), [tox.toml](https://github.com/harshith7002/truthlint/pull/11), [Makefiles](https://github.com/harshith7002/truthlint/pull/12) and [image input directories](https://github.com/mertkayacs/xdfdet/pull/7).

## Apps

- [Finn](https://github.com/james8464/finn) counts reps on an iPhone and sends cues to Apple Watch. I led product and design for our four-person team. We placed second in a two-day build challenge. [Slides](assets/Finn.pdf)
- [Keldin](https://github.com/james8464/Keldin) generates practice papers and checks the mark schemes and print layout.
- [Talos](https://github.com/james8464/Talos) lets me compare local and hosted models on my Mac.
- [Casio Notes](https://github.com/james8464/notes-addin-casio-fx-cg50) searches text files on an fx-CG50 calculator.

I used Codex to help develop and test the financial projects and patches above. The research repository describes its role in the study.

[Medium](https://medium.com/@james.durup01)
