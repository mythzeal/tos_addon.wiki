# cwAPI
* 使用するにはjson.luaが必要

## <b>cwAPI.json.load(folder, filename, ignoreError)</b>
### *parameter*
* `string` *folder* : 
    * 対象フォルダ名
* `string` *filename* : 
    * 対象ファイル名(拡張子除く)
    * nilの場合`folder`と同じ文字列が使用される
* `boolean` *ignoreError* : 
    * エラー無視フラグ
    * **false**を指定するとファイル操作失敗時にエラーメッセージを画面に表示する
    * 通常は**true**で問題ないと思うよ

### *return*
* `table` : 
    * json形式文字列をtable型に変換したもの

### *description*
* 指定されたjsonファイルをロードする
* 戻り値に対するエラーチェック機構はあった方がいいかも

