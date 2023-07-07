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

## Accuracy and median result on predicted index and z for presto and NN in both high and low snr case
Period accuracy gives the number of test simulations for which the predicted index lies within 0.5% of the true index.
| Snr group | Period accuracy NN low snr (Frequency) | Period accuracy NN low snr (Z drift) | Median percent deviation NN low snr (Frequency) | Median percent deviation NN low snr (Z drift) | Period accuracy NN high snr (Frequency) | Period accuracy NN high snr (Z drift) | Median percent deviation NN high snr (Frequency) | Median percent deviation NN high snr (Z drift) | Period accuracy presto (Frequency) | Period accuracy presto (Z drift) | Median percent deviation presto (Frequency) | Median percent deviation presto (Z drift) |
|-----------|----------------------------|-------------------------|--------------------------------------|-----------------------------------|---------------------------------------|------------------------------------|---------------------------------------------|------------------------------------------|------------------------------------|---------------------------------|--------------------------------------------|-----------------------------------------|
| 0         | 42.746616                  | 11.411992               | 0.6174823                            | 3.895078                         | 25.338491                             | 8.7040615                          | 4.298354                                    | 4.499808                                 | 4.83559                            | 32.108315                       | 6.6832833                                  | 0.7514631                               |
| 1         | 62.37864                   | 23.543688              | 0.35330245                           | 1.1431981                        | 88.1068                               | 26.456312                          | 0.12091759                                 | 1.053488                                 | 4.3689322                          | 42.718445                       | 6.337023                                   | 0.6096784                               |
| 2         | 61.916466                  | 28.255527              | 0.32809305                           | 0.9888868                        | 95.331696                             | 46.437347                          | 0.08494384                                 | 0.566244                                 | 4.668305                           | 38.57494                        | 6.1920104                                  | 0.6242786                               |
| 3         | 60.102303                  | 26.85422               | 0.3597043                            | 0.98086214                       | 94.62916                              | 52.941177                          | 0.080702014                                | 0.45527396                              | 4.0920715                          | 43.734013                       | 6.4142494                                  | 0.5728261                               |
| 4         | 58.666664                  | 32.8                    | 0.36153185                           | 0.8409037                        | 96.0                                  | 60.8                               | 0.08546711                                 | 0.3697268                                | 2.9333332                          | 40.266666                       | 6.601511                                   | 0.6326153                               |




