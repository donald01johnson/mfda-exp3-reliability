# MFDA Experiment 3: Reliability Distributions for Engine Life
Dataset: NASA C-MAPSS FD001 (NASA PCoE). Companion to Experiments 4 and 8.
## Setup
python3 -m venv rel_env && source rel_env/bin/activate
python -m pip install -r requirements.txt
Place train_FD001.txt, test_FD001.txt, RUL_FD001.txt in data/raw/
## Run
python -m notebook -> notebooks/exp3_reliability.ipynb -> Restart & Run All
## Outputs
figures/fig01-fig30, data/processed/*.csv
Tested: Ubuntu 24.04, Python 3.12, numpy 2.5.5, pandas 3.1.1, scipy 1.18.1, matplotlib 3.11.2
