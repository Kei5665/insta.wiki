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

application_controllerで設定したparamsの入った@search_formを今度はposts_controllerのsearchアクション内で、SearchFormクラスで定義したsearchメソッドを使用し、検索する。そして、pageメソッドで検索で取得したページネーション対応の全データを取得。includeは、N+1問題をが起きないように記載

## この時点で不明なところ
1. 入力フォームのform_withの詳細
2. @postsの中身（@serch_form,serch,include(:user）,page(params[:page])が不明)

# 謎解き(1)
## model: search_form
格納するインスタンスの指定をしている。(renderされており、元々は@search_formを受け取っている)
```
   = render 'posts/search_form', search_form: @search_form
```
## url: search_posts_path"
送信先をpostsコントローラーのsearchアクションにしている

## scope: :q
- 実際のHTML
```
それぞれのname属性が
name="q[body]"
name="q[comment_body]"
name="q[username]
```
spopeオブジェクトに渡した値がname値のプレフィックス(接頭語)になっている

name = "q[name名]"

という形でパラメータが送信されている。

# 謎解き(2から)

## @serch_formについて
SearchPostsFormで新しいインスタンスを作り、フォームで入力した値をオブジェクト化しています。

- application_controller
```
  before_action :set_search_posts_form

    # ヘッダー部分（=共通部分）に検索フォームを置くのでApplicationControllerに実装する
  def set_search_posts_form
    @search_form = SearchPostsForm.new(search_post_params)
  end

  def search_post_params
    params.fetch(:q, {}).permit(:body, :comment_body, :username)
  end
```
SearchPostsFormモデルでnewすると入力したデータを@search_formに格納できる
```
- seachモデル
class SearchPostsForm
  include ActiveModel::Model
  include ActiveModel::Attributes

  attribute :body, :string
  attribute :comment_body, :string
  attribute :username, :string

  def search
  ...
  end
```
ActiveModelのModelモジュールを導入しています。これで、ActiveRecordの機能が使えるようになります。

ActiveModelのAttributesモジュールを導入すると、attributeメソッドが使えるようになります。attributeメソッドは、属性名と型を定義することができるメソッドです。今回は、post_content、comment_content、nameをstring型の属性として定義しています。

## searchメソッドについて
```
- search_posts_form.rb
  def search
    scope = Post.distinct
    scope = splited_bodies.map { |splited_body| scope.body_contain(splited_body) }.inject { |result, scp| result.or(scp) } if body.present?
    scope = scope.comment_body_contain(body) if comment_body.present?
    scope = scope.username_contain(username) if username.present?
    scope
  end
```
- Post.distinctは全てのポストデータを取ってきて重複するデータを取り除くSQLを発行させる。
```
# 発行されるSQL
SELECT  DISTINCT `posts`.* FROM `posts` WHERE 〜
```
次の行からはPostモデルで定義されたscopeを使っているのでまずそれがなんなのか調べる
- models/post.rb
```
1.  scope :body_contain, ->(word) { where('body LIKE ?', "%#{word}%") }
2.  scope :comment_body_contain, ->(word) { joins(:comments).where('comments.body LIKE ?', "%#{word}%") }
3.  scope :username_contain, ->(word) { joins(:user).where('username LIKE ?', "%#{word}%") }
```
1. 引数のwordをPostテーブルから探す。パターンマッチ演算子。　わかりみSQL 104ページ
2. ポストテーブルにコメントテーブルを結合して、(引数のwordが入っているコメントがある投稿)を探す。
3. ポストテーブルにユーザーテーブルを結合して、(引数のwordが入っているユーザー名がある投稿)を探す。

次は２番目の行の` scope = splited_bodies.map { |splited_body| scope.body_contain(splited_body) }.inject { |result, scp| result.or(scp) } if body.present?`について。重要そうな部分だけ抜き出す。
```
  scope = splited_bodies.map do |splited_body| 
              　scope.body_contain(splited_body) 
          end.inject do |result, scp| 
              　result.or(scp) 
          end if body.present?

  def splited_bodies
    body.strip.split(/[[:blank:]]+/)
  end
```
ブロックはdo~endの簡潔版

post.dintinctに、stripとsplitを施したデータを入れて、`Post.where(content: 'ドラゴン')`みたいにする。

injectメソッドは折りたたみ演算子。eachで+=を使うときの短くかけるバージョン。rubyチェリー４章参照。result.or(scp)では、条件を足して、`Post.where(content: 'ドラゴン').or(Post.where(content: 'ボール'))`みたいにする。これで空白で区切られた複数の単語で検索できる。

stripメソッドは文字列の先頭と末尾にある空白を除去した文字列を生成して返してくれるStringクラスのメソッド

splitメソッドとは文字列を分割して配列にするためのメソッド。引数を指定しない場合は空白文字で区切られます。posixの空白演算子で全角込みの空白で区切る。
```
scope = scope.comment_body_contain(body) if comment_body.present?
scope = scope.username_contain(username) if username.present?
```
上記の、コメント、ユーザーの名前も同じ原理で動きます。comment_body_contain(body)はなぜ(comment_body)じゃないのでしょうか？

最後にscopeを返します。

## .page(params[:page])について
ページネーションを表示させたい時に、使う。
## .includes(:user)について
n+1問題を解決するために記載。in演算子が使われる。わかりみSQL105ページ。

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

## Active Model::Modelとは 
データベースを作成しなくてもActiveRecordの機能が使えるモジュール。

## include ActiveModel::Attributesとは
データ型を指定できる。

## collection
resouceルーティングで、基本の7つ以外のルーティングを設定するときに使う。現場rails p.236

## 個人的なコメント
- SQL自体がわからなかったのでわかりみSQLで勉強中。
- 検索機能のざっくりとした流れがわからなかったので最初はransockを使って検索機能を実装して大体の流れを掴んだ