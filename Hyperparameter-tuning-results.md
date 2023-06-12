# General
simultaneous predictions of f and z remain a difficult problem. They consistently perform much worse than individual predictions. My guess would be that simultaneous predictions require a much larger model or much larger training sample
# CNN network nuances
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
