# James Durup

I study AI, data and management at **ESSEC Business School and CentraleSupélec**. I build tools to help investment analysts check AI-generated financial claims against company filings.

**Summer 2027** · Seeking a financial AI or data science internship in Paris or London · [LinkedIn](https://www.linkedin.com/in/james-alexander-durup-85738831a/) · [Email](mailto:james.durup@essec.edu)

## When an AI gives you a formula and a different answer, which do you trust?

[FinQA Reliability Lab](https://github.com/james8464/finqa-reliability) compares four models on the same 1,147 financial questions. Running the formula fixed 120 answers for GLM and broke 18. For Qwen, it fixed just five and broke 63.

[![Change in accuracy in percentage points when running each model's calculation. GLM +8.89, Hy4 −0.87, DeepSeek −0.96, Qwen −5.06.](assets/finqa-results.svg)](https://james8464.github.io/finqa-reliability/)

The scoring rule matters. Allow ten times as much numerical error and GLM’s gain falls from **8.89 to 1.83 percentage points**.

[Change the tolerance](https://james8464.github.io/finqa-reliability/) · [Read the one-page note](https://github.com/james8464/finqa-reliability/blob/main/FinQA-Research-Note.pdf) · [Reproduce the results in Python](https://github.com/james8464/finqa-reliability#reproduce-the-results)

## Can you spot the wrong year?

[**Try Filing Check**](https://james8464.github.io/filing-check/) · [Source and 24 tests](https://github.com/james8464/filing-check)

The example puts $96,995 million of Apple net income in FY2024. The number is real, but it belongs to FY2023. Open the flagged result to see the correct year, the filing page and the size of the discrepancy.

I built this browser prototype with Codex assistance to test the lesson from FinQA. Switch from rounded to exact comparisons and watch what happens to the revenue claim. Try `FY2024 revenue = $391.035m` to see a million-versus-billion mix-up. An import script checks SEC data for Apple and Microsoft and publishes 59 figures. The comparison runs locally in the browser.

## Open-source contributions

### Quantitative finance · submitted for review

In [PyPortfolioOpt #788](https://github.com/PyPortfolio/PyPortfolioOpt/pull/788), I reproduced a case where a bad quote flipped the direction of a proposed trade. With a budget of USD 10,000 and a price of −10 USD, the allocator returned a **short position of 1,000 shares** for a long-only portfolio. My patch rejects invalid prices before allocating shares. All five new tests failed before the fix, and all 22 allocation tests passed afterwards.

- [QuantStats #599](https://github.com/ranaroussi/quantstats/pull/599) · Keep monthly returns and distribution calculations working when price columns have numeric or duplicate names.
- [ffn #504](https://github.com/pmorissette/ffn/pull/504) · When one asset has no prices for the period, leave its values missing and rescale the other assets as usual.

I developed and tested these three patches with Codex assistance.

### Merged fixes

| Project | What I fixed |
| --- | --- |
| [Rhinotape #64](https://github.com/Hoaiduc195/rhinotape/pull/64) | Preserved token usage when a streamed AI response fails or ends early. |
| [Truthlint #11](https://github.com/harshith7002/truthlint/pull/11) and [#12](https://github.com/harshith7002/truthlint/pull/12) | Added support for tox.toml and stopped Makefile definitions being mistaken for build targets. |
| [xdfdet #7](https://github.com/mertkayacs/xdfdet/pull/7) | Added checks for missing or invalid input directories before processing images. |

## Other things I build

- [Keldin](https://github.com/james8464/Keldin) · A macOS app and Python backend that generate A-level practice papers and check their answer keys and print layouts.
- [Finn](https://github.com/james8464/finn) · On-device workout feedback for iPhone and Apple Watch. Our team placed second in a two-day build challenge. [See the synthetic replay results](assets/Finn.pdf).
- [Notes for Casio fx-CG50](https://james8464.github.io/notes-addin-casio-fx-cg50/) · A searchable text reader for a graphing calculator.
- [macOS Camera](https://github.com/james8464/macOS-Camera) · A camera app that brings an iPhone-style viewfinder to the Mac.

[Medium](https://medium.com/@james.durup01) · [Instagram](https://instagram.com/james.d634)
