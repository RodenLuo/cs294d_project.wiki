Welcome to the cs294d_project wiki!


The number of parameters

# Transformer-XL
```
#params = 151107538
#non emb params = 41066400
```

# Transformer-XL-Parallel2
```
#params = 169947858
#non emb params = 59906720
```

# Transformer-XL-Parallel2_avg

Train on kw60647, `parallel2_avg-wt103-wt103`, [mem_transformer_parallel2](https://github.com/RodenLuo/cs294d_project/blob/367ebcb2aa74181932fa3b46cb76fa86b8eacafc/mem_transformer_parallel2.py#L442)
```
bash run_wt103_base_parallel2.sh train --work_dir parallel2_avg-wt103
python train_parallel2.py...



#params = 164568658
#non emb params = 54527520
```

