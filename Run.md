## ORNL CADES

1. Get an interactive job from a queue with P100 GPUs
```
salloc -A ccsd -p gpu_p100 --gpus-per-task=1 -N 2 -n4 -c4 -G4 --mem=0G -t 01:00:00 /bin/bash
```
2. Load installed python modules and programming environment
```
source subdir/name-env/bin/activate
module load PE-gnu/3.0
```
3. Run example
```
srun -n 4 python run_config_input.py
```