## 実施内容
- いいね機能の実装

## いいねリンク
- views/posts/_likes.html.slim

```
= link_to likes_path(post_id: post.id), method: :post, remote: true do
  = icon 'far', 'heart', class: 'fa-lg'
```
実際に表示されたHTML

```
<a data-remote="true" rel="nofollow" data-method="post" href="/likes?post_id=19"><i class="far fa-heart fa-lg"></i></a>
```
href="/likes?post_id=19"←このURLを受け取るとどのアクションに振り分けられるのか？
$rake routesで確認

```
likes POST   /likes(.:format)                                                                         likes#create
```
likesコントローラーのcreateアクションに飛びます。飛び先ではidをparamsで受け取れます。[こちら](https://tech-essentials.work/questions/331)の質問フォーラムで教えて頂きました。

- likes_controller(クリエイトアクション)
```
  def create
    @post = Post.find(params[:post_id])
    current_user.like(@post)
  end
```
URLから受け取ったidの投稿をPostモデルから探して、その投稿にlikeメソッドを実行します。
```
  def like(post)
    like_posts << post
  end
```
中間テーブル（likes）にレコード(@post)がインサートされます([railsガイド](https://railsguides.jp/association_basics.html#has-many%E3%81%A7%E8%BF%BD%E5%8A%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89-collection-object))。これでいいね完了です。

## いいねを消す

いいねを消すリンク
- vews/posts/unlike.html.slim

```
= link_to like_path(current_user.likes.find_by(post_id: post.id)), method: :delete, remote: true do
  = icon 'fa', 'heart', class: 'fa-lg'
```
実際に表示されたHTML

```
<a data-remote="true" rel="nofollow" data-method="delete" href="/likes/3"><i class="fa fa-heart fa-lg"></i></a>
```
href="/likes/3"←←このURLを受け取るとどのアクションに振り分けられるのか？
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
URLからidを受け取り、そのidのlikeデータを取得し、そのlikeデータに関連している投稿データ(post)を@postに入れる。
その投稿に対して、unlikeメソッドを実行
```
  def unlike(post)
    like_posts.destroy(post)
  end
```
like_postsは↓で定義している

- medel/user.rb

```
has_many :like_posts, through: :likes, source: :post
```
like_postsを呼び出すと、いいねした投稿一覧が取得できます。
like_postsの意味は、userモデルはlikeモデルを通してpostモデルと繋がってますよと宣言しているという意味。


@postを引数に渡しているから、いいねした投稿一覧から@postの投稿データを削除する。
これでいいねの削除が完了。

## そもそもrailsのルートの役割
- route.rb
```
get 'URL'　　　=>　コントローラー名＃メソッド　
```
urlをもらってどのコントローラーのメソッドに振り分けるか判断される。質問させて頂き、改めて学びました。

## コメント
関連づけを宣言する理由は、宣言したメソッドを呼び出すことで、関連付けられたデータを取得したり、削除したりすることが簡単にできるためだということを学びました。出力されたHTMLはちゃんと確認することも学びました。

## 参考リンク
[Rails のルーティング \- Railsガイド](https://railsguides.jp/routing.html#crud%E3%80%81%E5%8B%95%E8%A9%9E%E3%80%81%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
[Active Record の関連付け \- Railsガイド](https://railsguides.jp/association_basics.html#%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91%E3%82%92%E4%BD%BF%E3%81%86%E7%90%86%E7%94%B1)
[RailsでAjaxで「いいね！」機能を実装する。 \- Qiita](https://qiita.com/tanutanu/items/b435af08aff706e01f2a)
[【Rails】アソシエーションを図解形式で徹底的に理解しよう！ \| Pikawaka \- ピカ1わかりやすいプログラミング用語サイト](http://pikawaka.com/rails/association)