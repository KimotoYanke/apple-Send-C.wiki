
```apple-send.asc
apple Send C.
```

# 特徴
## SOV型
```svo.go
responce := human.Send(apple, ufo)
```

これの語順は、SVO型と呼ばれる言語に似ている。

```
A human sends apple to a UFO.
  human send  apple      ufo
```
「`human` `send` `apple` `ufo`」の順番で登場している。
しかし、日本語のようなSOV型言語とは違う。

```
人間が UFOに りんごを 送った
human ufo   apple  send
```
「`human` `ufo` `apple` `send`」の順番で登場している。
しかし、こちらの方がより効率的である。

データの流れと記述する流れを考えてみる。

```svo.go
// データの流れ <-     <-    <- 
responce := human.Send(apple, ufo)
// 記述する流れ ->     ->    ->
```
データは右から左に流れていくのに、記述する流れは左から右である。

そこで、このような感じで書けるのが良いのではないか

```sov.asc
human ufo apple Send > responce.
```

こうすれば、`responce`をログにするときも

```sov.asc
human ufo apple Send Print.
```
とすればOKである。

## 引数制限
Cをたまに使う程度のユーザーだと、fputsとfprintfにおけるFILE*引数の場所について迷ったことはないだろうか。

```file.c
FILE* f = fopen(filename, "w");
fputs("Hello, world!\n", f);
fprintf(f, "Hello, world %d!\n", 2);
```
しかし、順番に本質的意味はないことだ。なぜ、我々はこの無意味な情報を覚えなければならないのか。

aSCでは制限を追加する。
引数は、各型一つしか取れない。その代わり、どんな順番でも構わない。

```fn.asc
type ufo:

fn ufo: object: Send string:
  ufo "今から"+object.name+"送ります" SendMessage.
  ~
end
```

こう置かれた場合、UFO型とObject型に限定される。また、命名はその型名に強制される。

このような場合だと、例えば数学系のような二変数関数が問題となるが

```math.asc
fn double: double: Atan2 double:
  # 定義できない！
end

1 0 Atan2 Log # どっちがXでどっちがYかわからない！
```
型を割り当てることで解決する

```math.asc
type x: y: = double:

fn y: x: Atan2 double:
  y/x Atan > result.
end

y:1 x:0 Atan2 Log. # 90°
x:5 y:2 Atan2 Log.
# 数学的な背景を意識せずに「座標から角度を求める」ということもできる
```

`x:1`の瞬間に、`int`である`1`は`y`にキャストされる(もし不可能であればコンパイラが警告する)。そして`Atan2`に渡されることで、Pythonのようなキーワード式引数を処理できる。

またタプルは、次のような方法で型分解が可能。



## 型追記


# 構文

## 定義文
定義する文。限定的にVSOである。

### `var`
```
var i:int
```

`int`型の`i`を定義する

### `fn`
```
fn :string :fn[any,any] It :bool
end
```

## 終了関数

### `C`
```
C.
```
```
1 C. # end with 1
```

## 変数および型

### 命名規則
型の命名規則は変数と同じとするが、絶対最後に`:`がつく。
```
x:
y:
int:
```

### 無指定変数
唐突に`int`とか呼び出すと、無指定変数となり、基本値が自動代入される。エディタやIDEは、無指定変数か否かの判定を提供しなければならない。
ちなみに`t Def`で基本値を示す。(例: `int Def`)

|型|基本値|
--|----:|
|`int`        |                  `0`|
|`double`     |                `0.0`|
|`array<t>[n]`|        `[t Def * n]`|
|`struct{...}`|`struct { t Def ...}`|
|`*t`         |               `NULL`|

