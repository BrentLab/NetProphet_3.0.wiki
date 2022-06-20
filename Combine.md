# Parameters

```--p_in_binding_event``` path of the file of binding event, a .tsv file of two columns indexed by 'REGULATORS' and 'TARGETS'. 

```--l_in_name_net``` a string for the names of the combined networks separated by comma.

```--l_in_path_net``` a string for the paths of the combined networks separated by comma.

```--p_src_code``` path of the source code of NetProphet.

```--p_out_dir``` path of the output directory NetProphet results.

```--slurm_ntasks_per_node``` number of SLURM tasks per the allocated node ${SLURM_NTASKS}

```--slurm_cpus_per_task``` number of SLURM cpus per the allocated task ${SLURM_CPUS_PER_TASK}

```--slurm_nodes``` number of SLURM nodes ${SLURM_JOB_NUM_NODES}

```--slurm_mem``` capacity of SLURM memory allocated by a node ${SLURM_JOB_NUM_NODES}. It should be set to 1 unless flag_training="ON-CV". For 10-CV, set combine_slurm_mem to 11

## Parameters for training with 10-CV
```--flag_training``` "ON-CV" for 10-CV


## Parameters for training with subset of TFs
```--flag_training``` "ON-SUB" for training a subset of TFs

```--combine_cv_nbr_fold``` (default 10)

## Parameters for training with integration
```--flag_training``` "ON-INT" for training with integration
 
## Parameters for no training
```--flag_training``` "OFF" for no training

```--p_in_model``` path of the file of the pre-built model
