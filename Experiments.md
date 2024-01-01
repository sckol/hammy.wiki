# Experiments Overview
Each experiment is designed to address one or multiple questions. The process involves modifying the simulator code, generating data, and adjusting post-generation scripts. This cycle is repeated until all questions are answered or it becomes clear that they cannot be answered.

# Naming Convention
To facilitate navigation in the code and data history, a naming system is used for experiment results and data. Experiments are grouped by tags, with each tag containing experiments that are based on the same principle (e.g., Lagrangian or Hamiltonian). Each experiment is assigned a number and has a corresponding page with a description. Within each experiment, there may be multiple hypotheses, each representing an attempt to answer a specific question. Hypotheses are also numbered and may have their own set of fields in the data file.

# Simulator Versioning
When generating a hypothesis, it may be necessary to update the simulator code for performance reasons or to fix bugs. Data from different versions of the simulator is marked by a unique implementation number.

Simulator versions are named in the following format:

`<tag>_<experiment_number>_<hypothesis_number>-<implementation_number>`

# Data Generation
To generate data, the simulator can be started multiple times in several threads, with data being split into chunks. Each data file is named in the following format:

`<tag>_<experiment_number>_<hypothesis_number>-<implementation_number>_YYYYMMDDHHMMSS_<thread_id>_<chunk_number>`

Where:
- `YYYYMMDDHHMMSS` is the datetime of the simulator start
- `thread_id` is the sequence number of the thread in this run
- `chunk_number` is the sequence number of the chunk in this run


# Experiment List
## tag: lagrangian
А bunch of experiments aimed to prove that particle motion in a field can be simulated with a random walk.
- [Experiment 1: Uniform Motion](wiki/Experiment-1:-Uniform-Motion) Experiment 1: uniform motion