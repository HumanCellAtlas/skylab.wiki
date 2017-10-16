
### Table of Contents

* [Run Specification and Output Locations](#run-specification-and-output-locations)
* [Timing and Cost Results](#timing-and-cost-results)

-----------------

### Run Specification and Output Locations
The 10x count benchmark WDL (commit [ef443f1](https://github.com/HumanCellAtlas/skylab/tree/ef443f13d1873e41814a43a03c6e7fa9ae8f1d54)) was run on the benchmark pbmc8k dataset from 10x. The inputs and outputs for this run are all available: 

1. [Input JSON](https://github.com/HumanCellAtlas/skylab/blob/master/10x/count/pbmc8k_inputs.json)
2. Output files: [gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/outputs/](gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/outputs)
3. Run Metadata: [gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/metadata.json](gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/metadata.json)
4. Raw Cost Data: [gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/cost.txt](gs://broad-dsde-mint-dev-teststorage/10x/benchmark/full_size/cost.txt)

### Timing and Cost Results:
The 10x pipeline takes approximately 468 cpu hours and costs $244 to run the pbmc8k benchmark dataset, an experiment with 770 million reads spread across 8391 cells. The total wall clock time was 17h52m. 

The run time was split across several tasks: 

[[images/10x/timing.png]]

The cost is highly correlated, as most tasks use similar amounts of disk and memory. 

[[images/10x/cost.png]]