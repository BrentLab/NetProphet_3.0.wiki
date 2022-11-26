# Parameters

NetProphet can be ran within a singularity container. Refer to these singularity parameters for NetProphet3 command:

```--flag_singularity``` "ON" to activate a singularity run.

```--p_singularity_img``` path of the singularity container pulled from the sylab cloud as instructed in the README page.

```--p_singularity_bindpath``` path of your home directory of your local computer. This path will be bound to the singularity container, so it can locate files in your computer. This path will set the variable `SINGULARITY_BINDPATH`

# Command
```
p_wd=/scratch/mblab/dabid/proj_net/
p_src_code=${p_wd}code/NetProphet_3.0/
p_out_dir=${p_wd}code/NetProphet_3.0/toy_example/res/

${p_src_code}np3 -c \
    --p_in_binding_event ${p_src_code}toy_example/data_binding_reg_target.tsv \
    --l_in_name_net "lasso,de,bart,pwm" \
    --l_in_path_net "${p_out_dir}features/net_lasso.tsv,${p_src_code}toy_example/data_zev_de_shrunken_50_500_indexed,${p_out_dir}features/net_bart.tsv,${p_out_dir}features/net_pwm.tsv" \
    --flag_training ON-CV \
    --combine_cv_nbr_fold 10 \
    --p_out_dir ${p_out_dir}10cv/ \
    --flag_singularity ON \
    --p_singularity_img /path/singularity/image \
    --p_singularity_bindpath /your/home/dir/
```