# 開発プロジェクト指導
~/projects/baukis に移動、ゲストOSにログイン
```
> vagrant ssh
```

新規railsアプリケーションの作成
データベースはMySQLを仕様
テストはRSpecを使用 => Test::Unitは使わない
```
> rails new baukis -d mysql --skip-test-unit
```