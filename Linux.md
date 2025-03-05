# ファイル移行

## 別サーバーへのファイル移行

- 空のディレクトリは移行されないので、ディレクトリの補完が必要

```SHELL
# 圧縮
find -L /path -type f -not \( -path '*.xml' \) -print0 | tar czvfhp data.tar.gzip -T - --null

# 解凍
cd /
tar xfvzk data.tar.gzip
```
