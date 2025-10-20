# Trainee業務体験課題　株価予測

## 1.概要
- NTT株の過去の株価データを用いて、翌日の終値を予測するディープラーニングモデル(LSTM)を構築したものである。

## 2.構築環境とデータ、実行方法
- 実行環境：Google Colab(Python 3.10)
- 使用ライブラリ：pandas,numpy,matplotlib,acikit-learn,,datetime
- フレームワーク：Tensorflow/Keras
- 実行方法：Google Colabでノートブックを開き、上から順にセルを実行。
- データ：NTT株、stock_price_xslxファイル

## 3.特徴
- NTTの過去の株価データから翌日の終値を予測するために、特徴量としてボリンジャーバンド、予測モデルとしてLSTMを用いている。モデルの評価指標としてRMSE,R^2を用いており、その値から改善策として入力系列の変化やテクニカル指標としてRSIの追加を行っている。
