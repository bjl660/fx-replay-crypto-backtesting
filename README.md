# crypto backtesting software: where FX Replay fits, what it costs, and when another tool is better

If you want to practise trading Bitcoin, Ethereum or other crypto markets by replaying historical charts candle by candle, FX Replay belongs on your shortlist. If you want to write strategy code and have a machine test thousands of trades automatically, it is the wrong starting point.

That distinction saves a lot of wasted subscriptions. FX Replay is primarily a **manual market-replay, trading-practice and journaling platform**, not an automated crypto strategy backtester. Its free plan is genuinely useful for finding out whether you like that workflow. Its Pro plan is the one most serious crypto users should examine closely, because several major exchange data feeds and seconds-level replay are marked Pro-only.

Disclosure: the FX Replay links below are affiliate links. If you subscribe through them, I may receive a commission at no additional cost to you. That also gives me a reason to tell you when a free competitor or a different kind of software would serve you better.

## Quick answer: which crypto backtesting setup fits you?

| What you actually want to do | Best fit from the tools compared here |
| --- | --- |
| Replay crypto charts manually, practise entries and exits, keep a trade journal | **FX Replay**, subject to checking which crypto feed your plan can access |
| Do the same kind of manual replay without paying today | **A-Backtest**, which says all features are free until its stated support-package start date of 1 January 2027 |
| Test rules automatically in a browser without writing code | **Coin Backtest** |
| Backtest DCA, grid and combo bots, then continue into bot automation | **Gainium** |
| Run coded strategies with formal overfitting and lookahead checks | **OptAlgo** |
| Build, optimize and eventually operate an open-source Python trading bot | **Freqtrade** |

FX Replay’s free tier has no trial countdown and does not automatically convert into a paid subscription. Paid plans have a five-day free trial, with no credit card required to start.

👉 [Open FX Replay and check the current plans](https://www.fxreplay.com/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen)

## FX Replay plans, prices and limits

All prices below are in US dollars. Taxes may apply depending on your location. The annual effective monthly prices are calculated from the published yearly totals; your renewal terms are worth checking separately before you commit to a multi-month subscription.

| Plan | Price and billing | Important limits and features | Purchase |
| --- | --- | --- | --- |
| **Beginner** | **Free** indefinitely; no credit card required and no automatic conversion to paid | 2 backtesting sessions; each session covers up to 1 month and 50 trades; trade history retained for 1 week; 1 indicator; no multi-chart layouts; 6 assets per session; Go To available 3 times per hour; economic calendar for 1 country, past news only | [ Start with FX Replay free](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |
| **Intermediate** | **$17.99/month**, or **$180/year** ($15/month equivalent, saving $35.88 versus monthly billing); 5-day free trial | 10 sessions; unlimited session duration; 200 trades per session; 6-month trade-history retention; 3 indicators; multi-chart layouts with up to 2 charts; 6 assets per session; unlimited Go To; economic calendar for 2 countries | [ Buy FX Replay Intermediate](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |
| **Pro** | **$35/month**, or **$350/year** ($29.17/month equivalent, saving $70 versus monthly billing); 5-day free trial | Unlimited sessions and trades per session; trade history retained indefinitely; unlimited indicators; published comparison details list multi-chart layouts with up to 8 charts, while the pricing page advertises unlimited multichart use; unlimited Go To and economic calendar; seconds data; futures and stocks data; auto break-even and rewind price | [ Buy FX Replay Pro](https://www.fxreplay.com/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen) |

A detail on the multichart row is worth noting: FX Replay’s own pages use slightly different wording, with “up to 8 charts” for multi-chart layouts in the detailed plan table and “unlimited” multichart on the summary pricing page. If running nine or more charts simultaneously matters to you, confirm the exact limit before paying rather than treating either phrase as a promise.

### Free is for evaluation, not an unlimited crypto training environment

Two sessions and 50 trades per session sound adequate until you try to study a specific market regime. A multi-week test can fill 50 trades quickly, and a one-week history-retention window means you cannot comfortably build a long-running library of reviews on the free tier.

The single-indicator limit is the other major constraint. A trader who practises naked price action may barely notice it. Someone testing an EMA structure alongside RSI, volume and a volatility measure will hit it immediately.

The free plan still has a legitimate purpose: verifying replay feel, order entry, chart navigation, data loading and statistics on the equipment you actually use. Do not buy it a paid tier on the basis of features alone. Use it to learn how FX Replay behaves in your browser.

### Intermediate is mainly a session-capacity upgrade

Intermediate removes the short duration cap and raises you to 10 sessions and 200 trades per session. Its three-indicator allowance and two-chart layouts make it more practical for a defined discretionary setup. Six months of retained trade history also makes review across several weeks or months realistic.

For crypto specifically, it is not automatically the best-value paid tier. If the exchange and instrument you need are Pro-only, Intermediate’s extra sessions do not solve your underlying problem.

### Pro makes sense when data access or workload, not convenience, is the deciding factor

Pro adds the data and scale features intensive users are most likely to need: seconds-level timeframes on supported assets, broader market access, unlimited sessions and trades, unlimited indicators and permanent history retention. The annual plan lowers the effective monthly cost from $35 to about $29.17, a $70 saving over twelve monthly payments.

That does not make annual billing automatically sensible. First use the five-day trial and confirm three things in your own account: your desired crypto pairs are included, their history starts far enough back for the regimes you want, and replay performs acceptably on your browser and connection.

## The crypto data catch most reviews gloss over

FX Replay’s asset documentation says crypto data can extend back to **2011**, depending on the asset and exchange. Every asset can generally be replayed on timeframes from **1 minute to monthly**, while seconds timeframes are available on Pro for supported instruments.

Its Markets listing gives a more specific and important picture. Major exchange-sourced crypto feeds, including listings associated with Binance, Binance.US, Bitstamp, Coinbase, Crypto.com and Gemini, are labelled **Pro only** in the current asset data. Some broker-sourced crypto instruments, including examples from Dukascopy, appear with Beginner availability and 1-minute-based timeframes.

So “crypto is available” and “the exact BTC or ETH market you trade is available on your plan” are not equivalent statements. A Binance perpetual-futures trader, a Coinbase spot trader and someone practising on a broker’s crypto CFD can face different plan requirements.

Before choosing Intermediate, check four fields for the exact symbol on FX Replay’s Markets page:

- The exchange or broker source, not merely the ticker.
- Whether the instrument is spot, perpetual or another contract type.
- The earliest available date and supported timeframe granularity.
- The plan label attached to that particular listing.

This matters because BTCUSDT on one venue is not a perfect substitute for BTCUSD on another. Historical price levels, spreads, contract specifications and available history can differ. If your strategy depends on venue-specific price behaviour, choosing a different feed simply because it is cheaper weakens the test.

## What FX Replay does well for crypto traders

Its strength is the distance between “I have an idea” and “I can execute it repeatedly under pressure.” Candle-by-candle replay forces you to make decisions without seeing the completed move. You can jump to a date, trade forward, log positions and review the session afterwards.

That workflow suits several common crypto approaches:

- Price-action entries using structure, liquidity concepts and multi-timeframe context.
- Discretionary setups involving many indicators or drawings, where a rigid rules engine cannot easily express the decision.
- Practising execution during fast markets, including stop placement and position management.
- Building screen time around a specific setup before risking money.

The drawing and analysis experience is often compared with TradingView, and that familiarity lowers the learning curve. FX Replay also supplies a useful set of review tools. Its statistics break performance down by session, day and hour. A Monte Carlo simulator explores how results could develop over 100, 200 or 300 trades, and a risk-reward simulator helps examine payoff structure. Commissions and spreads can be configured so the results are not built entirely on frictionless fills.

The economic calendar is less central to crypto than to foreign exchange, since crypto trades continuously and reacts to different catalysts. Still, macro news can drive crypto volatility, and having past news near the chart is useful when reviewing those periods.

### Journaling and review are more than decorative extras

FX Replay can journal real trades as well as replayed ones. Its documented connections include MetaTrader 4 and 5, cTrader and TradeLocker, with report imports from Tradovate and NinjaTrader. That is handy if your crypto trading happens elsewhere and you want one place to review decisions.

FXR Script provides a way to build custom indicators. The platform also advertises AI review of trades. Treat those as aids to inspection, not proof that a setup has an edge. A persuasive post-trade explanation can still rationalize a losing process.

The prop firm simulator is a narrower but well-designed feature. You set a profit target, maximum daily loss and overall loss limit. In this mode, going backwards is disabled, which keeps it closer to a real evaluation. Passing produces a certificate. It can help you practise risk limits, although a simulated pass says nothing about platform rules, execution differences or your behaviour with real money.

## Where FX Replay is weaker for crypto

**It does not automatically validate a coded strategy.** You can manually test a hypothesis, but you cannot assume that the trades you chose during replay represent every signal your rules would generate. Two users replaying the same period can legitimately produce very different results.

That makes FX Replay poor at answering questions such as “Would this exact strategy have been profitable across all 50,000 signals?” or “What happens after 500 parameter combinations?” For those questions, you need an automated engine.

Its official material reviewed here also does not specify a crypto perpetual-futures model with automatic funding payments and exchange-style liquidation. It does document configurable commissions and spreads. That is not the same thing. If you trade leveraged perpetuals, do not assume funding, maintenance margin, liquidation fees or venue-specific order-fill rules are simulated unless FX Replay confirms them for your exact setup.

Manual replay has a subtler limitation: it tests **you with the strategy**, not just the strategy. That is valuable when execution skill is your bottleneck. It is misleading when you mistake a good day of discretionary decisions for a stable system property.

Finally, manual replay can itself be overfit. If you repeatedly practise the same famous 2021 or 2024 trend, memorize where price went, or keep changing your entry criteria until the historical winners look obvious, you are learning the sample. Better practice includes hidden starting dates, unseen market regimes, fixed rules written before replay and a separate validation period.

## FX Replay versus the main crypto backtesting alternatives

These tools solve different problems. Choosing purely by price or indicator count usually puts you in the wrong category.

| Software | How it tests | Crypto strengths | Main compromise | Cost information available |
| --- | --- | --- | --- | --- |
| **FX Replay** | Manual chart replay, order practice, statistics and journaling | Broad market scope, exchange-specific listings, historical news, Monte Carlo and risk-reward tools, journal imports, optional custom indicators | Not a coded strategy backtester; major exchange crypto feeds and seconds data are Pro-only on the current listings; free tier limits are tight | Free; Intermediate $17.99/month or $180/year; Pro $35/month or $350/year |
| **A-Backtest** | Browser-based manual bar replay with orders on the chart | Binance history for BTC, ETH, SOL, BNB, XRP and DOGE; 1-minute data aggregated into timeframes; long/short trading; taker fees per side; SL/TP fills respect gaps and candle order; 97 indicators and 57 drawing tools; R-multiples and per-setup statistics | Requires an account; narrower coin list than broader multi-asset platforms; less emphasis on advanced research validation | Currently advertised as free with all features included; its FAQ says support packages start on 1 January 2027 |
| **Coin Backtest** | Automated rules backtesting in your browser | Seven years of Binance spot data for BTC, ETH, SOL, XRP, DOGE and ADA; eight timeframes from 5 minutes to weekly; up to five AND-linked entry triggers; filters, five exit types, fees, leverage and isolated-margin liquidation modelling; CSV export | Designed around its supported indicators and rule-building interface rather than arbitrary Python; only six specified spot markets | Free, no signup; calculations stay in the browser |
| **Gainium** | Automated bot backtesting | Grid, DCA and combo bots; multi-coin tests; exchange fees; futures liquidation emulation; unlimited historical bars; tests against random entries over the same period; TradingView integration | Built around bot logic rather than arbitrary manual discretionary replay; its own comparison notes ideal fills with fees in backtests, unlike real slippage | Backtesting advertised as unlimited and free |
| **OptAlgo** | Python strategies with automated research and anti-overfitting checks | Candles down to 1 minute, fees, exact funding payments, minimum order sizes and other exchange rules; minute-level fills; lookahead and determinism checks; deflated Sharpe probability; walk-forward, purged cross-validation, CPCV and Monte Carlo tools | Requires vectorised Python using numpy and its SDK; more analytical machinery than a discretionary trader needs | Validation free; Free plan includes 50 backtest units/month, with one unit covering up to 10 seconds of runtime; Plus includes 30 units/day and Pro 200/day, but no Plus or Pro prices were available in the checked material |
| **Freqtrade** | Open-source Python bot framework with backtesting and live/dry-run operation | Major spot and futures exchanges, strategy optimization with Hyperopt, FreqAI, backtesting analysis, lookahead-analysis and recursive-analysis commands, dry-run mode | Requires Python and technical setup; backtest results depend heavily on how you configure data, fees, strategy and exchange behaviour; self-management is your responsibility | Software is free and open source under GPLv3; you supply hardware, hosting and other infrastructure |

### The closest comparison is A-Backtest, not Freqtrade

For manual crypto chart practice, A-Backtest is the most direct free alternative here. Its feature set is unusually concrete: taker fees per side, SL/TP orders, gap-aware fills, 97 indicators, 57 drawing tools and risk-based position sizing calculated from account risk and stop distance. It also logs win rate, expectancy, drawdown and performance by setup.

Its six named crypto pairs are enough for many Bitcoin and altcoin traders, and the hidden random-date option is useful for reducing hindsight. The account requirement is a mild inconvenience rather than a serious limitation.

The pricing caveat is timing. A-Backtest says everything is free today and that support packages begin on **1 January 2027**, which is only days away from the date of this article. If free access is your main reason to choose it, read its current plan terms again before investing dozens of hours into a workflow there. FX Replay’s free plan, by contrast, is explicitly described as continuing indefinitely.

Choose A-Backtest first if you want to try manual replay now at zero cost and its six markets cover your needs. Choose FX Replay if you value its broader market scope, journaling connections, replay statistics or longer-term platform roadmap.

### Coin Backtest is better when you want honest, quick rule tests

Coin Backtest’s default behaviour addresses several common sources of inflated backtests. Signals are evaluated on closed candles, trades open at the next candle’s open, fees are charged on both sides by default, and leverage includes isolated-margin liquidation. Its browser engine is checked against an independent Python implementation, with the published golden-test tolerance of 1e-9 and 105 automated tests per release.

It also includes period-by-period results, profit factor, maximum drawdown, equity curves and trade-level CSV export. That makes it much faster to falsify a simple idea than manual replay.

Its own published stress test is a useful dose of realism: eight popular strategies were each run on six coins under identical conditions, and only **9 of 48 combinations made money**. The page also frames its preset templates as hypotheses to test, not strategies to trust. That attitude is more useful than a wall of large return screenshots.

Choose it if your strategy can be expressed with its indicators, filters and exits. Choose FX Replay if your edge depends on discretionary context that cannot be reduced to five triggers.

### Gainium wins for grid and DCA bots

Manual bar replay is a poor way to test a grid bot. A grid strategy may place and adjust many orders within a small price range, making order-by-order human simulation slow and error-prone. Gainium’s backtester is built for grid, DCA and combo structures, including arithmetic and geometric grids, dynamic grids, price- or time-based DCA and combinations where DCA orders create mini-grids.

Its random-entry comparison is especially useful. The idea is simple: compare a strategy’s result with bots entering randomly during the same market period. A result can beat buy-and-hold and still owe much of its performance to exposure to a rising market rather than to good entry timing. Random baselines do not settle the question, but they add context that a raw return figure lacks.

Gainium’s comparison table is also unusually candid about a limitation: backtests include fees but use ideal fills, while live trading involves real fills and slippage. That is a reason to paper-trade afterward, not a reason to dismiss backtesting.

### OptAlgo and Freqtrade serve serious automation users

OptAlgo is the research-heavy option. Its lookahead test does more than scan code for suspicious syntax: it reruns a strategy with data cut at sampled bars and at bars where it traded, and reruns identical data to check determinism. Runs that peek ahead receive a D honesty grade and are not deployed.

Its A-to-D honesty grades incorporate how realistically trades were simulated. Grade A covers real-data fills with fees, funding and exchange rules. Lower grades flag assumptions, coverage gaps or unrealistic behaviour. The deflated Sharpe calculation accounts for variants tried on overlapping data during the previous 30 days, addressing the fact that testing enough bad strategies will eventually produce an impressive-looking winner.

Its research jobs include walk-forward analysis, nested walk-forward, purged cross-validation, CPCV, Monte Carlo and permutation tests, with verdicts such as robust, inconclusive or likely overfit. If you can express your strategy in vectorised Python, this is far stronger evidence than manually replaying a few appealing charts. The trade-off is coding and computing how many backtest units your experiments consume.

Freqtrade is the option when backtesting is part of a larger automation project. It runs on Python 3.12+, supports Docker and native installation, and includes dry-run trading, backtesting, plotting, Hyperopt, FreqAI and machine-learning optimization. Built-in `lookahead-analysis` and `recursive-analysis` commands help investigate two important strategy defects. It also supports Telegram control and a web UI, with SQLite persistence.

Its recommendation to start in Dry-Run is sound. Its own disclaimer emphasizes that the software is for educational purposes, that users trade at their own risk and that coding knowledge is strongly recommended. Freqtrade gives you control and avoids a strategy-backtesting subscription, but “free software” does not mean zero total cost: you still handle data quality, hosting, updates, exchange connectivity and the consequences of deploying a flawed strategy.

## How to avoid fooling yourself, whichever software you pick

A realistic tool cannot rescue an unrealistic research process. Use the following checks regardless of platform.

**Separate strategy discovery from validation.** If you adjust parameters while looking at a period, that period is now part of development. Keep later data untouched until the rules are fixed.

**Count every variant, including the informal ones.** Changing RSI from 14 to 17, then changing take-profit, then testing another year is still searching for a better historical result. A single spreadsheet of all attempts is more honest than remembering only the final configuration.

**Include costs that belong to the instrument.** Spot fees and perpetual funding are different problems. Leveraged positions also need liquidation rules. A backtest that looks good before funding but deteriorates after it may never have had an edge.

**Judge drawdown before return.** A high total return means little if the path to it would have breached your risk limit or caused you to stop trading. Maximum drawdown, losing streaks and time spent under water matter more to survival than the final equity number.

**Look for neighbouring-parameter stability.** If an RSI threshold of 30 works and 29 or 31 fail badly, you may have found a lucky historical point. This is a warning, not an automatic rejection; understand why the parameter is sharp rather than assuming a wide plateau exists.

**Do not treat Monte Carlo as a truth machine.** A simulation built from historical trades inherits the quality and biases of those trades. It can show how trade order and risk affect outcomes. It cannot manufacture edge from an overfitted sample.

**Move through stages.** For an automated strategy, backtest, out-of-sample testing, paper or dry-run trading and small-size live trading answer different questions. For discretionary trading, replay practice followed by real-time simulation serves a similar role. Gainium’s suggested sequence—backtest for fast iteration, paper trade to confirm, then consider live deployment—is sensible precisely because none of those stages duplicates the others.

## Performance and billing complaints are worth taking seriously

FX Replay’s feature list is strong, but the user feedback is not uniformly positive.

An independent review analysis published after checking Trustpilot on 9 October 2026 read **272 of 650 reviews**: the 200 most recent plus every one- to four-star review. Its author identified recurring complaints about slowness, frozen charts and candles failing to load, with complaints described as continuing from 2023 into 2026. There were also user reports of being charged after cancelling. Those are reports, not verified outcomes for every customer, and they do not prove that any particular charge was improper. They are enough to justify caution.

The same analysis noted that FX Replay replied to 104 of the 272 reviews it read, often asking users to email support and sometimes offering a free month or credits. It also cautioned about 142 five-star reviews in 2026, many consisting of one line and many connected with company invitations. Review counts alone should not drive your purchase.

A few practical precautions reduce the risk for you:

1. Run the free plan before starting a trial. Check chart loading and replay speed on your own computer, browser and network.
2. Test the exact exchange feed and date range you need during the five-day trial. A smooth demo on another asset tells you little about your intended workload.
3. Save confirmation when you cancel or change a plan. Keep the plan name, billing frequency and confirmation date together.
4. Review your payment method’s statement after renewal or cancellation, especially if you subscribed to monthly billing.
5. Read FX Replay’s current refund policy before buying annual billing. Do not assume an annual subscription can be refunded simply because you stop using it.

If slow chart loading appears during your trial, do not rationalize it as a small annoyance. Replay practice depends on interactive feedback; a tool that regularly interrupts that feedback can undermine the main reason to pay.

## Who should buy FX Replay, and which plan makes sense?

**Start free if** you are still deciding between manual replay and automated backtesting. Two sessions are enough to test the interface, order handling and basic statistics. Do not interpret the limits as evidence that you need to pay immediately.

**Choose Intermediate if** you mainly use broker-sourced instruments that your plan can access, practise a few times a week, need up to three indicators or two-chart layouts, and do not require seconds data. At $180 annually it is a modest commitment, but its crypto value depends entirely on the feed you need being available to your plan.

**Choose Pro if** you need one of the major exchange crypto feeds labelled Pro-only, want seconds-level replay where supported, use more indicators, or expect to run enough sessions to hit Intermediate’s ten-session allowance. Pro is the cleaner recommendation for serious crypto replay; it is also the plan where checking exact asset availability before purchase matters most.

**Buy annual billing only after a successful trial.** The savings are real: $35.88 per year on Intermediate and $70 per year on Pro compared with twelve monthly payments. They are not worth much if you dislike the replay performance or discover that your preferred market behaves differently from the feed you tested.

**Skip FX Replay** if your main goal is automated, coded strategy validation, grid-bot testing or parameter optimization. Coin Backtest, Gainium, OptAlgo or Freqtrade will get you to a relevant answer faster. For free manual replay on the six supported coins, try A-Backtest before paying anyone.

My overall verdict is straightforward: FX Replay is one of the stronger choices for **practising discretionary trading on replayed markets and reviewing the resulting journal**. It is not a universal answer to “crypto backtesting software,” and Pro-only exchange data is the key fact to verify before subscribing. Use the free plan, test your exact symbols, then upgrade only for limits or data access you have personally encountered.

👉 [Check FX Replay’s current pricing and start with the free plan or five-day trial](https://www.fxreplay.com/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li-wen)
