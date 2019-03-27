１　Gemfileに追加
- gem 'bootstrap', '~> 4.1.1'
- gem 'jquery-rails', '~> 4.3.1'
- gem 'mini_racer'　←いらないかも

２　app/asset/stylesheets/application.css ⇒ application.scssへ名前変更

３　２のファイルに@import "bootstrap";　を追加