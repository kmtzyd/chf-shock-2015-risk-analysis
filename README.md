# The 2015 Swiss Franc Shock: When a Calm Price Hides the Risk

I first came across the 2015 Swiss franc shock in a Japanese manga, [*FX Senshi Kurumi-chan*](https://www.kadokawa.co.jp/product/322405000464/), whose main character loses far more than her margin on a leveraged EUR/CHF trade. This project looks at the real event behind it.

From September 2011 to January 2015, the Swiss National Bank (SNB) held EUR/CHF at or above 1.20. On 15 January 2015 it removed the floor without warning, and EUR/CHF fell to about 0.85 within minutes.

**Question:** EUR/CHF looked very low-risk while the floor was in place. Was it?

## Key findings

- Annualized volatility fell from 11.6% before the floor to 3.4% during it. Returns during the floor were positively skewed and contained no large fall.
- The 15 January move was 74 to 328 standard deviations. The actual loss was 29 to 119 times the one-day 99% VaR estimated on floor-period data.
- Stop-losses and forced liquidations set a trigger, not a price. Two reported retail fills on the day slipped 5 pips and 965 pips below the planned exit.
- Kurumi's position in the manga, at 24× leverage and within Japan's 25× limit, lost 6.7 times its margin and left a JPY 101.5 million debt to the broker. Working back from those figures, it was closed at about 0.93, some 2,350 pips below its forced liquidation line.

![EUR/CHF 2010–2016](figures/01_eurchf_2010_2016.png)

![Floor-period returns and the 15 January move](figures/04_floor_returns_vs_shock.png)

## Notebooks

| # | Notebook | Content |
|---|---|---|
| 01 | [Background and data](Notebook/01_background_and_data.ipynb) | ECB data, the three periods, the 15 January jump |
| 02 | [The market on 15 January](Notebook/02_market_on_jan15.ipynb) | How exits work, two reported fills and Kurumi's, a hypothetical order book |
| 03 | [One leveraged position](Notebook/03_position_and_leverage.ipynb) | Kurumi's 24× trade, implied fill, broker credit risk |
| 04 | [Why the risk models failed](Notebook/04_model_failure.ipynb) | Volatility, skewness, VaR and ES, leverage stress test |
| 05 | [Conclusion](Notebook/05_conclusion.ipynb) | Findings, lessons for risk management, limitations |

## Data

- ECB euro foreign exchange reference rates for CHF and JPY, daily, 2010–2016 (ECB Data Portal, series `EXR.D.CHF.EUR.SP00.A` and `EXR.D.JPY.EUR.SP00.A`)
- SNB press release and speeches; FFAJ statistics on unpaid losses at Japanese FX brokers; Japan FSA documents on the 25× leverage limit; news reports of individual fills. Full references are at the end of each notebook.

## How to run

```
pip install -r requirements.txt
jupyter lab
```

Run Notebook 01 first. It downloads the EUR/CHF data into `data/raw/`; later notebooks read the saved files.

## Limitations

The ECB reference rate is one price per day. The order book in Notebook 02 is hypothetical. Kurumi's position comes from a manga, so its figures describe a fictional trader, although they are consistent with the real event.
