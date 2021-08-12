ruby, RoR は4年近く書いてないので的外れなことを書いてたらすみません...

### README 
- framework, DB の version はあった方が良いかもです
- git の version は無くても良いかな
- 可能であれば URL にドメイン当てたいです（さらに余裕があれば https 対応も）
  - EC2 に LoadBalancer つけてドメイン取って DNS 設定して.. 
- ミス？
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/SET
- Local 環境構築の手順もあると良い気がします

### Source code
- 不要なファイルはなるべく削除しておきたいと思いました、.keep で確保しているディレクトリや、コメントアウトされてるテストコード、使っていない機能のディレクトリなど. できるだけミニマムに保つのが良いと思います.
  - /tmp, /log, /app/job, /app/mailers,
- [nits] インデント・行間は揃えたい気がしました
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/app/controllers/tweets_controller.rb#L12
- unless ? 
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/app/controllers/tweets_controller.rb#L15
- ビジネスロジックは比較的シンプルなので仕方ないですが、ドメインモデル貧血症っぽい気配を感じました（Modelがほとんど DB のマッピングになっている）。モデルそのものに機能を持たせられると良いです。

### DB
- DB 設計書は、MySQL を使っているのであれば SchemaSpy なんかで自動生成するのが良い気がします.
  - https://dev.classmethod.jp/articles/schemaspy-doc/
  - user table に user_id がない？ などミスが防げそう
- [FYI] student_or_coach とありますが、新しい属性が追加になった時に対応しづらそうなので user_type_id として、user_type table を追加すると良さそうです
- coach と researcher という単語があるのですが、別の概念でしょうか？

## 感想
大きなプロジェクトをしっかり動くところまで持っていっていて凄いと思います！
サーバーサイド、フロント、画面設計、DB 設計、インフラ構築まで触れていて、大変だったはずです..  
自分なら、サーバーサイドエンジニアポジションなら、技術的には以下のあたりを質問するかなと思います。  
経験はなくても良いので、キーワードを調べておいて、「チラッと勉強はしているので実践させてください」みたいな姿勢を見せてくれたら評価上がる気がします。

- DB
  - Index 貼るとかしました？
  - Transaction 対応が必要な箇所などありました？
  - Password は暗号化してますかね
- サーバー
  - unicorn で動かしてますけどプロセス並列にするんでしたっけ？プロセスとスレッドの違いって分かります？
  - 例えば Rails app の手前に Nginx を配置することが多いんですけど、イメージつきます？（application server と web server の違い）
- バッチ
  - バッチジョブとか書きました？ どうやって書くかイメージつきますか？
    - バッチジョブ: 1日1回など、単発で走らせる処理. 会員数の増加レポートを集計するとか.
- インフラ  
  - Docker とか興味あります？（サーバーサイドであれば、何の言語を書いてもほぼ間違いなく使います）
  - EC2 に LoadBalancer つけてドメイン取って DNS 設定してって、調べたらできそうですか？
- フロント  
  - SSR で書いてますけど SPA は知ってる？どう違う？
- プログラミング言語
  - Ruby と Swift ってどう違いますか？どちらの方が好きですか？
