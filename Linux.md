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
find -L /path -type f -not \( -path '*.xml' \) -print0 | tar czvfhp data.tar.gzip --null -T -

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

# ファイル圧縮

```SHELL
# 前日、前月の日付取得
BEFORE_DATE_YYYYMMDD=${date +'%Y%m%d' --date '1 day ago')
BEFORE_DATE_YYYY_MM_DD=${date +'%Y-%m-%d' --date '1 day ago')
BEFORE_DATE_YYYYMM=${date -d "$(date +'%Y%m01') 1 month ago" +'%Y%m')
BEFORE_DATE_YYYY_MM=${date -d "$(date +'%Y%m01') 1 month ago" +'%Y-%m')

L_LOG_DIRPATH=/home/log
L_LOG_SEARCHTEXT=*${BEFORE_DATE_YYYY_MM}*
L_ARCHIVE_DIRPATH=/home/log/bk
L_ARCHIVE_FILENAME=aaa_$BEFORE_DATE_YYYYMM.tar.gz

cd $L_LOG_DIRPATH
pwd

if [ -f "${L_ARCHIVE_DIRPATH}/${L_ARCHIVE_FILENAME}" ]; then
  echo "圧縮ファイルが既に存在します"
  exit 0
fi

# 圧縮
if ! find . -maxdepth 1 -type f -name "${L_LOG_SEARCHTEXT}" -print0 | tar czvf ${L_ARCHIVE_DIRPATH}/${L_ARCHIVE_FILENAME} -C $L_LOG_DIRPATH --null -T -; then
  echo "圧縮ファイル作成失敗"
  exit 1
fi

# 圧縮元ファイル削除
for file in $(find . -maxdepth 1 -type f -name "${L_LOG_SEARCHTEXT}" -print0); do
  echo "ファイル削除=${file}"
  if ! rm -f $file; then
    echo "ファイル削除失敗"
    exit 2
  fi
done

# 圧縮ファイル権限変更
if ! chmod 766 $L_ARCHIVE_DIRPATH/$L_ARCHIVE_FILENAME; then
  echo "圧縮ファイル権限変更失敗"
  exit 3
fi
```