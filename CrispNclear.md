* Average time taken by presto to do realfft = 2.43s  
* Average time taken by presto to do accelsearch -zmax 8 -sigma 2 -nharm 8 on a CPU = 92.78s (Ran on cpu with the same singularity image as was used or cpu, just without allocation of a cp. Does that work?)  
* Average time taken by presto to do accelsearch -zmax 8 -sigma 2 -nharm 8 on a GPU = 10.42s  
* Recall of the classifier alone runBF 100 indices chunks = 97.4  
* Recall of the classifier alone runBF 50 indices chunks = 98.8
* PulsarNet gpu score = 129s (It was a total mess. the .txt files show a completely different number, one that is comparable to cpu stats, slurm could not retrieve the times of all files, only 300)
* PulsarNet locally data load, fft and normalize time:3.02s
* PulsarNet locally accel search: 12.22s
* PulsarNet locally load modules: 1.70s
* PulsarNet locally average time: 16.94s
* PulsarNet signal found accuracy: 96.7
* PulsarNet found the correct signal in the top confidence chunk 65% of times
* The algorithm found an average of 1339 candidates per simulation
* Algorithm will not work if there are more than two signals in a 50 bins wide chunk
* total number of signals above 7 sigma = 10125
* total number of signals above 7sigma in test set = 2027
* effective number of signals found by pulsarnet above 7sigma = 1887 (93%)
* mismatch pulsarnet putting all signals with sigma below 7 as 1: Mean,0.130 and Median,0.025
* mismatch true: Mean,0.033 and Median,0.010
* mismatch presto: Mean,0.039 and Median,0.012