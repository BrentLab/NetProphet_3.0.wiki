# Parameters

NetProphet can be ran in a SLURM environment. Refer to these SLURM parameters for NetProphet3 command:

```--flag_slurm``` "ON" to activate SLURM run.

```--mail_user ``` email address for monitoring SLURM run.

```--mail_type``` a string, such "FAIL", for when to send an email message.

```--p_out_dir_logs``` path for output director for log files .err and out. The files of -e and -o will be saved in this directory.

```--data``` a string for name of run chosen by the user. It correspond to -J parameter in SLURM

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
    --p_singularity_bindpath /your/home/dir/ \
    --flag_slurm ON \
    --mail_user xx@xx.edu \
    --mail_type FAIL \
    --p_out_dir_logs ${p_out_dir}log/ \
    --data zen

```