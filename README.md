# Jayant Munde

I build machine learning systems for time series and market data. I work mostly in Python, with XGBoost and scikit-learn for modeling and FastAPI for serving results.

## [Quant Alpha Engine](https://github.com/KaunJayant/quant-alpha-engine)

**How do you keep tomorrow’s prices out of today’s training set?**

I started with a ten-row gap between training and evaluation. With hundreds of stocks per day, that gap could fit inside a single session. I changed the split to keep whole dates together and check the end of every training label against the first evaluation date.

The experiment uses 13 features and a three-class XGBoost model. It runs on synthetic data out of the box, so you can inspect the split and compare predictions with a majority baseline without a market data account.

[Run the experiment](https://github.com/KaunJayant/quant-alpha-engine#reproduce-the-experiment) · [Inspect the tests](https://github.com/KaunJayant/quant-alpha-engine/blob/main/test_engine.py) · [See all five folds](https://github.com/KaunJayant/quant-alpha-engine/blob/main/example.json)

## More projects

| Project | Engineering question | Implementation |
| --- | --- | --- |
| [EEG Task Classification](https://github.com/KaunJayant/eeg-task-classification) | How well do models generalize to a new participant? | Compare pooled scores with participant-held-out scores and [replay six checkpoints](https://github.com/KaunJayant/eeg-task-classification/blob/main/predict.py) on CPU. |
| [NSE Volatility Scanner](https://github.com/KaunJayant/nse-scanner) | Why did a stock rank highly? | [Trace the score](https://github.com/KaunJayant/nse-scanner/blob/HEAD/backend/scorer.py) through volatility, price gaps, volume spikes and news impact. |

I’m interested in AI/ML developer roles where I can work on model evaluation, data pipelines and the APIs that connect them to applications.
