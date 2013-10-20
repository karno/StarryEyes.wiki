

# 変数について
フィルタには変数を置くことができます。  
変数には、そのフィルタを使ってツイートを評価する際に実際の値が代入されます。

演算子と同様、変数によって表される値も多相性を持ちます。

# 変数一覧
戻り値の型別に記載しています。複数の型がある変数については、末尾の「多相型」にまとめて記載しています。

## ユーザーオブジェクト
[[Expressions - User Object|KQ_Expressions_User]]にあるようなユーザーオブジェクトを常に返すような変数です。

### user
そのツイートを行ったユーザーを表します。リツイートされたツイートの場合、元ツイートのユーザを表します。

### retweeter
そのツイートをリツイートしたユーザーを表します。リツイートされたツイートでない場合は、この項を含む式の評価は偽になります。

## Boolean
Boolean 型の値を常に返すような変数です。

### dm, isdm, is_dm, message, ismessage, is_message, directmessage, direct_message, isdirectmessage, is_direct_message
そのツイートがダイレクトメッセージであるかを判別します。

### rt, retweet, isretweet, is_retweet
そのツイートがリツイートされたツイートであるかを判別します。  
** `rts`, `rted` とは異なります。 **

## Numeric
Numeric 型の値を常に返すような変数です。

### id
そのツイートのIDを表現します。

### replyto, reply_to, inreplyto, in_reply_to
返信先ツイートIDを示します。**toとは異なります(toはユーザーIDを示します)。**

## String
String 型の値を常に返すような変数です。

### text, body
そのツイートの本文を返します。
> note: リツイートでも、 RT @~ は本文には含まれません。

### via, from, source, client
そのツイートの送信元クライアントを返します。  
リツイートに対してはそのリツイートがどのクライアントから行われたか、になります。  
> 要望が多ければ、リツイートに対してもそのツイートの元ツイートがどのクライアントから行われたか、に対する変数を作成します。
> が、この通りものすごくまどろっこしい表現になってしまうのでビミョウな感じです。

## 多相型
複数の型を持つ変数です。どの型に決定されるかは演算子に依存します。



### to, mention
返信先を示します。
<table>
  <tr>
    <th>型</th>
    <th>この型の時に表される内容</th>
  </tr>
  <tr>
    <td>Numeric</td>
    <td>返信先ユーザーID</td>
  </tr>
  <tr>
    <td>String</td>
    <td>返信先スクリーン名(@ID)</td>
  </tr>
  <tr>
    <td>Set</td>
    <td>言及しているすべてのユーザーID</td>
  </tr>
</table>
このフィルタにおいては、たとえば、@karnoへの返信

> @karno @kazoo04 @haru067 進捗どうですか

というツイートに対して、Numeric型やString型の値を取得したときに含まれるのは@karnoの情報だけとなります。  
しかし、Set型の値を取得すると、3人のIDがすべて含まれます。

### favs, favorites, favorer, favorers
お気に入り登録数やお気に入り登録したユーザーを示します。
<table>
  <tr>
    <th>型</th>
    <th>この型の時に表される内容</th>
  </tr>
  <tr>
    <td>Numeric</td>
    <td>お気に入り登録したユーザー数</td>
  </tr>
  <tr>
    <td>Set</td>
    <td>お気に入り登録したすべてのユーザーID</td>
  </tr>
</table>

### rts, retweets, retweeter, retweeters
被リツイート数やリツイートしたユーザーを示します。
<table>
  <tr>
    <th>型</th>
    <th>この型の時に表される内容</th>
  </tr>
  <tr>
    <td>Numeric</td>
    <td>リツイートしたユーザー数</td>
  </tr>
  <tr>
    <td>Set</td>
    <td>リツイートしたすべてのユーザーID</td>
  </tr>
</table>
