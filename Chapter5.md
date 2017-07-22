# RSpec

`bin/rails g rspec:install`

specディレクトリが作成されるので、試しにexperimentsディレクトリを作成
string_spec.rbファイルを記述
```
require 'spec_helper'
describe String do
	describe '#<<' do
		example '文字追加' do
			s = "ABC"
			s  << "D"
			expect(s.size).to eq(4)
		end
	end
end
```
実行
`bin/rspec spec/experiments/string_spec.rb `
`bin/rspec spec`

原因がわからないとか時間が足りない => pendingできる。
```
require 'spec_helper'
describe String do
        describe '#<<' do
                example 'nilの追加' do
                        pending('調査中')
                        s = "ABC"
                        s  << nil
                        expect(s.size).to eq(4)
                end
        end
end
```

expectメソッドとマッチャー  
`expect(T).to M`
T: ターゲット
M: マッチャー

## テスト環境のGemパッケージ
* rspec-rails
* spring-commands-rspec
* capybara
* factory-girl


Factory Girlの初期設定  
spec_helper.rbを修正
```
RSpec.configure do |config|
  config.fixture_path = "#{::Rails.root}/spec/fixtures"
  config.use_transactional_fixtures = true
  config.order = "random"
  config.include FactoryGirl::Syntax::PPMethods
  config.before(:suite) do
    FactoryGirl.reload
  end
end
```

__関連__  
* [RSpecの基本的な構文や便利な機能を理解する](http://qiita.com/jnchito/items/42193d066bd61c740612)
* [使用頻度の高いマッチャを使いこなす](http://qiita.com/jnchito/items/2e79a1abe7cd8214caa5)
