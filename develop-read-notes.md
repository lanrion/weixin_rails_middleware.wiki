1, `weixin_token`, `weixin_secret_key`这两个字段，请不要让用户去填写，自动生成即可。

2, `weixin_token`,`weixin_secret_key`这两个字段, 一旦生成后，不提供修改，只提供显示。
 
3，沙盒测试 http://mp.weixin.qq.com/debug/cgi-bin/sandboxinfo?action=showinfo&t=sandbox/index 测试时，连续点击来 **提交接口配置信息** ， 提交成功的机率比较大。个人经验。

4，微信偶尔会SB式的重复发送GET请求，但不会带上 `:signature, :timestamp, :nonce, :echostr` 这三个参数，这个问题应该是微信服务器的原因。