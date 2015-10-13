Fight Kanji　ようこそ！

== Quick Links ==

+ ソースコード：[bi fight kanji](https://github.com/anhbanghht/bi_fight_kanji)

+ ウィキ:　[bi fight kanji wiki](https://github.com/anhbanghht/bi_fight_kanji/wiki)

#対象
対象は、学生は漢字を簡単に覚えます。
#目的
日本語に関して、漢字を簡単に学ぶことができます。
勉強は楽しくなります。

#機能
　+ ユーザー登録

　+ 漢字の保存

　+ Facebookの友達を進めます。

　+ 漢字数やテストの結果や時間の記録。

　+ 漢字数やカテゴリやテストの結果の目標。

　+ プロセスや結果や目標を表すグラフ。
#ページ
　　+ ユーザー登録。

　　+ FACEBOOKで登録。

　　+　ユーザープロフィル変更。

　　+ パスワードの変更。

　　+ メールの変更。

　　+ パスワードのリセット。

[データベース定義](https://github.com/anhbanghht/bi_fight_kanji/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E5%AE%9A%E7%BE%A9)

#User table
|カラム名|物理名|型|NULL|初期値|インデックス|
|:---|:---:|:---:|:---:|:---:|:---:|
|ID|id|int|Not null ||PK|
|名前|name|varchar(256)|Not null |||
|Eメール|email|varchar(256)|Not null |||
|パスワード|email|text|Not null |||
|年齢|age|int|Not null |16||

#User log table
|カラム名|物理名|型|NULL|初期値|インデックス|
|:---|:---:|:---:|:---:|:---:|:---:|
|ID|id|int|Not null ||PK|
|ユーザーID|u_id|varchar(256)|Not null |||
|log_data|log data |varchar(256)|Not null |||
|種類|type|varchar(64)|Not null |||
|Target_id|target_id|int|Not null |||