# **cwAPI**
* 使用するには **json.lua** が必要

## <b>cwAPI.util.log(msg)</b>
### *Parameter*
* `string` *msg* :
    * チャット欄に出力したい文字列

### *Return*
* (none)

### *Description*
* `CHAT_SYSTEM`のラッパー関数
* `CHAT_SYSTEM`と使い方は同じだが、`CHAT_SYSTEM`より多少安全
* 以下のように使うと楽
```lua
local log = cwAPI.util.log;

...

log("debug message.");
```

## <b>cwAPI.json.load(folder, filename, ignoreError)</b>
### *Parameter*
* `string` *folder* : 
    * 対象フォルダ名
* `string` *filename* : 
    * 対象ファイル名(拡張子除く)
    * nilの場合 *folder* と同じ文字列が使用される
* `boolean` *ignoreError* : 
    * エラー無視フラグ
    * **false**を指定するとファイル操作失敗時にエラーメッセージを画面に表示する
    * 通常は**true**で問題ないと思うよ

### *Return*
* `table` : 
    * json形式文字列を**table型**に変換したもの

### *Description*
* 指定されたjsonファイルをロードする
* 戻り値に対するエラーチェック機構はあった方がいいかも

## <b>cwAPI.json.save(object, folder, filename, simple)</b>
### *Parameter*
* `table` *object* : 
    * jsonに保存したい情報
* `string` *folder* : 
    * 対象フォルダ名
* `string` *filename* : 
    * 対象ファイル名(拡張子除く)
    * nilの場合 *folder* と同じ文字列が使用される
* `???` *simple*: (未使用)

### *Return*
* `string` : 
    * json形式文字列

### *Description*
* *object* の中身をjsonファイルに上書き保存する
* jsonファイルが存在しない場合は作成してくれる
    * ディレクトリは作成してくれないので注意
* 戻り値は普段は使わない
