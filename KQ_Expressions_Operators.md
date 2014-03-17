# フィルタクエリの演算子について
フィルタクエリの演算子はその多くがBooleanを返します。この場合、フィルタの直下に置くことができます。  
しかし、それ以外を返す演算子を利用する場合、他の演算子と組み合わせてBooleanを返すようにしなければなりません。  
フィルタクエリの型については[[フィルタクエリについて|KQ_Expressions]]をご覧ください。

また、フィルタ演算には括弧 `()`が利用可能です。括弧で囲った部分は先に評価されます。

## みかた

演算子の型テーブルは以下のように表記されます。(例: contains の場合)

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td rowspan=3>Boolean</td>
 </tr>
 <tr align=center>
  <td rowspan=2>Set</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>Set</td>
 </tr>
</table>

 この場合、左項としてSetを指定した場合、右項にはSetかNumericを指定でき、結果はBooleanとなることがわかります。  
左項にStringを指定した場合、右項はStringのみを指定でき、結果はBooleanです。

また、**この表は上から優先されます。**左項にSetを、右項にNumericかSetを指定した場合、右項はNumericが優先されます。  

**この挙動は、いくつかのフィルタにおいて非常に重要です。** たとえば、 to contains us とした場合と us contains to とした場合では、toがNumericとして扱われるかSetとして扱われるかが異なります。toはSetのときはすべての返信先のユーザーIDを返しますが、Numericとして扱われるとメインの返信先のIDしか返しません。

さらに、rts などはさらに大きく異なり、 rts contains us と書こうとして us contains rts と記述してしまった場合、正しい結果が一切得られないことになるでしょう。なぜなら、**rts は Numeric として扱われた際には「被リツイート数」を返す**からです！

> このような挙動は、通常はクエリを簡潔に保つために重宝しますが、一方で非常に気付きにくいクエリの誤りを誘発します。
もしクエリが思った通りに動かない場合は、contains と in を入れ替えたり、containsやinの両辺を入れ替えたりしてみてください。  
基本的な考え方としては、[SET] contains [ITEM]、[ITEM] in [SET] です。多相性のある項(to など)をourなどのSet型を返すものと組み合わせる場合、**多相性のある項を[SET]側に指定**するのがコツです。

# 演算子一覧

これら演算子は、**この項目に記述されている順番に**優先して処理されます。  
ですから、`rts * 3 + 5 > favs` は ` ((rts * 3) + 5) > favs` の順番で評価されます。

## !

単項演算子です。Booleanを取り、その否定を返します。

<table>
 <tr bgcolor="#cccccc">
  <th>項</th>
  <th>演算結果</th>
 </tr>
  <tr align=center>
  <td>Boolean</td>
  <td>Boolean</td>
 </tr>
</table>

括弧と組み合わせた形である`!()`は多くの場面で利用可能です。  
たとえば、`!(rts contains @karno)`とすると、@karnoがRTしていないツイートを抽出できます。

# caseful

特殊な単項演算子です。この指定が用いられている文字列を含む比較について、大文字小文字を考慮します。  

<table>
 <tr bgcolor="#cccccc">
  <th>項</th>
  <th>演算結果</th>
 </tr>
  <tr align=center>
  <td>String</td>
  <td>String</td>
 </tr>
</table>

たとえば、`text contains "twitter"` では「twitter」の他に「Twitter」や「TWITTER」もヒットしますが、  
`caseful text contains "twitter"` では「twitter」のみヒットします。

## +

両項の数値について、加算を行います。  
集合型が指定された場合は、両項の和集合を取得します。  
文字列を指定した場合、結合した文字列を取得します。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td>String</td>
 </tr>
 <tr align=center>
  <td>Set</td>
  <td>Set</td>
  <td>Set</td>
 </tr>
</table>

## -

両項の数値について、減算を行います。  
集合型が指定されたときは、左項から右項を引いた差集合を取得します。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
  <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>Set</td>
  <td>Set</td>
  <td>Set</td>
 </tr>
</table>

## \* 

両項の数値について、乗算を行います。  
集合型が指定されたときは、両項の積集合、共通部分を取り出します。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
  <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
  <tr align=center>
  <td>Set</td>
  <td>Set</td>
  <td>Set</td>
 </tr>
</table>

なお、**項としての \* も存在します**。  
our.following などと同等の表現として \*.following
が利用可能ですが、混乱するのでやめたほうが無難です。

## /

両項の数値について、除算を行います。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
  <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
</table>

フィルタについては、右項が 0 となる場合、この演算子は 0 を返します。  
ただし、SQL化される際はその限りではないため、この挙動を前提とするフィルタは構成しないようにしてください。

## in, <- 

左項に与えた数値が右項の集合に含まれるかを調べます。

左項が集合の場合、共通部分が存在するかを調べます。


<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td rowspan=2>Set</td>
  <td rowspan=2>Boolean</td>
 </tr>
 <tr align=center>
  <td>Set</td>
 </tr>
</table>

## contains, ->

左項に与えた集合に右項の数値が含まれるかを調べます。

右項が集合の場合、共通部分が存在するかを調べます。

左項が文字列の場合、右項の文字列を含むかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td rowspan=3>Boolean</td>
 </tr>
 <tr align=center>
  <td rowspan=2>Set</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>Set</td>
 </tr>
</table>

## startswith, startwith

左項に与えた文字列の先頭が右項に与えた文字列と合致するかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td>Boolean</td>
 </tr>
</table>

## endswith, endwith

左項に与えた文字列の末尾が右項に与えた文字列と合致するかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td>Boolean</td>
 </tr>
</table>

## match, regex

左項に与えた文字列が右項で与えたパターンに合致するかを調べます。  
**注意: 動作が非常に遅いです。出来る限り contains などのフィルタに置き換えるか、他のフィルタで数を絞ってから実行させたほうが動作が速くなります。**

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
  <td>Boolean</td>
 </tr>
</table>

## <

左項に与えた数値が右項よりも小さいかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Boolean</td>
 </tr>
</table>

## <=

左項に与えた数値が右項よりも小さいか、または等しいかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Boolean</td>
 </tr>
</table>

## >

左項に与えた数値が右項よりも大きいかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Boolean</td>
 </tr>
</table>


## >=

左項に与えた数値が右項よりも大きいか、または等しいかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
  <td>Boolean</td>
 </tr>
</table>

## =, ==

左項と右項が等しいかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Boolean</td>
  <td>Boolean</td>
  <td rowspan=3>Boolean</td>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
 </tr>
</table>

## !=

左項と右項が等しくないかを調べます。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Boolean</td>
  <td>Boolean</td>
  <td rowspan=3>Boolean</td>
 </tr>
 <tr align=center>
  <td>Numeric</td>
  <td>Numeric</td>
 </tr>
 <tr align=center>
  <td>String</td>
  <td>String</td>
 </tr>
</table>

## &, &&

左項と右項の論理積、ANDを取得します。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Boolean</td>
  <td>Boolean</td>
  <td>Boolean</td>
 </tr>
</table>

## |, ||

左項と右項の論理和、ORを取得します。

<table>
 <tr bgcolor="#cccccc">
  <th>左項</th>
  <th>右項</th>
  <th>演算結果</th>
 </tr>
 <tr align=center>
  <td>Boolean</td>
  <td>Boolean</td>
  <td>Boolean</td>
 </tr>
</table>
