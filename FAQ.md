# FAQ[![To Japanese](https://github.com/yahoojapan/k2hr3_utils/wiki/images/en.png)](FAQ_jpn)

## devcluster

### Tell me the recommended environment for devcluster.

We have tested K2HR3 on CentOS, Debian, Fedora, Ubuntu. 

See the https://k2hr3.antpick.ax/setup.html page for the supported version of them and the other primarily dependent libraries.

### How can I see the most recent K2HR3 logs?

To see logs by Node.js apps, use **tail** command like the following.
```
$ sudo tail -f /home/k2hr3/node_modules/k2hr3-{app,api}/log/{access,error}.log
```

To see logs by other processes, use **journalctl** like the following.
```
$ sudo journalctl -u chmpx -u k2hdkc -u chmpx-slave -u k2hr3-osnl -f
```

