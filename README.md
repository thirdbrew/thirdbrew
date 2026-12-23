### Hey, I'm thirdbrew

I am studying Industrial and Systems Engineering at Georgia Tech, creating simulations, optimization models, and statistical tests and verifying their correctness.

I created a simulation modeling use of slotting tools to assess cold-chain warehouse throughput. Outside of my school work, I research systematic trading strategies and share the results, including the failures. Some of these results are detailed below. The warehouse example was evaluated on synthetic data.

---

### What I work with

**Core**
&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Modeling**
&nbsp;
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-3B5C86?style=flat-square)
![LP / MIP](https://img.shields.io/badge/LP_%2F_MIP-B8312F?style=flat-square)
![Discrete-Event Sim](https://img.shields.io/badge/Discrete--Event_Sim-5C6BC0?style=flat-square)

**Engineering**
&nbsp;
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

### Selected work

**[Warehouse Layer-Pick Slotting Engine](https://github.com/thirdbrew/layer-pick-slotting)** &nbsp;·&nbsp; `Python` `discrete-event sim`

This determines what pallet should currently go in what pick face, and then the following move. It contains a rules engine that creates advisory ADD/REMOVE/WAIT calls on the status of the floor and a simulator that simulates a full pick day. 84 modules, 295 tests, and it completely runs on a seeded synthetic warehouse. It was developed on a customer's dataset which is not included in the repository or its history. On seed 7 the default policy decreased dead slots on the floor from **77% to 12%**, and increased the waved layer-pick rate from 26.3% to 40.0% (weighted by layers actually waved rather than an hourly average). It can be configured to also use a resupply rack policy, on which dead slots on the floor decrease to 10% and the layer-pick rate increases to 48.3%.

Every rule is a pure function over a snapshot. Because of this attribution is possible. If you want to see what a rule is worth, drop it and run the simulation again. This is how I identified the error in the first version I published. Dead slots were improved 40pp but there was zero change in the layer-pick rate during the entire day's simulation. This was because the rule to fill the freed face was disabled by default and gated a second time, and so the engine only evicted. The number I had led with couldn't tell.

**[Cointegration Pairs Study](https://github.com/thirdbrew/coint-pairs-study)** &nbsp;·&nbsp; `Python` `pandas` `NumPy`

Are stats with some teeth to them sufficient to identify successful pairs trades? On the point-in-time universe of 829 tickers in the S&P 500 from 2011 to 2026, **173,594** pairs appear to be cointegrated, while only **122,920** would be expected by chance. Applying Benjamini-Hochberg FDR control further reduces the number of cointegrated pairs to 1,446. When traded on out of sample data, the pairs generated Sharpe ratios of **-0.25** and -0.19, with the latter involving zero cost. The pre-registered bar was 0.50.

Before evaluation of each of the three hypotheses, a freeze was made and pushed. An adversarial review later found the trading path normalized its z-score using forward looking statistics, which reversed one published conclusion. This reversal is documented, not quietly patched.

**[Limit Order Book & Market Making](https://github.com/thirdbrew/lob-market-maker)** &nbsp;·&nbsp; `Python` `pytest`

This simulation tests two market makers operating in a price-time-priority market with both informed and noise traders. **Naive market making using a fixed bid-ask spread outperforms market making based on the closed form solution proposed by Avellaneda and Stoikov in 6 out of 7 risk levels tested. The 7th can't be compared.** Their formula quotes too close to the mid, so adverse selection costs it more than it earns in spread. Avellaneda and Stoikov incorporate the risk of the inventory they hold, and in their model, no traders have better information than they do. 98 tests.

**[Realistic Backtesting Engine](https://github.com/thirdbrew/Back-Testing-Engine)** &nbsp;·&nbsp; `Python` `pandas` `NumPy`

A bar by bar equity backtesting engine where lookahead bias is impossible. Many backtesters allow for lookahead bias by allowing the strategy to make a decision based on the current bar's close, and then taking a position at that price. This backtesting engine avoids this by allowing a strategy to make a decision, which is then used to generate a 'target' for the next bar, and when that target changes, it is executed. Half-spread, slippage, and commissions are always against the user.

Using this engine, I evaluated a naive EMA(5/8) strategy over 5 years. It showed a **+6.7% gain against +134% for a buy-and-hold strategy**, with higher maximum drawdown and close to zero average daily gain.

**[Systematic Trading Research](https://github.com/thirdbrew/systematic-trading-research)** &nbsp;·&nbsp; `Python` `pandas` `SciPy`

This consists of a 70/30 equity and trend following strategy, a swing strategy, and code used to evaluate both of these strategies. To avoid testing strategies after the fact, the pre-registration module will only test a strategy once the parameters defining success have been committed and pushed. Tests are counted, and the significance level will be appropriately adjusted down.

**8 registered, 5 graded, 4 missed.** The fifth failed but actually confirmed its hypothesis because the criteria was defined backwards. All 5, as well as the initial registrations, are published. One failed by 0.0057 Sharpe and then, against my interest, argued the criterion was the least robust of the three.

**[Kalshi Favourite Bid Test](https://github.com/thirdbrew/kalshi-favourite-bid-test)** &nbsp;·&nbsp; `Python` `pytest`

A forward paper test of one question: does resting a bid once a day on the favourite in a Kalshi market earn more than zero after fees? The code only reads public market data and has no way to place an order, and a test fails the build if that changes. The rules were fixed in code two weeks before the first counted day. Fills are replayed against the public trade record, and the readout uses a bootstrap clustered by event with Benjamini-Hochberg control. 202 tests. **No result yet.** The first period finished logging on 2026-12-02 and has not been read out. The repository holds code only, not the collected data.

---

<sub>Figures represent outputs of the backtest or simulation during the stated period with the cost assumptions. Some of the projects run on synthetic data; the README files will indicate which ones.</sub>
