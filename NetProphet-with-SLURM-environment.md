NetProphet can leverage the power of a SLURM environment. Refer to these options for NetProphet command:
# General Options
```--flag_slurm``` "ON" to activate SLURM run

```--mail_user ``` email address for monitoring SLURM run

```--mail_type``` a string, such "FAIL", for when to send an email message

```--p_out_dir_logs``` path for output director for log files .err and out

```--data``` a string for name of run chosen by the user




# Example
In this example, only presents SLURM options. To be able to fully run NetProphet, other variables have to be defined too. Refer to [README](https://github.com/BrentLab/NetProphet_3.0) page for that.
```

./${p_src_code}np3 \
    --flag_slurm "ON" \
    --mail_user "dabid@wustl.edu" \
    --mail_type "FAIL" \
    --p_out_dir_logs ${path_output_directory_for_logs} \
    --data "name-of-the-job" \
    --lasso_slurm_nodes 10 \
    --lasso_slurm_mem 30GB \
    --bart_slurm_nodes 20 \
    --bart_slurm_ntasks \
    --combine_slurm_mem 50GB \
    --combine_slurm_nodes 11 \
    --combine_slurm_ntasks_per_node 1 \
    --combine_slurm_cpus_per_task 1
    
```