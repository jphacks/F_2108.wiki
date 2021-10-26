## 概要
OpenAPI 3.0に則って記述しています。gitで管理しています。（[ファイル](https://github.com/jphacks/F_2108/tree/feature/api-spec/doc/reference)）

## 確認
最新のAPI定義は以下から見ることができます。

https://jphacks.github.io/F_2108/reference/voice-tag-api.html

## 更新
redocを利用し、ymlファイルからhtmlファイルを生成しています。ローカルでは`yarn ge-doc`で生成できます。
PR毎にもGithub Actionsでビルドを行い、自動で生成ファイルをコミットします。mainにマージされると、Github Pagesで自動的に公開されます。

## モデルのイメージ

![image](https://user-images.githubusercontent.com/38308823/138602737-8d4a6706-c0ec-43de-91ff-1938ccff1af5.png)
