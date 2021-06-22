## 実装内容
- 全ての投稿を検索対象とする（フィードに対する検索ではない）
- 本文に検索ワードが含まれている投稿の検索。半角スペースでつなげることでor検索ができるようにする。e.g.「rails ruby」
- コメントに検索ワードが含まれている投稿の検索
- 投稿者の名前に検索ワードが含まれている投稿の検索
- ransackなどの検索用のGemは使わず、フォームオブジェクト、ActiveModelを使って実装する
- 検索時のパスは/posts/searchとする

# 実装について
## 入力フォーム
app/views/posts/_search.html.slim (入力フォーム)

入力フォームは以下。本文、コメント、ユーザー名を検索できる。
```
= form_with model: search_form, url: search_posts_path, scope: :q, class: 'form-inline my-2 my-lg-0 mr-auto', method: :get, local: true do |f|
  = f.search_field :body, class: 'form-control mr-sm-2', placeholder: '本文'
  = f.search_field :comment_body, class: 'form-control mr-sm-2', placeholder: 'コメント'
  = f.search_field :username, class: 'form-control mr-sm-2', placeholder: 'ユーザー名'
```

## ルーティング
入力した値を送信すると、postコントローラーのsearchアクションに繋がる様にルーティングを設定。
```
  resources :posts, shallow: true do
    collection do
      get :search
    end
```
## postコントローラーのsearchアクション
やってることは入力フォームの値を受け取ってデータを検索。取ってきたデータを@postsに格納。
```
  def search
    @posts = @search_form.search.includes(:user).page(params[:page])
  end
```
## viewの実装
@postsを繰り返し処理で表示。
app/views/posts/search.html.slim (検索一覧)
```
.container
    .row
        .col-md-8.col-12.offset-md-2
            h2.text-center
                | 検索結果: #{@posts.total_count}件
            = render @posts
```
一通りの流れはこんな感じ。


## この時点でざっくりまとめる
入力フォームに入力した値で検索して、検索してきたデータを@postsに入れてviewで繰り返し処理で表示している。

## この時点で不明なところ
1. 入力フォームのform_withの詳細
2. @postsの中身（@serch_form,serch,include(:user）,page(params[:page])が不明)

## 謎解き

1. 入力フォームの不明な点
- model: search_form(サーチフォームモデルなんてない)
`@search_form = SearchPostsForm.new(search_post_params)`
とあったんでSearchPostsFormのことだと理解。
- scope: :q,(見たことない)
scopeオプションを使うことによってそれぞれの値は、params[:search]というパラメータに格納される。:qはそれぞれをハッシュでやって格納したやつ。paramsハッシュというらしい。[Action Controller の概要 \- Railsガイド](https://railsguides.jp/action_controller_overview.html#%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF)
- binding pry
```
=> <ActionController::Parameters {"utf8"=>"✓", "q"=>{"body"=>"", "comment_body"=>"test", "username"=>"kei"}, "commit"=>"Search", "controller"=>"posts", "action"=>"search"} permitted: false>
```
URLにハッシュ型で渡されている
- URL
```
/posts/search?utf8=✓&q%5Bbody%5D=&q%5Bcomment_body%5D=test&q%5Busername%5D=kei&commit=Search
```
- application_controller
```
  def set_search_posts_form
    @search_form = SearchPostsForm.new(search_post_params)
  end

  def search_post_params
    
    params.fetch(:q, {}).permit(:body, :comment_body, :username)
  end
```



## わからなかったこと
- フォームオブジェクト
- ActiveModel
- scope
- collection

## フォームオブジェクトとは
form_withのmodelオプションにActive Record以外のオブジェクトを渡すデザインパターン
form_withのmodelオプションに渡すオブジェクト自体もform objectと呼ぶ。
DBを使わない検索フォームなどを実装する時に、ActiveRecordを使用したフォームと同じように書くことで可読性が上がる。

## scopeとは
scopeとは、クラスメソッドを使う際、可読性を保つためにあるもの。コントローラ側で検索メソッドを書く必要がなくなる。
Post.body_contain(kei)と書くと、投稿のbodyカラムに「kei」が含まれる投稿を検索してくれる

## ActiveRecordとは
一言で言えば「RubyとSQLの翻訳機」です。

基本的にDBにはDB言語としてSQLが使われています。
SQLでないとDBの操作ができません。

しかし、RailsにはModelにActiveRecordが適用されているおかげで、Rubyを用いてDBからデータを探したり、持ってきたりすることができます。
どのDBを使用してもRubyで統一できる,Rubyで直感的に書けるなどが利点

## Active Modelとは
データベースを作成しなくてもActiveRecordの機能が使えるモジュール。

## collection
resouceルーティングで、基本の7つ以外のルーティングを設定するときに使う。現場rails p.236