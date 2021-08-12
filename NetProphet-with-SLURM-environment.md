NetProphet can leverage the power of SLURM environment. To do so, refer to these options and have them in np3 command:
- general options
    - p_out_dir_logs: path for output director for log files .err and out
- lasso options
    - lasso_slurm_nodes
    - lasso_slurm_mem
```
# general options
p_out_dir_logs=/path/output/directory/for/logs/

# lasso

# bart

# combination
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