

### 1. 【初回】新しい作品フォルダをGitHubに繋ぐ

（新しいフォルダを作り、原稿ファイルを保存した状態から）

1. **[Windows]** 新フォルダを作り、原稿ファイルを保存する。
2. **[GitHub]** ブラウザで [New repository] を作成。名前は半角英数字（例：`new-work`）。
3. **[GitHub]** 表示された **URLをコピー**。
4. **[Git Bash]** `cd` でそのフォルダへ移動。
5. **[Git Bash]** `git init`
6. **[Git Bash]** `git add .`
7. **[Git Bash]** `git commit -m "執筆開始"`
8. **[Git Bash]** `git remote add origin [URLを貼り付け]`
9. **[Git Bash]** `git push -u origin main`

------

### 2. 【2回目以降】執筆を終えてバックアップする

（原稿を書き足し、上書き保存した後のルーティン）

1. **[Git Bash]** 作品フォルダへ移動： `cd [フォルダパス]`
2. **[Git Bash]** `git add .`
3. **[Git Bash]** `git commit -m "今日の作業内容"`
4. **[Git Bash]** `git push`

------

### 3. 【共有】別のPCで続きを書く

**【A. そのPCで初めて作業する場合】**

1. **[Git Bash]** 親フォルダへ移動。
2. **[Git Bash]** `git clone [GitHubのURL]`

**【B. 2回目以降、書き始める直前に】**

1. **[Git Bash]** `git pull`



