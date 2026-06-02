# Q30 System App Uninstall Magisk Module

中国製Q30ヘッドユニットから不要なアプリを削除しパフォーマンスを向上させます

> [!WARNING]
> BluetoothやFM、Carplay等に関する独自パッケージも同時に削除するため、一部機能が使えなくなる可能性があります

## 仕様

| ディレクトリ         | 動作モード |
| -------------------- | ---------- |
| /system/app/         | Remove     |
| /system/priv-app     | Remove     |
| system_ext/app       | Bind Null  |
| /system_ext/priv-app | Bind Null  |
| /vendor/app          | Bind Null  |
| /product/app         | Bind Null  |
| /product/priv-app    | Bind Null  |
| /system_ext/overlay  | Bind Null  |

### Remove

MagiskのREMOVEを使用してパッケージが削除されます

### Bind Null

/dev/nullを対象のパッケージにbindしてパッケージを無効化します
REMOVEだと正常に動作しないパッケージに使用します
