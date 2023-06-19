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

|type|mismatch mean | mismatch median |
|----|--------------|------------------|
|true|  0.063 |  0.028 |
|NN Classifier before tuning|  0.069 |  0.034 |
|presto|  0.097|  0.039 |
|PulsarNet| 0.065 | 0.031 |

<img width="744" alt="image" src="https://github.com/abhinav70113/binaryML/assets/56803143/28d00ef3-5584-4340-9a66-45c0680eb76a">

