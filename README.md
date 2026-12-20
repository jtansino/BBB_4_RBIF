# BBB_4_RBIF
Can a ML model trained on SMILES accurately classify compounds as BBB-penetrant v non-penetrant?

Included in this repository is an environment.yml file, a google colab notebook, and data outputs from an implementation of that notebook. Below are the few lines needed to establish a conda environment through the .yml file and run the colab notebook. Outputs are also available through the colab notebook itself for visual reference.

link to colab notebook: https://colab.research.google.com/drive/1X_okMfi2owZLTgggzTZv69oQfMZl2mLk

Executing this pipeline:
`

%%bash

git clone https://github.com/jtansino/BBB_4_RBIF

cd BBB_4_RBIF

conda env create -f environment.yml

conda activate BBB_4_RBIF

jupyter notebook

`

A pop-up of Jupyter will commence. Click the checkbox next to BBB_4_RBIF.ipynb and OPEN

At the top menu bar, navigate to 'RUN' and & select 'Run All Cells' to execute. 

