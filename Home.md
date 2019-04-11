# 目的

スマホ上で動作する、Neochi Solverコントロール用アプリ。eyeからの画像を表示したり、brainからの学習アルゴリズムを用いてeyeからの画像をもとに寝落ち検出のための機械学習をしたり、ir-transceiverと連携して赤外線リモコンの信号を学習したりする。Ionicでの作成を予定。

# 開発機能一覧

## 画面スケッチ
![sketch1](https://user-images.githubusercontent.com/12209444/55956776-b6ec3680-5c9f-11e9-93ba-f633ce6af7fb.png)
![sketch2](https://user-images.githubusercontent.com/12209444/55956851-e13df400-5c9f-11e9-9ff9-f8aee38a5831.png)
![sketch3](https://user-images.githubusercontent.com/12209444/55956891-f74bb480-5c9f-11e9-9aa8-411662b1f33b.png)
![sketch4](https://user-images.githubusercontent.com/12209444/55956907-ff0b5900-5c9f-11e9-8320-37552298b4e1.png)
![sketch5](https://user-images.githubusercontent.com/12209444/55956919-05013a00-5ca0-11e9-9a36-14d01da62a85.png)
![sketch6](https://user-images.githubusercontent.com/12209444/55956931-0a5e8480-5ca0-11e9-86f3-15ba4bc1fcd7.png)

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
