# 環境構築

## VirtualBoxとVagrantで仮想マシン上にRailsの開発環境を整える

RailsでVirtualBoxを使うことでproductionと同じ環境を整える。  
GemパッケージはOSの違いで微妙に振る舞いが異なったり、不具合が出たりするらしい。
Vagrantとは仮想マシンの管理ツール
VagrantはVagrantfileという設定ファイルに沿って仮想マシンを作成したりしてくれる。

## 新規アプリケーションの作成
```
> mkdir xyz
> cd xzy
> vagrant init
> vagrant up
> vagrant ssh
> rails new xyz
> cp -rT xyz /vagrant
> rm -rf xyz
```


