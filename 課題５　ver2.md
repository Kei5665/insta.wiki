## 実施内容
- いいね機能の実装



## いいねの仕組み
いいねのハートアイコンはリンクになっている
- views/posts/_likes.html.slim


```
= link_to likes_path(post_id: post.id), method: :post, remote: true do
```
method: :postでHTTPリクエストをPOSTにする（リンクがフォーム形式になり、情報を送信する役割にする）
{ HTTP動詞について
Railsのリソースフルルーティングでは、(GET、PUTなどの) 各種HTTP動詞 (verb) と、コントローラ内アクションを指すURLが対応付けられている。}

likes_pathでurl(/likes)を生成。likesコントローラーのcreateアクションに飛べる。
(post_id: post.id)でlikeする投稿のidを一緒に送信する
remote: true でJS形式のリクエストを飛ばしている（ページ遷移しないため）


### likes_controller
createコントローラーのcreateアクション
- likes_controller


```
  def create
    @post = Post.find(params[:post_id])
    current_user.like(@post)
  end
```
送信されたpost_idを受け取り、その投稿に対して現在のユーザーが、likeメソッドを実行する。

likeメソッドの出所
- model/user.rb

```
  def like(post)
    like_posts << post
  end
```
取得した投稿を、いいねした投稿としてlikeテーブルに保存する。
[親子関係を保存するあれこれ](https://qiita.com/jnchito/items/7f41ff3df900909952db#2-parentchildren--child)

like_postsの出所
- medel/user.rb


```
 has_many :like_posts, through: :likes, source: :post
```

[紐づくモデルのインスタンスを取得するメソッドの名前を設定する](http://beck23.hatenablog.com/entry/2014/09/09/145327#6)

### ajax非同期処理（like）
最初のリンクで飛ばしたリクエストがJS形式になので、jsファイルが呼び出される
- vews/likes/create.js.slim


```
| $('#like_area-#{@post.id}').html("#{j render('posts/unlike', post: @post)}")
```

likeリンクがunlikeリンクに切り替わっている。

## いいねを外す仕組み
- vews/posts/unlike.html.slim

```
= link_to like_path(current_user.likes.find_by(post_id: post.id)), method: :delete, remote: true do
  = icon 'fa', 'heart', class: 'fa-lg'
```

method: :deleteでHTTPリクエストをDELETEにする。like_pathでurlを生成(/likes/:id)。likesコントローラーのdestroyアクションに飛べる。
(current_user.likes.find_by(post_id: post.id)で現在のユーザーのLikeテーブルデータを取得して丸ごと送信している。
remote: true でJS形式のリクエストを飛ばしている。

### likes_controller

```
  def destroy
    @post = Like.find(params[:id]).post
    current_user.unlike(@post)
  end
```
(params[:id])??



### model/user.rb

```
  def unlike(post)
    like_posts.destroy(post)
  end
```
likeした投稿を削除する

### ajax非同期処理（unlike）

like処理と同様の仕組みでdestory.jsが呼び出されて実行される
- vews/likes/destroy


```
| $('#like_area-#{@post.id}').html("#{j render('posts/like', post: @post)}")
```

この時点でunlikeリンクがlikeリンクに切り替わる。終了。


## コメント
課題１なみに難しいです(^^;

## 参考リンク
[Rails のルーティング \- Railsガイド](https://railsguides.jp/routing.html#crud%E3%80%81%E5%8B%95%E8%A9%9E%E3%80%81%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
[【Rails入門】has\_many、belongs\_toの使い方まとめ \| 侍エンジニアブログ](https://www.sejuku.net/blog/26617)
[外部キーの概要と制約を使うことのメリット・デメリット \- Qiita](https://qiita.com/kamillle/items/5ca2db470f199c1bc3ef)
[migrateでカラムに外部キーを追加して、モデルを関連づける【Day 4/30 2nd】｜K\.Tawara｜note](https://note.com/kentarotawara/n/n47ab0894b4aa)
[【Rails】アソシエーションを図解形式で徹底的に理解しよう！ \| Pikawaka \- ピカ1わかりやすいプログラミング用語サイト](http://pikawaka.com/rails/association)