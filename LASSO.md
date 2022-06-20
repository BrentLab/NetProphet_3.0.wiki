# LASSO parameters

```--p_in_expr_target``` log2 fold-changes of expression levels of the target genes. A .tsv file, rows and columns are indexed by the target gene ids and sample ids  

```--p_in_expr_reg``` log2 fold-changes of expression levels of the regulators. A .tsv file, rows and columns are indexed by the regulator ids and sample ids.  

```--flag_global_shrinkage``` "ON" for global shrinkage, "OFF" otherwise (default OFF).

```--flag_local_shrinkage``` "ON" for not using the global shrinkage, "OFF" otherwise (default ON).

```--lasso_nbr_fold``` number of CV for selecting optimal lambda. This parameters works only if ```flag_global_shrinkage``` is "ON" 

```--flag_microarray``` 

```--lasso_slurm_nodes```  number of nodes 

# Command example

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