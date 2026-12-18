---
dataset_info:
  features:
  - name: image
    dtype: image
  - name: problem
    dtype: string
  - name: solution
    dtype: string
  splits:
  - name: train
    num_bytes: 20657709.613
    num_examples: 8031
  download_size: 58373944
  dataset_size: 20657709.613
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---


Processed from [Geo170K](https://huggingface.co/datasets/Luckyjhg/Geo170K), we filtered out the questions with the same (image, answer) pair.
