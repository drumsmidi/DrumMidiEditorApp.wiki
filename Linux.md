# Tomcat

```Shell
# メモリの70%を設定
MEM_TOTAL_KB='cat /proc/meminfo | grep MemTotal | awk '{print $2}'
MEM_TOTAL='expr ${MEM_TOTAL_KB} / 1024'
HEEP_SIZE='expr ${MEM_TOTAL} \* 70 / 100'
CATALINA_OPTS=${CATALINA_OPTS} -Xms${HEEP_SIZE}m -Xmx${HEEP_SIZE}m -xx:MetaspaceSize=256m -xx:MaxMetaspaceSize=512m
```


# ファイル移行

## 別サーバーへのファイル移行

```SHELL
# 圧縮
find -L /path -type f -not \( -path '*.xml' \) -print0 | tar czvfhp data.tar.gzip -T - --null

# 解凍
cd /
tar xfvzk data.tar.gzip
```

> 空のディレクトリは移行されないので、ディレクトリの補完が必要

### tar オプション

| オプション | 説明 |
| --- | --- |
| c | アーカイブを作成 |
| z | gzip形式 |
| v | 処理中のファイル名を表示 |
| f | アーカイブファイル名指定 |
| h | なんでつけたんだっけ？ |
| p | パーミッションを保持 |
| x | アーカイブを展開 |
| k | 展開時に既存のファイルを上書きしない |
