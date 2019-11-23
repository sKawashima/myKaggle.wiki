参考： [kaggle-api kaggleコマンドの使い方 - Qiita](https://qiita.com/uni-3/items/f1fdbeeddd08ca22c80f)

# 設定

RUN

```shell
pip install kaggle
```

以下をkaggle.jsonとして`~/.kaggle/`に配置

```kaggle.json
{"username":"skawashima","key":"e96a374ca061c9e9a379461ffa5644e3"}
```

RUN

```shell
chmod 600 ~/.kaggle/kaggle.json
```

# Usage

Download

```shell
kaggle competitions download -c コンペ名 -w
```

Upload

```shell
kaggle competitions submit -c コンペ名 -f 提出ファイル -m メッセージ
```