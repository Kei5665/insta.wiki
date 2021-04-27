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
idを受け取り、そのlikeデータをとって、関連図けられた投稿データを@postに入れる[railsガイド](https://railsguides.jp/association_basics.html#belongs-to%E3%81%A7%E8%BF%BD%E5%8A%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89-association)
その投稿に対して、unlikeメソッドを実行
```
  def unlike(post)
    like_posts.destroy(post)
  end
```
like_postsは↓

- medel/user.rb

```
has_many :like_posts, through: :likes, source: :post
```
like_postsの意味は、userモデルはlikeモデルを通してpostモデルと繋がってますよと宣言しているという意味。
like_postsを呼び出すと、いいねした投稿一覧が取得できます。

@postを引数に渡しているから、いいねした投稿一覧から@postの投稿データを削除する。
これでいいねの削除が完了。

## コメント
関連づけを宣言する理由は、宣言したメソッドを呼び出すことで、関連付けられたデータを取得したり、削除したりすることが簡単にできるためだということを学びました。出力されたHTMLはちゃんと確認することも学びました。

## 参考リンク
[Rails のルーティング \- Railsガイド](https://railsguides.jp/routing.html#crud%E3%80%81%E5%8B%95%E8%A9%9E%E3%80%81%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
[【Rails入門】has\_many、belongs\_toの使い方まとめ \| 侍エンジニアブログ](https://www.sejuku.net/blog/26617)
[Active Record の関連付け \- Railsガイド](https://railsguides.jp/association_basics.html#has-many%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91)
[外部キーの概要と制約を使うことのメリット・デメリット \- Qiita](https://qiita.com/kamillle/items/5ca2db470f199c1bc3ef)
[migrateでカラムに外部キーを追加して、モデルを関連づける【Day 4/30 2nd】｜K\.Tawara｜note](https://note.com/kentarotawara/n/n47ab0894b4aa)
[【Rails】アソシエーションを図解形式で徹底的に理解しよう！ \| Pikawaka \- ピカ1わかりやすいプログラミング用語サイト](http://pikawaka.com/rails/association)