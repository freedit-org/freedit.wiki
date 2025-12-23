## rsync

``` bash
crontab -e
```

```
@daily /usr/bin/rsync -av --delete /home/freedit/data /path/to/back/daily
@weekly /usr/bin/rsync -av --delete /home/freedit/data /path/to/back/weekly
@monthly /usr/bin/rsync -av --delete /home/freedit/data /path/to/back/monthly
```