※ ruby, RoR は4年近く書いてないので的外れなことを書いてたらすみません...

### README 
- framework, DB の version はあった方が良いかもです
- git の version は無くても良いかな
- 可能であれば URL にドメイン当てたいです（さらに余裕があれば https 対応も）
- ミス
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/SET

### Source code
- 不要なファイルはなるべく削除しておきたいと思いました、.keep で確保しているディレクトリや、コメントアウトされてるテストコード、使っていない機能のディレクトリなど. できるだけミニマムに保つのが良いと思います.
  - /tmp, /log, /app/job, /app/mailers,
- [nits] インデント・行間は揃えたい気がしました
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/app/controllers/tweets_controller.rb#L12
- unless ? 
  - https://github.com/kazukiyoshida/tucktter1_app/blob/master/app/controllers/tweets_controller.rb#L15