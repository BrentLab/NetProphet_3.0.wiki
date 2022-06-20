<h1/>
```--p_in_expr_target```

```--p_in_expr_reg```

```--flag_global_shrinkage```

```--flag_local_shrinkage```

```--lasso_nbr_fold```

```--flag_microarray```

```--lasso_slurm_nodes``` 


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