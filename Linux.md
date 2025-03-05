# Linux

```SHELL
# 圧縮
find -L / -type f -not \( -path '*.xml' \) -print0 | tar czvfhp data.tar.gzip -T - --null

# 解凍
tar xfvzk data.tar.gzip

```