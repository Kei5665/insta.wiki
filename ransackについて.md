## ransackの手順
1. ルートでユーザーresourceの中にserchを入れる。user/searchを受け取ったらuserコントローラーのsearchアクションに飛ばす。
2. viewで検索フォームを作り、値を代入できる、飛び先はuser/serchにする
3. userのサーチアクションには、フォームの値を受け取り、その値を元にユーザーモデルで曖昧検索を実行する様に記述する。
4. 検索してきたデータをActiveRecord_Relationのオブジェクトに変換。
5. viewのuser/serch.erbに結果をeachで回して表示させる。
ルーティングに7つのアクション以外を追加するときには今回のようにcollectionを使います。
- ルート
```
Rails.application.routes.draw do
  resources :users do
    collection do
      get 'search'
    end
  end
end
```
- コントローラー
```
  def search
    @results = @q.result
  end
	
	  def set_q
    @q = User.ransack(params[:q])
  end
```

- params[:q]	この後に作成するビューファイルから送られてくるパラメーターです。
- ransackメソッド	送られてきたパラメーターを元にテーブルからデータを検索するメソッドです。(whereメソッドのransack版というイメージです。)
- resultメソッド	ransackメソッドで取得したデータをActiveRecord_Relationのオブジェクトに変換するメソッドです。    


```
<%= search_form_for @q, url: search_users_path do |f| %>
  <%= f.label :name_cont, 'ユーザー名' %>
  <%= f.search_field :name_cont %>
  <br>
  <%= f.submit '検索' %>
<% end %>

# 実際のHTML
<form class="user_search" id="user_search" action="/users/search" accept-charset="UTF-8" method="get">
```
-  search_form_forメソッドはform_forやform_withのransack版
-  _contメソッドはransackで用意されている検索したワードが含まれているレコードを取得するためのメソッドです。_の前に検索したいカラム名を入れます。
-  name_contの場合は、入力されたワードでnameカラムに対してあいまい検索されている
- f.search_fieldで入力フォームを作成すると検索フォームとして作成されます。


```
# 曖昧検索について
モデルクラス.where("カラム名 LIKE?", "検索したい文字列") 
例　nameカラムに「あ」という文字が入っているレコードを全て取得
User.where("name LIKE?", "%あ%")
```

```
# 検索結果画面

<h1>検索結果</h1>
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
      <th>Height</th>
      <th>Weight</th>
      <th>Gender</th>
      <th colspan="3"></th>
    </tr>
  </thead>

  <tbody>
    <% @results.each do |user| %>
      <tr>
        <td><%= user.name %></td>
        <td><%= user.age %></td>
        <td><%= user.height %></td>
        <td><%= user.weight %></td>
        <td><%= user.gender %></td>
        <td><%= link_to 'Show', user %></td>
        <td><%= link_to 'Edit', edit_user_path(user) %></td>
        <td><%= link_to 'Destroy', user, method: :delete, data: { confirm: 'Are you sure?' } %></td>
      </tr>
    <% end %>
  </tbody>
</table>

<%= link_to 'Top', users_path %>
```

## ざっくりまとめる
- 検索フォームに値を入力する。
- その値を曖昧検索して、該当するデータを取ってくる
- そのデータをeachで回して表示する。