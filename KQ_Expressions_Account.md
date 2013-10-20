
# アカウント オブジェクトについて
@user(任意のスクリーンネーム、例えば@karnoや@karnoroidなど) や our などでユーザーを参照した場合、アカウントオブジェクトが戻ります。  
このアカウントオブジェクトは、そのまま使用しても結果を得ることができますが、ピリオドに続けて
フィールドを指定することで追加の値を得ることができます。

@user を用いた時の例を挙げると、利用可能なものは以下の4分類の表現になります。

* @user
* @user.following
* @user.follower
* @user.blocking

これらは、ourを用いるときはそれぞれour, our.following, ... となります。  
また、これらはアカウントオブジェクトによっては一部利用できない場合があります。

# @user
主にそのユーザーに対するIDが得られます。

<table>
  <tr>
    <th>型</th>
    <th>この型の時に表される内容</th>
  </tr>
  <tr>
    <td>Numeric</td>
    <td>ユーザーID(ユーザーが単数の場合のみ)</td>
  </tr>
  <tr>
    <td>Set</td>
    <td>ユーザーID一覧(ユーザーが複数の場合のみ)</td>
  </tr>
</table>

ユーザーが単数、複数というのはどのようにユーザーを指定したかに依存します。  
たとえば、@user であれば単数、 our であれば複数です。  
アカウント登録数が1つだけであってもwe, our などは複数となり、Setのみでの取得となります。

# @user.friend, .friends, .following, .followings

そのユーザーのフォローが得られます(Krileに登録済みのアカウントのみ)。
Set型のみを返します。

複数のアカウントに対してfriendを取得すると、それらの和集合となります。

# @user.follower, .followers

そのユーザーのフォロワーが得られます(Krileに登録済みのアカウントのみ)。
Set型のみを返します。

複数のアカウントに対してfollowerを取得すると、それらの和集合となります。

# @user.block, .blocks, .blocking, .blockings

そのユーザーのブロックが得られます(Krileに登録済みのアカウントのみ)。
Set型のみを返します。

複数のアカウントに対してblockingを取得すると、それらの和集合となります。

# 例

Krileに @karno のアカウントが登録されている状態で `rts contains @karno.following` とすると、@karnoのフォローが
RTしたツイートを抽出することができます。

また、`rts contains @karno.following && rts contains @karno.followers` とすると、相互フォローが
RTしたツイートを抽出することができます。

さらに、 `!(user in our.followers)` とすると、フォローされていないユーザーのみのツイートを抽出
することだってできます。

in と contains の使い分けに注意、です。
