# Parameters

```-b``` flag for BART run.

```--p_in_expr_target``` log2 fold-changes of expression levels of the target genes. A .tsv file, rows and columns are indexed by the target gene ids and sample ids  

```--p_in_expr_reg``` log2 fold-changes of expression levels of the regulators. A .tsv file, rows and columns are indexed by the regulator ids and sample ids.  

```--bart_ntree``` number of trees for BART (default 50)

```--bart_slurm_ntasks``` number of tasks for SLURM run. This parameter works only if ```flag_slurm``` is "ON".
 
```--p_out_dir``` path of the output directory for NetProphet results.

```--p_src_code``` path of the source code of NetProphet.

# Command
```
${p_src_code}np3 -l \
    --p_in_expr_target ${p_src_code}toy_example/zev_expr_500_100_indexed \
    --p_in_expr_reg ${p_src_code}toy_example/zev_expr_reg_50_100_indexed \
    --p_out_dir xxx
```