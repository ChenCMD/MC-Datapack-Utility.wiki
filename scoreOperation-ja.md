# 式をScore Operationに変換する

入力された式を `scoreboard players operation ...` で表される式に変換する機能.  
デフォルトのショートカットは `Shift + Alt + D` → `Shift + Alt + S` である.

## 変換を行う

### 1. 式の入力

ここで記述する式は[後述する規則](http://github.com/ChenCMD/MC-Datapack-Utility/wiki/scoreOperation-ja#%E6%B3%A8%E6%84%8F%E3%81%99%E3%81%B9%E3%81%8D%E3%81%93%E3%81%A8)に則らなければならない.

設定の `mcdutil.scoreOperation.forceInputType` によって手順が変化する.
* **`Default`**(デフォルト)  
  範囲選択されている場合は `Always Selection` ,  
  されていない場合は `Always InputBox` としての処理が行れる.
* **`Always Selection`**  
  選択範囲を入力された式として, その式について変換を行う.
* **`Always InputBox`**  
  入力ウィンドウがポップアップされ, 式を入力するとその式ついて変換が行われる.

### 2. 変数の _objective_ を決定する

式の中に変数となる文字が含まれている場合は, 設定の `mcdutil.scoreOperation.isAlwaysSpecifyObject` が
* `true` なら  
  その文字ごとに _objective_ を入力ウィンドウに入力し, 変換が行われる.
* `false` なら  
  `mcdutil.scoreOperation.objective` で設定されているもの(デフォルトは `_` )が _objective_ として変換が行われる.

### 3. 文字数の制限などに関して微調整する(任意)

どこをどう修正するかは、 [DHP](http://marketplace.visualstudio.com/items?itemName=spgoding.datapack-language-server) などの _linter_ と, **あなたのセンス** に従うこと.  

.

**見事, これで変換は終了！**

## 演算子

式を構成する演算について, デフォルトで設定されている演算を記す.

|演算子|効果                    |
|:------:|:----------------------:|
|`=`     |右辺を左辺へ代入をする  |
|`+`     |加算をする              |
|`-`     |減算をする              |
|`*`     |乗算をする              |
|`/`     |除算をする              |
|`%`     |余りを求める            |
|`( , )` |ペアで, 優先度を調整する|
|`if(, )`|ペアで, 分岐を行う      |

例えば, `a = 1` や `x = ( a + 2 ) * 3` などの書き方をする.

### `if( 条件式 , then , else )`

これは特殊な関数なので, あまり他のものに使うための参考にはならない.  
`条件式` を構成できるのは, 以下の演算子と数字や文字.

|演算子|効果                             |
|:----:|:-------------------------------:|
|`&&`  |`AND` の役割                     |
|`||`  |`OR` の役割                      |
|`<`   |左辺 `<` 右辺なら `true`         |
|`<=`  |左辺 `<=` 右辺なら `true`        |
|`==`  |左辺が右辺と等しいなら `true`    |
|`!=`  |左辺が右辺と等しくないなら `true`|
|`>=`  |左辺 `>=` 右辺なら `true`        |
|`>`   |左辺 `>` 右辺なら `true`         |

また, `条件式` が `true` の場合に行う事を `then` へ, `false` の場合に行う事を `else` に書く.  
例えば, `a = if( a > 1 , a , 1 )` や `x = if( a > 1 && b == 2 , a * b , a + b )` と書ける.

### 注意すべきこと

`if(, )` の `if(` のように識別しなければならない場合を除いて, 意識している以上に半角スペースを入力しないといけない.  
`x=(a+1)*3` などは無効になってしまう.

### 新しい演算子の追加

デフォルトの状態で物足りなくなったら, 演算子も関数も自分で作ることができる.  
1. ショートカット `Ctrl + ,` から設定画面を開く.
2. _MC Datapack Utility_ の項目の `Mcdutil > Score Operation: Custom Operate` にある `settings.json で編集` から _settings.json_ を開く.

```json
{
  (...) <- 他の設定
  "mcdutil.scoreOperation.customOperate": [
    {
      "identifier": "add(",
      "order": 18,
      "type": "fn",
      "arity": 2,
      "assocLow": "L",
      "destination": {
        "args": [
          "a",
          "b"
        ],
        "namely": "a + b"
      }
    }
  ]
  (...) <- 他の設定
}
```

このように書いてみたとすると, `a = add( 1 , 2 )` と入力しても, 代わりに `a = 1 + 2` とみなされて変換される.  

|_property_          |説明                                                  |
|:------------------:|:----------------------------------------------------:|
|`identifier`        |識別を行う                                            |
|`order`             |実行される優先度. [ここ](http://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Operators/Operator_Precedence)を加味すること.|
|`type`              |`"fn"` を指定すること.                                |
|`arity`             |引数の数を指定すること.                               |
|`assocLow`          |左結合なら`"L"`を, 右結合なら`"R"`を.                 |
|`destination.args`  |`destination.namely` で使う変数を引数として定義する.  |
|`destination.namely`|`destination.args` の引数を用いて代わりとなる式を書く.|

#### 再帰的に呼び出しを行うと処理が終わらなくなってしまうので注意すること

## 設定項目
|項目                                          |デフォルト |
|:--------------------------------------------:|:---------:|
|`mcdutil.scoreOperation.prefix`               |`$MCDUtil_`|
|`mcdutil.scoreOperation.objective`            |`_`        |
|`mcdutil.scoreOperation.temp`                 |`Temp_`    |
|`mcdutil.scoreOperation.forceInputType`       |`Default`  |
|`mcdutil.scoreOperation.isAlwaysSpecifyObject`|`true`     |
|`mcdutil.scoreOperation.valueScale`           |`1`        |

## おわりに
分からないことがあれば, [作者TwitterにDM](http://twitter.com/messages/compose?recipient_id=1177985970009858048)を下さい.  
もしくは共同開発者であるChen氏へご連絡下さい.