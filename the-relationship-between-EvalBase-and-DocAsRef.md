```mermaid
graph LR; 

subgraph Evalbase
   A(realsumm.py: loader and experiment script)
   B(evalbase.py: realsumm + dataset config)
end 

subgraph DocAsRef
   C(eval.py: run evalbase.realsumm.main using evalbase.datasets.realsumm)
   D(env.py)
   I(metrics)
   E(env_root.py)
   F(evalbase.datasets)
   G(evalbase.realsumm)
   H(corr_metrics)
end 

A-->D; 
C-->|import|D;
D-->|import|E;
E-->F;
E-->G;
E-->H;
D-->I;
B-->F;
B-->G;
``` 