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