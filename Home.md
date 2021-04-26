Welcome to the cs294d_project wiki!


The number of parameters

# Transformer-XL
```
# base
#params = 151107538
#non emb params = 41066400

# large
#params = 285170506
#non emb params = 245532672
```



# Transformer-XL-Parallel2
```
#params = 169947858
#non emb params = 59906720
```

# Transformer-XL-Parallel2_avg

Train on kw60647, `parallel2_avg-wt103-wt103/20210421-204232`, [mem_transformer_parallel2](https://github.com/RodenLuo/cs294d_project/blob/367ebcb2aa74181932fa3b46cb76fa86b8eacafc/mem_transformer_parallel2.py#L442)
```
bash run_wt103_base_parallel2.sh train --work_dir parallel2_avg-wt103
python train_parallel2.py...



#params = 164568658
#non emb params = 54527520
```

# Transformer-XL-ParallelM_dev_avg

Train on kw60647, `parallelM_dev_avg-wt103/20210423-103320`, [mem_transformer_parallel_M_dev](https://github.com/RodenLuo/cs294d_project/blob/367ebcb2aa74181932fa3b46cb76fa86b8eacafc/mem_transformer_parallel_M_dev.py#L524)
```
bash run_wt103_baseM_dev.sh train --work_dir parallelM_dev_avg
 python train_parallelM_dev.py ...

#params = 183422098
#non emb params = 73380960
```

# One M
```
#params = 169960978
#non emb params = 59919840
```