# P4Mergeを使って画像比較をしよう

## P4Mergeのダウンロード
[P4Merge公式](https://www.perforce.com/ja/zhipin/helix-core-apps/merge-diff-tool-p4merge) へ行き、Download

Windows/Mac/Linux版(さらに32bit/64bitも)あるので自分の環境にあったものをDownloadしてください。
書いた人がWindows(64bit)でやったので以下はWindowsの手順です。
Macでの手順は [こちらのBlog](https://blog.stedplay.com/how-to-use-sourcetree-with-p4merge/) とか参考にしてください。

## P4Mergeのインストール

ダウンロードしたp4vinst64.exeを実行する

今回はP4Mergeだけあればいいので、他のものはチェックを外す。
インストール先はお好みで変更する。

![P4Merge install](https://i.gyazo.com/bdaeddbff5444d379111d92bceee6414.png)

インストールが終わったら、SourceTreeの画面で「ツール」→「オプション」を開き、「Diff」タブを選択する。
外部 Diffツールのところで P4Mergeを選択する。

![Diff設定画面](https://i.gyazo.com/6049ad49ee4a9a3f9642d3d8f5035a7e.png)

以上で設定完了です。

SourceTreeの画面上側にあるツリーから画像の更新が含まれるコミットを選択後、
画面下側に出てくる画像名を選択してからCtrl+Dすると、P4Mergeによるdiff画面が表示されます。

![画像を選択](https://i.gyazo.com/fc76435a610ff82d76f93f7ba60044c1.png)

Ctrl + D実行時

![P4Merge画面](https://i.gyazo.com/a95fe5c81c6478dea3a2594ecd1af942.png)