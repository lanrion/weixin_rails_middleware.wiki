## 安装: bundle intall

* 安装最新的版本
`gem 'weixin_rails_middleware'`

* 或者安装master最新的代码库更新，注意：可能不稳定
`gem 'weixin_rails_middleware', git: "https://github.com/lanrion/weixin_rails_middleware.git"`

* 执行 `rails generate weixin_rails_middleware:install`, 会生成:
  * `config/initializers/weixin_rails_middleware.rb`
  * `app/decorators/controllers/weixin_rails_middleware/weixin_controller_decorator.rb`

## 适用场合

### 第一种场合：支持多个公众账号，类似微盟的情况：
前往 `config/initializers/weixin_rails_middleware.rb`， 
  
```ruby
config.public_account_class = "PublicAccount"
``` 
注意 **PublicAccount** 是你保存公众账号的Model名字。

查看在线例子：https://github.com/lanrion/weixin_rails_middleware_example/blob/master/config/initializers/weixin_rails_middleware.rb#L10

**如果使用了第一种场合，则需要跑如下命令：**
```ruby
rails generate weixin_rails_middleware:migration public_account_model_name
```
例子：`rails generate weixin_rails_middleware:migration PublicAccount`

会生成如下的Migration:

```ruby
class AddWeixinSecretKeyAndWeixinTokenToPublicAccounts < ActiveRecord::Migration
  def self.up
    change_table(:public_accounts) do |t|
      t.string :weixin_secret_key
      t.string :weixin_token
    end
    add_index :public_accounts, :weixin_secret_key
    add_index :public_accounts, :weixin_token
  end

  def self.down
    # By default, we don't want to make any assumption about how to roll back a migration when your
    # model already existed. Please edit below which fields you would like to remove in this migration.
    raise ActiveRecord::IrreversibleMigration
  end
end
```
然后执行 `rake db:migrate`，生成两个字段到数据库。

注意：**weixin_secret_key** 和 **weixin_token** 两个字段，如果没有赋值，则会自动生成。建议不要让用户去填写这两个字段的值，让weixin_rails_middleware 自动生成即可。

查看在线例子：https://github.com/lanrion/weixin_rails_middleware_example/blob/master/db/migrate/20140324070325_add_weixin_secret_key_and_weixin_token_to_users.rb

**注意：上传操作完之后，请重启Server！确保生效。**

### 第二种场合：只支持个人公众账号，即不需要把公众账号保存到数据库中：
前往 `config/initializers/weixin_rails_middleware.rb`，
  
```ruby
config.weixin_token_string  = 'c06a2a40256fdeb47ff0c7cc'
config.weixin_secret_string = 'J92Eba24yRpG-s9LGYOA03FcnULHYFYs'
```
**weixin_token_string：**  微信Token值；

**weixin_secret_string：** 微信服务URL配置中，此值用来避免真正使用的Token值暴露在URL上，提高安全性。
  
默认情况下，在生成 `weixin_rails_middleware.rb`时，会使用`SecureRandom`自动生成 **weixin_token_string** 和 **weixin_secret_string** 的值

所以上述的例子，会生成如下的方案：

```ruby
URL：http://2e13a461.ngrok.com/weixin/J92Eba24yRpG-s9LGYOA03FcnULHYFYs
Token：c06a2a40256fdeb47ff0c7cc
```

## 路由

* 生成微信服务器URL
```ruby
weixin_engine.weixin_index_url(public_account.weixin_secret_key)
```

* 配置
 
```ruby
config.engine_path = "/" # 默认值
```
在你的项目的 `routes.rb` 中引用：
```ruby
mount WeixinRailsMiddleware::Engine, at: WeixinRailsMiddleware.config.engine_path
```
生成的效果：
* 默认情况，即不做任何的改动：
```ruby
http://2e13a461.ngrok.com/weixin/J92Eba24yRpG-s9LGYOA03FcnULHYFYs
```
* 配置后
`config.engine_path = "company_name"`， 那么生成的微信服务器URL是：
```ruby
http://2e13a461.ngrok.com/company_name/weixin/J92Eba24yRpG-s9LGYOA03FcnULHYFYs
```

* 举个生成微信服务URL与Token的例子：

`public_account` 是你保存的其中一个公众账号的实例：

`网站的地址为：` http://2e13a461.ngrok.com

`weixin_secret_key` 的值为 J92Eba24yRpG-s9LGYOA03FcnULHYFYs

`weixin_token` 的值为 c06a2a40256fdeb47ff0c7cc

`config.engine_path` 的值为默认值

则在`app/views/public_accounts/show.html.erb`中：

```ruby
URL：<%= weixin_engine.weixin_index_url(public_account.weixin_secret_key) %>
Token：<%= publiac_account.weixin_token %>
```

则会生成：

```html
URL：http://2e13a461.ngrok.com/weixin/J92Eba24yRpG-s9LGYOA03FcnULHYFYs
Token：c06a2a40256fdeb47ff0c7cc
```

即可复制使用到微信服务器配置中。

查看在线例子：https://github.com/lanrion/weixin_rails_middleware_example/blob/master/app/views/users/index.html.erb#L16

### 配置注意事项

> 注意： 第一种场合和第二种场合，只能任选一种，如果两种同时配置，会默认使用第二种场合。
> 路由配置属于可选配置，建议不要做更改。

### 业务逻辑实现

前往
```ruby
app/decorators/controllers/weixin_rails_middleware/weixin_controller_decorator.rb
```

里面已经做好了微信所有信息类型的逻辑判断，请在结合微信开发文档来使用。
查看在线例子：https://github.com/lanrion/weixin_rails_middleware_example/blob/master/app/decorators/controllers/weixin_rails_middleware/weixin_controller_decorator.rb