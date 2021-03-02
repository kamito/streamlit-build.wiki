## 概要

[Streamlit](https://www.streamlit.io/) という Python でグラフなどを含んだフロントエンドのアプリケーションを構築できるフレームワークである.
この Streamlit で構築したアプリケーションを [Cloud Run](https://cloud.google.com/run?hl=ja) 上で起動して閲覧できるようにする.

## インストール

アプリケーションを構築するためにディレクトリを作成しその中に `requirements.txt` を作成する.

通常であれば `streamlit` を記述するだけでよいが, Cloud run で動かすと `/healthz` というパスが Google 系のサービスではサービスのヘルスチェックURLとして予約されているようで, この URL にアクセスすると `404` エラーが発生してしまう.
そのため, ヘルスチェックのエンドポイントを変更したパッケージをビルドしたものを利用する.
そのパッケージを `requirements.txt` に記載する.'
その他に必要なパッケージがあればそちらも記載する.

```
### streamlit
https://github.com/kamito/streamlit-build/releases/download/0.76.0.dev20210301-healthz/streamlit-0.76.0-py2.py3-none-any.whl
```

```sh
$ pip install -r requirements.txt
```

via: https://github.com/kamito/streamlit-build

## サンプルコード

以下のような簡単なサンプルを記述する.

```python
#!/usr/bin/env python

 import streamlit as st

 st.title("Hello Streamlit!!")
 st.subheader("This is calculator")

 a = st.slider("a: ", 0, 10, 5, 1)
 b = st.slider("b: ", 0, 10, 5, 1)

 v = a * b
 st.write(f"{a} x {b} = {v}")
```

これをローカルPCで動かして確認する.

```sh
$ streamlit --help
Usage: streamlit [OPTIONS] COMMAND [ARGS]...

  Try out a demo with:

      $ streamlit hello

  Or use the line below to run your own script:

      $ streamlit run your_script.py

Options:
  --log_level [error|warning|info|debug]
  --version                       Show the version and exit.
  --help                          Show this message and exit.

Commands:
  activate  Activate Streamlit by entering your email.
  cache     Manage the Streamlit cache.
  config    Manage Streamlit's config settings.
  docs      Show help in browser.
  hello     Runs the Hello World script.
  help      Print this help message.
  run       Run a Python script, piping stderr to Streamlit.
  version   Print Streamlit's version number.
$ streamlit run --server.port=8888 --server.address=0.0.0.0 ./app.py

  You can now view your Streamlit app in your browser.

  URL: http://0.0.0.0:8888

```

`server.port` と `server.address` は任意の設定を行う.

ブラウザで確認する.

<img width="1521" alt="Screen Shot 2021-03-02 at 11 38 36" src="https://user-images.githubusercontent.com/34214/109590433-509c8580-7b4f-11eb-9558-ae1f11240002.png">


## Docker イメージのビルド

```Dockerfile
FROM python:3
 USER root

 RUN apt-get update
 RUN pip install --upgrade pip
 RUN pip install --upgrade setuptools

 RUN mkdir /app

 COPY lib/ /app/lib/
 RUN ls -la /app/lib
 COPY requirements.txt /app/
 RUN pip install --requirement /app/requirements.txt


 WORKDIR /app/
 COPY app.py /app/

 CMD ["streamlit", "run", "--server.address=0.0.0.0", "--server.port=8080", "/app/app.py"]
```

(あくまでサンプルなので Dockerfile はもっといい書き方がありそう.

ビルドする.
このときのGCPサービスIDは自身で利用しているサービスIDを利用してください.

```sh
$ docker build -t gcr.io/gcp-project-id/streamklit-example-001:0.0.1
```

push する.

```sh
$ docker push gcr.io/gcp-project-id/streamklit-example-001:0.0.1
```

## Cloud run へのデプロイ

Docker イメージをビルドして push までしたらそのイメージを Cloud run にデプロイする.

```sh
$ gcloud run deploy streamlit-example --image gcr.io/gcp-project-id/streamklit-example-001:0.0.1 --platform managed --project gcp-project-id --region us-central1
```

デプロイ完了したら表示された URL にアクセスして確認する.