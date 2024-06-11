## Docker

ファイル構造

<img width="261" alt="スクリーンショット 2024-06-11 10 17 44" src="https://github.com/matsuoinstitute/chatbot-demo/assets/154578838/77bd8607-8365-4d4f-9943-b7628a4ebab8">


https://github.com/matsuoinstitute/chatbot-demo/assets/154578838/e3252252-fd3c-487c-94c7-d0420b09ed66



* devcontainer.json：Dockerの設計図で、ここでrequirements.txtに書いてあるライブラリをダウンロードする
* Dockerfike：同じくDockerの設計図で、ここでpythonのダウンロードする
* .vscode:setting.json：vscode上の設定をいじれるファイル、今回は省略
* hello.py：動作検証用のファイル、省略可
* requierements.txt：ここで書いたライブラリをコンテナ作成時、リビルドの時にインストールする。


***

## poetry

<img width="245" alt="スクリーンショット 2024-06-11 10 30 44" src="https://github.com/matsuoinstitute/chatbot-demo/assets/154578838/9569cea9-061f-4f0d-91d6-32a44dfbbad1">



https://github.com/matsuoinstitute/chatbot-demo/assets/154578838/711dbe9a-27db-4e36-bca9-0f1b4fa0945b




* devcontainer.json：Dockerの設計図で、ここでpoetryをダウンロードする
* Dockerfike：同じくDockerの設計図で、ここでpythonのダウンロードする
* .vscode:setting.json：vscode上の設定をいじれるファイル、今回は省略
* hello.py：動作検証用のファイル、省略可

* 構築後追加されるファイル
* pyproject.toml：Dockerのrequirements.txtのようなもの、ダウンロードされたライブラリは自動で書き込まれる

<img width="395" alt="スクリーンショット 2024-06-11 10 41 54" src="https://github.com/matsuoinstitute/chatbot-demo/assets/154578838/9f0d2917-efef-4223-b4f3-70efdf0ea513">

***

Git
* clone
* git clone URL：リモートリポジトリの内容をローカルにコピーするコマンド
> chatbot_demoのURL　https://github.com/matsuoinstitute/chatbot-demo.git

* branch + marge
> 以下の記事を参照してください
> > https://qiita.com/ryuji_i3/items/7dafb4cc00726d8ee0c3
