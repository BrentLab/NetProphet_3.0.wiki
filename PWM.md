# Parameters

```--p_in_net_bart``` path of the input network for PWM component.

```--p_in_promoter``` path of the fasta file for promoter sequences.

```--p_out_dir``` path of the output directory for NetProphet results.

```--p_src_code``` path of the source code of NetProphet.

# Command

```
${p_src_code}np3 -m \
    --p_in_net_bart ${}output/ \
    --p_in_promoter ${p_src_code}toy_example/promoter.scer.fasta \
    --p_out_dir ${p_src_code}toy_example/output/ \
    --flag_singularity "ON" \
    --p_singularity_img ${p_singularity_img} \
    --p_singularity_bindpath ${p_singularity_bindpath}
```