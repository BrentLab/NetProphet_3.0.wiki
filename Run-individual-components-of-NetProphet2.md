NetProphet3.0 has four main components LASSO, BART, PWM, and combination components. All these four can run independently if input is provided.
# Parameters Options
## LASSO & BART
These two components run with `-l` and `-b` arguments for LASSO and BART respectively.

```--p_in_expr_target``` path for expression matrix for target genes, rows are for target genes and columns are samples ids. This file should be indexed and tab separated.

```--p_in_expr_reg``` path for expression matrix for regulators (TFs), rows are for regulators and columns are for sample ids. This file should be indexed and tab separated

## PWM
This component runs with `-m` argument.
```--p_in_net_bart``` path of file for bart network or any other network of your choice. This network will be used to rank edges.

```--p_in_promoter``` path of fasta file for promoter sequences

```--nbr_job``` number of threads that will be run in parallel 

## Combination component
This component runs with `-c` argument

```--l_in_name_net``` a string of intermediate network names separated by comma, space is not allowed. Eg. "lasso,de,bart"

```--l_in_path_net``` a string of intermediate network paths separated by comma, space is not allowed too.

```--p_in_binding_event``` path of file for binding event, it consists of two columns | REGULATORS| TARGETS| and only indexed by header

```--ml_algorithm``` default "XGBOOST-OPTIMIZE" to run XGboost with 5-fold of CV for parameter tuning

```--flag_training``` "ON-CV", "ON-SUB", and "OFF". Check this page for more information

# Example
${p_src_code}np3 -l -b -m -c