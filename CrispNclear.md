Average time taken by presto to do realfft = 2.43s
Average time taken by presto to do accelsearch -zmax 8 -sigma 2 -nharm 8 on a CPU = 92.78s (Ran on cpu with the same singularity image as was used or cpu, just without allocation of a cp. Does that work?)
Average time taken by presto to do accelsearch -zmax 8 -sigma 2 -nharm 8 on a GPU = 10.42s
Recall of the classifier alone runBF 100 indices chunks = 97.4
Recall of the classifier alone runBF 50 indices chunks = 98.8
Algorithm will not work if there are more than two signals in a 50 bins wide chunk