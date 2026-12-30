# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Build train-only hour-of-week median baseline (fallback train median for absent hour). Define prediction time and known calendar inputs; optional lag 1/24 only if observed before target, no future imputation.

Train one regression model (e.g. random forest/gradient boosting), fit preprocessing on training only, select settings on validation. Clip negative forecasts to zero under declared policy for both methods if needed.

Contract: config/time_split.json; evaluation/forecasts.csv: timestamp,actual_cnt,baseline_cnt,model_cnt,eligible,reason; outputs/metrics.csv, outputs/forecast_week.png.
