## 実施内容
- Likeモデルの作成とassociationの設定
- Likeモデルに適切なバリデーションを付与する
- like, unlike, like?メソッドの作成（Userモデルで実装）
- viewの実装
- Create + Destroy 機能（非同期）実装のためのjs.slimファイル作成

## いいねの仕組み
### HTTPメソッドってなに？
いいねのハートアイコンはリンクになっている
リンクメソッドの内容は
- /views/posts/_likes.html.slim
```
= link_to likes_path(post_id: post.id), method: :post, remote: true do
```

methodはhttpメソッドを意味する。httpメソッドは飛び先のアクションを指定するものだと理解。

[railsガイド](https://railsguides.jp/routing.html#crud、動詞、アクション)より
GET	/photos	photos#index	すべての写真の一覧を表示
POST	/photos	photos#create	写真を1つ作成する
DELETE	/photos/:id	photos#destroy	特定の写真を削除する

link_toの初期設定のhttpメソッドはGETらしいので、httpメソッドはpostにする。これでcreateアクションに飛べる。

これで飛び先は良いとして、paramsに渡している渡しているpost.idのpostってどこから持ってきたのだろう？
### post.idのpostってどのpost？
likes_pathの引数のpost.idのpostってどのポストかわからない。

ここで生まれて初めてbinding.pryを使ってみる
- _like.html.slim

```
- binding.pry
= link_to likes_path(post_id: post.id), method: :post, remote: true do
  = icon 'far', 'heart', class: 'fa-lg'
```
- ターミナル

```
pry(#<#<Class:0x00007f2fe4505d00>>)> link_to likes_path(post_id: post.id), method: :post
=> "<a href=\"/posts/18?method=post\">/likes?post_id=18</a>"
```
多分これをみる限り、その時に見ている投稿詳細ページのidを取得してparamsで飛ばしているんだろうと理解。postコントローラーからとってきてるのかな？
### likes_controller
createコントローラーに飛びます。
- /likes_controller

```
  def create
    @post = Post.find(params[:post_id])
    current_user.like(@post)
  end
```
likes_pathで渡されたidの投稿を取得して、current_userが＠postに対してlikeメソッドを実行しようとしています。likeメソッドを見てみます。
### /model/user.rb


```
  def like(post)
    like_posts << post
  end
```
うーん。このlike_postsはどこから持ってきたのでしょう？
メソッドの意味は多分likeテーブルにいいねした投稿を保存してるって意味だと思う。
### ajax非同期処理（like）
remote trueにより、リクエストがJS形式になっているので、likesコントローラのcreateアクションに飛ぶとvewsファイルのlikesファイルからcreateの名前がついているjsファイルが呼び出される
- /vews/likes/create.js.slim
```
| $('#like_area-#{@post.id}').html("#{j render('posts/unlike', post: @post)}")
```

多分この時点でlikeリンクがunlikeリンクに切り替わっていると理解。（unlikeリンクはハートが塗り潰されている）
## いいねを外す仕組み
- /vews/posts/unlike.html.slim

```
= link_to like_path(current_user.likes.find_by(post_id: post.id)), method: :delete, remote: true do
  = icon 'fa', 'heart', class: 'fa-lg'
```
httpメソッドはDELETE。paramsに現在ユーザーのlikeしている投稿を探してリンクで渡している。飛び先はlikes_controllerのdestroyアクション

### likes_controller
```
  def destroy
    @post = Like.find(params[:id]).post
    current_user.unlike(@post)
  end
```
うーん、リンクで渡されたlikeしている投稿を@postに入れて、current_userが@postに対してunlikeしようとしています。

### /model/user.rb

unlikeメソッドに飛びます。

```
  def unlike(post)
    like_posts.destroy(post)
  end
```
んー、likeした投稿を削除するって事だと思います(^^;

### ajax非同期処理（unlike）

like処理と同様、アクション名と同じdestory.jsが呼び出されて実行される
- vews/likes/destroy


```
| $('#like_area-#{@post.id}').html("#{j render('posts/like', post: @post)}")
```

この時点でunlikeリンクがlikeリンクに切り替わる（likeリンクはハートが塗り潰されていない）
## 中間テーブルについて
多数のデータが入っているテーブル同士をつなげるときに中間にテーブルを置く。中間テーブルがあると便利らしいです(^^;

## コメント
すみません、分からない所が多く気が遠くなってきたので、一旦アウトプット提出させて頂きます(^^;
分からない所を整理してまとめて、後で質問すると思います。

## 参考リンク
[Rails のルーティング \- Railsガイド](https://railsguides.jp/routing.html#crud%E3%80%81%E5%8B%95%E8%A9%9E%E3%80%81%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
[【Rails入門】has\_many、belongs\_toの使い方まとめ \| 侍エンジニアブログ](https://www.sejuku.net/blog/26617)
[外部キーの概要と制約を使うことのメリット・デメリット \- Qiita](https://qiita.com/kamillle/items/5ca2db470f199c1bc3ef)
[migrateでカラムに外部キーを追加して、モデルを関連づける【Day 4/30 2nd】｜K\.Tawara｜note](https://note.com/kentarotawara/n/n47ab0894b4aa)
[【Rails】アソシエーションを図解形式で徹底的に理解しよう！ \| Pikawaka \- ピカ1わかりやすいプログラミング用語サイト](http://pikawaka.com/rails/association)