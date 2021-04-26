## 実施内容
- いいね機能の実装

## そもそもrailsのルート機能
- route.rb
```
get 'URL'　　　=>　コントローラー名＃メソッド　
```
urlをもらってコントローラーのメソッドに振り分ける
## いいね
- views/posts/_likes.html.slim

```
= link_to likes_path(post_id: post.id), method: :post, remote: true do
  = icon 'far', 'heart', class: 'fa-lg'
```
HTMLでの表記

```
<a data-remote="true" rel="nofollow" data-method="post" href="/likes?post_id=19"><i class="far fa-heart fa-lg"></i></a>
```
このURLをクリックするとどこへ飛ぶのか？
$rake routesで確認

```
likes POST   /likes(.:format)                                                                         likes#create
```
likesコントローラーのcreateアクションに飛びます。飛び先ではidをparamsで受け取れます。
- likes_controller(クリエイトアクション)
```
  def create
    @post = Post.find(params[:post_id])
    current_user.like(@post)
  end
```
Postモデルから受け取ったidの投稿を探して、その投稿にlikeメソッドを実行します。
```
  def like(post)
    like_posts << post
  end
```
中間テーブル（likes）にレコードが一つインサートされます[railsガイド](https://railsguides.jp/association_basics.html#has-many%E3%81%A7%E8%BF%BD%E5%8A%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89-collection-object)。これでいいね完了です。

## いいねを消す

いいねを消すリンク
- vews/posts/unlike.html.slim

```
= link_to like_path(current_user.likes.find_by(post_id: post.id)), method: :delete, remote: true do
  = icon 'fa', 'heart', class: 'fa-lg'
```
HTMでの出力

```
<a data-remote="true" rel="nofollow" data-method="delete" href="/likes/3"><i class="fa fa-heart fa-lg"></i></a>
```
このURLをクリックするとどこへ飛ぶのか？
$rake routesで確認

```
like DELETE /likes/:id(.:format)                                                                     likes#destroy
```
likesコントローラーのdestroyアクションに飛びます。飛び先ではidはparamsで受け取れます。

- likes_controller(デストロイアクション)

```
  def destroy
    @post = Like.find(params[:id]).post
    current_user.unlike(@post)
  end
```
idを受け取り、そのlikeデータをとって、関連図けられたpost_idを@postに入れる[railsガイド](https://railsguides.jp/association_basics.html#belongs-to%E3%81%A7%E8%BF%BD%E5%8A%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89-association)
その投稿に対して、unlikeメソッドを実行
```
def unlike(post)
    like_posts.destroy(post)
  end
```
