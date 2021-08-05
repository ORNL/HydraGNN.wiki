## ORNL CADES

0. Get an interactive job from a queue with P100 GPUs
```
salloc -A ccsd -p gpu_p100 --gpus-per-task=1 -N 2 -n4 -c4 -G4 --mem=0G -t 01:00:00 /bin/bash
```
1. Load installed python modules and programming environment
```
source subdir/name-env/bin/activate
module load PE-gnu/3.0
```
2. Run example
```
srun -n 4 python run_config_input.py
```

## ORNL SUMMIT
1. Load installed python modules and programming environment
```
module use -a /gpfs/alpine/world-shared/csc143/jyc/summit/sw/modulefiles
module use -a /gpfs/alpine/csc143/world-shared/jyc/summit/sw/spack/share/spack/modules/linux-rhel7-power9le

ml gcc
ml anaconda3
ml py-torch-geometric
```
2. Run example
```
bsub -Is -W 30 -P PROJECT -q batch -nnodes 1 jsrun -n1 -a1 -c1 -g1 --smpiargs="off" python run_config_input.py
```