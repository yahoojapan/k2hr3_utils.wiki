# FAQ[![To English](../wiki/images/jp.png)](FAQ)

## devcluster

### K2HR3の動作環境を教えてください。

CentOS, Debian, Fedora, Ubuntu上で動作確認済みです。　

その他主要な依存パッケージのバージョンなどの詳細は、 https://k2hr3.antpick.ax/setup.html をご確認ください。

### K2HR3の最新のログを確認したいのですが。

Node.jsのログは、モジュールのホームディレクトリ配下のlogディレクトリの下に出力されます。
```
$ sudo tail -f /home/k2hr3/node_modules/k2hr3-{app,api}/log/{access,error}.log
```

Node.js以外のログは、標準エラーに出力されます。journalctlコマンドで確認できます。
```
$ sudo journalctl -u chmpx -u k2hdkc -u chmpx-slave -u k2hr3-osnl -f
```

