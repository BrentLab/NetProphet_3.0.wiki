NetProphet can leverage the power of a SLURM environment. To do so, refer to these options and have them in np3 command:
# General Options
```--p_out_dir_logs``` path for output director for log files .err and out

```--data``` a string for name of run chosen by the user

# Lasso Options
```--lasso_slurm_nodes``` number of SLURM nodes ${SLURM_JOB_NUM_NODES}

```-- lasso_slurm_mem``` capacity of SLURM memory allocated by node ${SLURM_MEM_PER_NODE}

# Bart Options
```--bart_slurm_nodes``` number of SLURM nodes ${SLURM_JOB_NUM_NODES}

```--bart_slurm_ntasks``` number of SLURM tasks per the allocated node ${SLURM_NTASKS}

# Combination Options
```--combine_slurm_mem``` capacity of SLURM memory allocated by a node ${SLURM_JOB_NUM_NODES}

```--combine_slurm_nodes``` number of SLURM nodes ${SLURM_JOB_NUM_NODES}

```--combine_slurm_ntasks_per_node``` number of SLURM tasks per the allocated node ${SLURM_NTASKS}

```--combine_slurm_cpus_per_task``` number of SLURM cpus per the allocated task ${SLURM_CPUS_PER_TASK}



# Example
In this example, only presents SLURM options. To be able to fully run NetProphet, other variables have to be defined too. Refer to [README](https://github.com/BrentLab/NetProphet_3.0) page for that.
```
combine_slurm_mem=50G
combine_slurm_nodes=11
combine_slurm_ntasks_per_node=1
combine_slurm_cpus_per_task=1

./${p_src_code}np3 \
    --flag_slurm "ON" \
    --p_out_dir_logs ${path_output_directory_for_logs} \
    --mail_user "dabid@wustl.edu" \
    --mail_type "FAIL" \
    --data "name_of_run" \
    --
```