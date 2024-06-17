## ハマったこと
```
try_files $uri $uri/ /index.php$query_string;
```
↓?を入れ忘れるとクエリパラメータが取得できなかった
```
try_files $uri $uri/ /index.php?$query_string;
```
