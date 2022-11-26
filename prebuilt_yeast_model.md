NetProphet can combine intermediate networks using a pre-built model with yeast data: 1) TFKO (kem) and 2) ZEV data. Intermediate networks have to be in this order: LASSO, DE, BART, and PWM. We have four pre-built model in this distribution located in the directory `models`: two constructed with the TFKO dataset and the other two with ZEV dataset; for each of the dataset, we have two models one constructed with LASSO, DE, BART networks and the other with LASSO, DE, BART, PWM.

```-c``` for running the combination module.

```--flag_training``` `OFF` for running cross validation predictions.

```--l_in_name_net``` a string of names of the intermediate networks separated by comma.

```--l_in_path_net```a string of paths of the intermediate networks separated by comma.

```--p_out_dir``` path for output director, prediction and intermediate results will be save here.

- These parameters are effective only if SLURM is used, `flag_slurm ON`:

    ```combine_slurm_mem``` memory allocated, it corresponds to the `--mem` parameter in SLURM (default 20G).
```
p_wd=/scratch/mblab/dabid/proj_net/
p_src_code=${p_wd}code/NetProphet_3.0/
p_out_dir=${p_wd}code/NetProphet_3.0/toy_example/res/

${p_src_code}np3 -c \
    --l_in_name_net "lasso,de,bart,pwm" \
    --l_in_path_net "${p_out_dir}features/net_lasso.tsv,${p_src_code}toy_example/data_zev_de_shrunken_50_500_indexed,${p_out_dir}features/net_bart.tsv,${p_out_dir}features/net_pwm.tsv" \
    --flag_training OFF \
    --p_out_dir ${p_out_dir}pre_built_model/ \
    --flag_singularity ON \
    --p_singularity_img /path/singularity/image \
    --p_singularity_bindpath /your/home/dir/ \
    --flag_slurm ON \
    --mail_user xx@xx.edu \
    --mail_type FAIL \
    --p_out_dir_logs ${p_out_dir}log/ \
    --data zen \
    --combine_slurm_mem 10G

```