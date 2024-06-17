## OPcacheとは
キャッシュ機構

php.iniに `opcache.enable_cli=1` を書くと有効化されてしまい、ソースコードの変更の反映にタイムラグが発生する。
開発環境では、OPcacheは無効化するのがよさそう。