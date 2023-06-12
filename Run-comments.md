# Best models so far:

## Regressors

| Predictions | Model type | Median | Accuracy | Val loss | jobid |
|-------------|-------------|---------|----------|-----------|-------|
| f,z         | CNN (8 layers + custom loss) | 0.16,0.4 | 79.5,56 | 11.704 | 1051247 |
| f           | CNN (4 layers + dilation) | 0.132 | 88.5 | 0.8 | 1115202 | 
| z | CNN (4 l + attention) | 0.3 | 70 | 0.08 | 1115199 | 

## Chunk Classifiers
jobid: 112973 100%, 8 layers CNN with dilation

# Mismatch results with the best models:
mismatch_true_mean = 0.063, mismatch_true_median = 0.028
mismatch_pred_mean = 0.069, mismatch_pred_median = 0.034
mismatch_presto_mean = 0.097, mismatch_presto_median = 0.039
