# Web 上で Dump する
Web上で変数の中身を出力する手順です。


## 準備
### 1. cs-sdx を対象アプリケーションの参照に追加します

### 2.Web.config への追記
対象アプリケーションの Web.config に以下の設定を追加します。
```
<system.web>
  <httpModules>
    <add name="DebugHttp" type="Sdx.Web.HttpModule" />
  </httpModules>
</system.web>
```
`<system.web>` や `<httpModules>` が既にある場合はその中に追加します。

### 3.cookie の追加
sdx_debug_mode = 1 を cookie に追加します。
Debug をよく使う場合は cookie に有効期限を設定しておくといいです。

ブラウザのコンソールを開いて、以下のコードを実行します。
```JS
//2020年6月いっぱいを有効期限にしたい場合の例
document.cookie='sdx_debug_mode=1; expires='+new Date(2017, 6).toUTCString();
```

これで準備は完了です。


## 変数の中身を出力する
`Sdx.Context.Current.Debug.Log()` の引数に出力したい変数を渡して実行します。
```C#
//出力したい変数
var dic = new Dictionary<string, string>() { { "foo", "bar" } };

//出力させる
Sdx.Context.Current.Debug.Log(dic);
```

Webページの最下部に以下のような出力が行われます。
```
[0.00000000/12.33980599 sec] Debug test now.
System.Collections.Generic.Dictionary`2(1)
foo : String(3) bar
```


# Tips
## ファイルに Dump する
Webページ上には表示させたくない、という場合にはDumpの内容をファイルに出力することも可能です。
```C#
//出力したい変数
var str = "ブラウザに表示されたら困る文字列";

//任意のパスに出力結果のファイルが生成されます
Sdx.Diagnostics.Debug.DumpToFile(str, "/path/to/project/test.txt");
```
#### ※注意
ソリューション外など IIS でアクセス権限を設定していないディレクトリにファイル出力しようとすると例外になるのでご注意ください。
