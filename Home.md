# TURIPについて

TURIP(Tottori university Universal Robot Interface Protocol)は、電子モジュールをより簡単に組み合わせることを可能とする、オープンなプロトコルです。

# ライブラリの構成

現在、[Arduino用のライブラリ](https://github.com/turippj/TURIPlibrariesForArduino)を公開しています。
また、ライブラリはAtmel ATMEGA328のみに対応しています。

ライブラリは大きく分けて、

* TURIPclient
* TURIPserver

の二つがあります。TURIPserverはセンサーやアクチュエータを有するモジュール等に、TURIPclientは制御ボード等に用います。
そして、利用する通信方法に応じて、TURIPonSPIserver、TURIPonSPIclientなどを同時に利用します。

