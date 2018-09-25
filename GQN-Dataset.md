## 各データセット状況
### jaco

### mazes

### rooms_free_camera_no_object_rotations
* pytorch化済みのものが`/share/dataset/GQN/`に

### rooms_free_camera_with_object_rotations

### rooms_ring_camera

### shepard_metzler_5_parts
* pytorch化済みのものが`/share/dataset/GQN/`に

### shepard_metzler_7_parts
* pytorch化済みのものが`/share/dataset/GQN/`に

## PyTorch化Tips
意外と詰まりどころがあるので、注意事項をまとめます。  
PyTorch化する用と学習回す用でコンテナを分けた方が色々とめんどくさい事が少なくていいと思います。
### 必要なもの
① [gqn_datasets_translator](https://github.com/l3robot/gqn_datasets_translator)
② [pyenv](https://github.com/pyenv/pyenv)
③ TensorFlow (__CPU版__)
④ PyTorch
⑤ gsutil
### 手順
1. pyenvでPython2.x.xと3.6.xをインストール
1. ①をcloneして、`pyenv local 2.x.x`
1. `pip install gsutil` (__gsutilはPython3系では動かないので注意__)
1. `gsutil -m cp -R gs://gqn-dataset/<dataset> .`
1. `pyenv local 3.6.x` (①はPython __3.6以上__ でしか動かない)
1. `pip install torch tensorflow` (× `tensorflow-gpu` __GPU版だと変換が遅くなります__)
1. `python convert2torch.py <dataset>`
1. コンテナをexitして、`docker cp <コンテナID>:/path/to/dataset/ /share/dataset/GQN`でshareにコピー