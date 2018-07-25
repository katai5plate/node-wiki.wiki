# GitHubにローカルプロジェクトをアップロード
1. まずGitHubで空のリポジトリを作る
2. リモートブランチ未設定のプロジェクトディレクトリで以下を実行
```
git remote add origin https://github.com/<user-name>/<branch-name>.git
git push -u origin master
```