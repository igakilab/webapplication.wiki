jQueryは動的なHTMLページの操作を簡単にできるようにするものです。
JavaScriptのソースに$(セレクタ).メソッド()のように書くことで、HTMLページの操作を簡単にすることができます。
例えば、  

```
$("#TestArea").text("これはテストです");
```

と入力すると、HTMLボディのTestAreaのid名の付いた要素の文字列を"これはテストです"に置き換えることができます。
ちなみに、これをjQueryで書かないとすると以下のようになります。

```
var area = document.getElementById("TestArea");
area.innerHTML = "これはテストです";
```