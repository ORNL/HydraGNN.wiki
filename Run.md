## ORNL CADES

1. Get an interactive job from a queue with P100 GPUs
```
salloc -A ccsd -p gpu_p100 -N 1 -n1 -c1 -G1 --mem=0G -t 01:00:00 /bin/bash
```
2. Load installed python modules and programming environment
```
source subdir/name-env/bin/activate
module load PE-gnu
```
3. Run example
```
mpirun -np 2 python run_config_input.py
```