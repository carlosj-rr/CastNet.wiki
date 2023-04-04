# Overview
If you want to have an idea of how long your simulation will take, here are some benchmarks that may help you know. Of course, each computer is different, so knowing for certain will require running a short toy project in order to have a starting point.  
All of the following benchmarks were run with a tree that is identical to the 'proof-of-concept' (POC) one in the original CastNet paper [add link!]:
```
                             __10K gens__A  
                            |  
        __10K gens__Anc(A,B)|  
       |                    |__10K gens__B  
       |  
founder|  
       |                     __10K gens__C  
       |                    |  
       |__10K gens__Anc(C,D)|  
                            |__10K gens__D  
```
So, a founder is created, then 10K generations run independently to produce the ancestor to all four tips, one ancestor produces tips **A** and **B**, and the other ancestor produces tips **C** and **D**. All benchmarks were replicated 100 times.

Now, we can see how modifying certain parameters affect the simulation time. These runs were done on an HPC cluster with Intel® Skylake® processors using AVX-512. Each node has 16 CPUs with a maximum clock rate of 4.5 GHz. The memory needed did not exceed 16 Gbs of RAM.

### Varying number of genes (gene size remaining at 3,000 bps).  
For this benchmark, we simulated the tree above with 1:30 genes in the genome (and by extension gene regulatory networks from 1:30 genes of size). In order to make the comparisons consistent with the POC presented in the CastNet paper, we scaled mutation rate to remain at the same rate of mutations per genome per generation, correcting for genome size. This is important because genome sizes which are smaller from the POC (i.e. 5 genes of 3000bp each, 15K bases total), if simulated under the same evolutionary rate as the POC (*μ = 5.6666E-6*), would result in increasingly smaller numbers of mutations, and thus, in unrealistically quick simulations. Conversely, for larger genomes the number of mutations would increase, creating unrealistic comparisons as well. See boxplot below:


![Gene number increases analysis time in a linear fashion. Each gene increases simulation time by roughly 10 minutes](https://github.com/carlosj-rr/CastNet/blob/canonical/figs/Gene_number_vs_Time.svg)

This boxplot shows that the 100 replicates varied very little in the time they took to complete since the boxes are very small, and that the increase in time is linear, with each additional gene adding roughly 10 minutes to the simulation time. Red dotted lines are hours, so for the specific hardware configuration used here, the largest analysis, which simulated a genome of 30 genes, took about 4h40m to complete.

### Varying population sizes
For this benchmark we ran simulations of five genes (same as the POC in the original paper), but instead of the 100-strong populations that the proof of concept did, we tried with 50, 100, 200, 300, 400, 500, 1000, and 2000 individuals. We left all other parameters the same as the POC. See boxplots below:

![The increase in simulation time with population size increases at a rate of an hour per 100 additional individuals, but doubling the population size from 1000 to 2000 individuals only increases the analysis time by an additional hour, not 10 more as expected.](https://github.com/carlosj-rr/CastNet/blob/canonical/figs/Pop_size_vs_time_benchmarks.svg)

This boxplot shows a stable trend of increase for which adding 100 new individuals to the population increased the simulation time by an hour, a trend that changes when stepping from 500 individuals to 1000 individuals, where it also remains as an increase of one hour, which was also the case when the population size was increased from 1,000 indivduals to 2,000 individuals.

### Varying mutation rates
Mutation rates can range from 0 (no mutations ever happen), to 1 (each site is mutated once on each generation). Of course either extreme is unrealistic, but we because the function that mutates the genome and regulatory matrix is the main bottleneck, we wanted to have a clear benchmark of how increasing the mutation rate increases analysis time. Thus, we ran the same simulation of the POC (same tree as above, 5 genes, population size of 100 individuals), but tested mutation rates ranging from 1e-08 to 1e-1, with steps halfway, i.e. [1e-08, 5e-08, 1e-07, 5e-07, ...]. Here we decided to use violin plots because many of the simulations at a higher mutation rate led to the extinction of some or all of the lineages, resulting in an early stop of the simulation.

![mutation rate from 1e-8 to 1e-5 does not increase analysis time much more above around 30 mins, but then analysis time increases, although at mutation rates of 1e-3 the runs begin to fail. At 5e-1 and 1e-1, all simulations fail.](https://github.com/carlosj-rr/CastNet/blob/canonical/figs/Mut_Rate_vs_Time.svg)

These violin plots show how mutation rates ranging from 1e-8 to 1e-5 do not seem to affect the analysis much, the total simulation time remaining under 30 mins. At 5e-5 the analysis time begins to increase noticeably, a trend that remains through to 5e-4, but by 1e-3, the violin plots begin to look bimodal due to early termination of replicates. At this point, the mutation rate is too high and leads to the extinction of some or all populations. This trend worsens in the next rates: 5e-3, 1e-2, 5e-2, and in the last two parameter settings, 5e-2 and 1e-1, all simulations fail, showing that there is a hard bound for this parameter value.