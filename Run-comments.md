# Run details 
* runBB : fold snr:300-1200 (2000 samples)  
* runBC : fold_snr:30-300 (10000 samples)  
* runBD : fold_snr:5-30 (8000 samples)  

# Best models so far:
simultaneous predictions of f and z remain a difficult problem. They consistently perform much worse than individual predictions. My guess would be that simultaneous predictions require a much larger model or much larger training sample
# tuning nuances
* Batch normalization generally good for the network
* Dilation generally bad for the network
* same padding is preferred
* smaller batch size (400 instead of 1200) gives better results
* strongest correlation was for the learning rate, the lower the better (around 0.0001)
* decay rate performs optimally b/w 0.55-0.65
* num_cnn_layers best kept b/w 4-6
* num_deep_layers do not have any strong correlations (tend to be around 2 for f predicitons and around 4 for z predictions)
* lower average kernel size (around 15) is better
* average filter size (around 400) was seen as well
* average number of neurons in dense layers seems to have stronger correlation to accuracy compared to filter or kernel size

![image](https://github.com/abhinav70113/binaryML/assets/56803143/42e90bb5-da97-48b1-bada-c5ed068fd89c)

## Best Regressors before hyperparameter tuning (high snr case)

| Predictions | Model type | Median | Accuracy | Val loss | jobid |
|-------------|-------------|---------|----------|-----------|-------|
| f,z (runBB)       | CNN (8 layers + custom loss) | 0.16,0.4 | 79.5,56 | 11.704 | 1051247 |
| f (runBB)          | CNN (4 layers + dilation) | 0.132 | 88.5 | 0.8 | 1115202 | 
| z (runBB) | CNN (4 l + attention) | 0.3 | 70 | 0.08 | 1115199 | 

## Best Regressors after hyperparameter tuning (high snr case)

| Predictions | Model type | Median | Accuracy | Val loss | jobid | trial index | 
|-------------|-------------|---------|----------|-----------|-------|---------|
| f (runBB)         | CNN (4 layers) | 0.08 | 98.25 | 0.06 | 1280525 | 985 * |
| z (runBB) | CNN (2 l + attention) | 0.21 | 75.75 | 0.067 | 1231538_55 | 55 ** |
| f (runBD) | CNN (4 l) | 3.5 | 12.46 | 2939.13 | | 350 |
| z (runBD) | CNN (8 l) | 24.8 | 2.02 | 392.7 | | 853 |
| f (runBC) | CNN (8 l) | 0.14 | 86.3 | 50.5 | | 203 |
| z (runBC) | CNN (8 l) | 0.6 | 43.67 | 26.1 | | 742 |

### Best Architectures

| Hyperparameter index | 55 | 985 | 350 | 853 | 203 | 742 |
| --- | --- | --- | --- | --- | --- | --- |
| initial_learning_rate | 0.00023 | 0.00011 | 0.00041 | 0.00048 | 0.00013 | 0.00014 |
| decay_rate | 0.6 | 0.5 | 0.8 | 0.7 | 0.8 | 0.75 |
| num_cnn_layers | 2 | 4 | 8 | 4 | 8 | 8 |
| batch_normalization | False | True | True | False | False | False |
| num_attention_layers | 6 | N/A | N/A | 2 | N/A | 1 |
| num_deep_layers | 8 | 2 | 4 | 10 | 12 | 8 |
| input_shape | [400, 1] | [400, 1] | [400, 1] | [400, 1] | [400, 1] | [400, 1] |
| patience | 200 | 400 | 400 | 400 | 400 | 400 |
| epochs | 20000 | 20000 | 20000 | 20000 | 20000 | 20000 |
| attention_type | 'simple' | N/A | N/A | 'multi_head' | N/A | 'simple' |
| batch_size | 400 | 400 | 400 | 800 | 1200 | 400 |
| deep_layer_size | '[504, 56, 616, 1072, 800, 1392, 1336, 1096]' | '[88, 400]' | '[200, 160, 120, 80]' | '[200, 1784, 2248, 816, 40, 1936, 656, 2296, 2240, 2048]' | '[144, 288, 432, 576, 720, 864, 1008, 1152, 1296, 1440, 1584, 1728]' | '[16, 32, 48, 64, 80, 96, 112, 128]' |
| conv1d_filters | '[104, 56]' | '[608, 832, 216, 656]' | '[240, 480, 720, 960, 1200, 1440, 1680, 1920]' | '[8, 16, 24, 32]' | '[48, 96, 144, 192, 240, 288, 336, 384]' | '[720, 640, 560, 480, 400, 320, 240, 160]' |
| conv1d_kernel_size | '[13, 15]' | '[75, 94, 112, 114]' | '[63, 56, 49, 42, 35, 28, 21, 14]' | '[23, 29, 13, 10]' | '[36, 32, 28, 24, 20, 16, 12, 8]' | '[5, 14, 55, 23, 9, 49, 41, 22]' |
| padding | N/A | "same" | 'valid' | N/A | 'same' | N/A |
| dilation | N/A | false | False | N/A | False | N/A |
| num_attention_heads | N/A | N/A | N/A | 2 | N/A | 2 |
| num_key_dims | N/A | N/A | N/A | 16 | N/A | 40 |

## Chunk Classifiers
jobid: 112973 100%, 8 layers CNN with dilation

# Mismatch results with the best models:

|type|mismatch mean | mismatch median |
|----|--------------|------------------|
|true (runBB) |  0.063 |  0.028 |
|true (runBC) |0.066| 0.024 |
|true (runBD) |0.047| 0.022 |
|PulsarNet before tuning (runBB)|  0.069 |  0.034 |
|PulsarNet after tuning (runBB)| 0.065 | 0.031 |
|Regressor after tuning (runBC)|0.085| 0.037 |
|Regressor after tuning (runBD)|0.275| 0.275|
|presto ACCEL 1200 (runBB)|  0.097|  0.037 |
|presto ACCEL 1200 (runBC)|0.066| 0.024 |
|presto ACCEL 1200 (runBD)| 0.036 |0.019|

<img width="744" alt="image" src="https://github.com/abhinav70113/binaryML/assets/56803143/28d00ef3-5584-4340-9a66-45c0680eb76a">






