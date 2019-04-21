# 目的

スマホ上で動作する、Neochi Solverコントロール用アプリ。eyeからの画像を表示したり、brainからの学習アルゴリズムを用いてeyeからの画像をもとに寝落ち検出のための機械学習をしたり、ir-transceiverと連携して赤外線リモコンの信号を学習したりする。Ionicでの作成を予定。

# 開発機能一覧

## 画面スケッチ
![sketch1](https://user-images.githubusercontent.com/12209444/56470882-a3eb1a80-6486-11e9-8ff7-66058389e64c.png)
![sketch2](https://user-images.githubusercontent.com/12209444/56470883-a6e60b00-6486-11e9-9a4a-33499fdff29c.png)
![sketch3](https://user-images.githubusercontent.com/12209444/56470885-a9486500-6486-11e9-87fb-d8f8bc4353f9.png)
![sketch4](https://user-images.githubusercontent.com/12209444/56470887-ac435580-6486-11e9-95fa-eeb2e1a4adef.png)
![sketch5](https://user-images.githubusercontent.com/12209444/56470891-aea5af80-6486-11e9-93dd-2e674775c1e5.png)
![sketch6](https://user-images.githubusercontent.com/12209444/56470892-b1080980-6486-11e9-8da9-cf5de1530d1e.png)

## ホームタブ
* Redis上のeyeからの画像を表示する
* brainが格納した、Redis上の、人がいる確率、動いている確率、寝ている確率をグラフ表示する
* brain-trained-model-uploaderに対してアップロードした学習結果の有無をRedis上で確認して表示する
* Redis上のリモコン信号の有無を表示する
* Redis上のアクションの有無を表示する


## 検出タブ
* スマホ上のデータセット一覧を表示する
* スマホ上に新規データセット作成する
* スマホ上のデータセットの内容ををタグでフィルタリングして、タグと時刻でソートして表示する
* スマホ上の1つのデータセットを削除する
* スマホ上の1つのデータセットの名前を変更する
* スマホ上の1つのデータセットの1データのタグを変更する
* スマホ上のデータセットにデータ(画像、作成日時、タグ、学習に使われたか否か、の組)を追加する
* スマホ上の1つのデータセットの任意のデータを削除する
* cordova-plugin-ml経由で指定のデータセットを用いて学習する<br>
  学習結果をbrain-trained-model-uploaderに対してアップロードする<br>
  学習が完了したら学習に使ったデータの学習に使われたか否かを更新する

## リモコンタブ
* Redis上のリモコン信号の一覧を表示する
* Redis上の、ラズパイ上のファイルとしてのリモコン信号の有無、記録日時を表示する
* Redis上のリモコン信号の名前を編集する
* Redis経由でir-transceiverにRedis上とラズパイ上にファイルとしてある、リモコン信号を削除させる
* Redis経由でir-transceiverにRedis上とラズパイ上のファイルとして、リモコン信号を記録する(上書きもあり)


## アクションタブ
* Redis上のアクションの一覧を表示する
* Redis上のアクションの内容を表示する
* Redis上のアクションの内容を編集する
* Redis上のアクションの要素の一覧を表示する
