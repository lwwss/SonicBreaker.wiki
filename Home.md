Welcome to the SonicBreaker wiki!
用途：
一款Cloudflare Partner套件（PHP），用了ThinkPHP和OneThink框架；
用框架的原因是之后打算在这玩意儿上再长一点别的东西出来，比方说……对接已有的用户系统（当然实际上这就变成了用户域名“托管”在我的账号下面了）等等。

部署方法：
1. 安装PHP、MySQL环境；
2. 从GitHub上下载源代码https://github.com/AxelPanda/SonicBreaker/archive/master.zip，丢到你的服务器上；
3. 编辑Application/Home/Controller/CFController.class.php中的'your_Cloudflare_Partner_host_key'为你的Host_Key；
4. 使用浏览器访问（第一次访问会运行安装向导，这个是由OneThink搞定的）；
5. 使用后台改改网站标题啊啥的。

使用说明：
1. 浏览器访问，会跳转到登录界面；
2. 使用已有的Cloudflare账号密码登录，或者使用新的邮箱注册一个；
3. 首次使用请添加新域名；
4. 域名列表处可以查看已添加的域名和删除指定的域名；
5. 进入某一域名可以查看已托管的Cloudflare CDN记录，也可以添加新记录、修改和删除已有记录。

因为文件比较多，为了减少代码安全性的疑虑，另提供独立安装版本，下载压缩包https://github.com/AxelPanda/SonicBreaker/blob/master/SonicBreaker_standalone.zip并解压到OneThink安装根目录下即可，部署和使用方法相同。
