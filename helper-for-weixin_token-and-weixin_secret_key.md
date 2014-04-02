`weixin_token`的生成法则为：
```ruby
WeiXinUniqueToken.generate
```

`weixin_secret_key`的生成法则为：
```ruby
WeiXinUniqueToken.generate(generator: :urlsafe_base64, size: 32).downcase
```

以上都是由 [SecureRandom](http://www.ruby-doc.org/stdlib-1.9.3/libdoc/securerandom/rdoc/SecureRandom.html) API生成。

再举个生成 **base64** 例子：
```ruby
WeiXinUniqueToken.generate(generator: :base64, size: 32)
```

详细实现请查看：
https://github.com/lanrion/weixin_rails_middleware/blob/master/lib/weixin_rails_middleware/helpers/unique_token_helper.rb
