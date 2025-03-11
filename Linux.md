# 基礎的なこと

## CRON

```SHELL
# cron設定編集
crontab -u [設定名] -e

# cron設定確認
crontab -u [設定名] -l
```

# Tomcat

## 起動設定

```Shell
# メモリの70%を設定
MEM_TOTAL_KB='cat /proc/meminfo | grep MemTotal | awk '{print $2}'
MEM_TOTAL='expr ${MEM_TOTAL_KB} / 1024'
HEEP_SIZE='expr ${MEM_TOTAL} \* 70 / 100'
CATALINA_OPTS=${CATALINA_OPTS} -Xms${HEEP_SIZE}m -Xmx${HEEP_SIZE}m -xx:MetaspaceSize=256m -xx:MaxMetaspaceSize=512m
```

## ログローテーション

```SHELL
# /etc/logrotate.d/tomcat
/opt/tomcat/logs/catalina.out
{
    daily                      # 1日1回ローテーションを実行
    notifempty                 # ログファイルが空の場合、ローテーションしない
    rotate 10                  # 世代数
    missingok                  # 指定のログファイルが存在していなくてもエラーを出さない
    create 0644 [user] [group] # ログファイルの権限
}

# ローテーション即時実行
logrotate -f /etc/logrotate.d/tomcat

# ローテーションが実行されるタイミング確認
ls /etc/cron*
cat /etc/anacrontab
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


## ディレクトリ移行

```SHELL
# ディレクトリ一覧
find -L /path -type d | xargs ls -la

mkdir [path]
chown [user]:[group] [path]
chmod 777 [path]
```

## ショートカット移行

```SHELL
# ディレクトリ一覧
find -L /path -type l | xargs ls -la

ln -s [ショートカット先パス] [ショートカットパス]
```

