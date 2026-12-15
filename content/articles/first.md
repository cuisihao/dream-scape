+++
title = 'linux系统安装elasticsearch'
date = 2024-07-11T10:50:31+08:00
draft = false
tags= ['LINUX']
+++

第一： 下载elasticsearch
官网：https://www.elastic.co/cn/
下载完成后上传到linux服务器上;
<font color="red">注意:root角色没有办法启动es，所以需要先在linux上创建一个用户</font>
![](/images/微信截图_20240701101600.png)
我这里创建admin用户。
`useradd 用户名`
`passwd 用户名 #设置用户名的密码`
创建用户后，会在home文件夹下自动创建admin的文件夹。
![](/images/微信截图_20240701100048.png)

`Elasticsearch在linux下使用命令sh elasticsearch start，按键ctrl+c的时候程序就会stop掉，如何将程序在后台启动呢？`

    需要使用:./elasticsearch -d

<font color="red">切记这里需要切换linux登录者账号，不可在root角色运行es否则报错</font>
![](/images/微信截图_20240709131854.png)
切换到admin用户继续运行./elasticsearch -d 报错 提示我们权限不够
![](/images/微信截图_20240709132022.png)
我们给admin账户加上权限`chmod +x bin/elasticsearch`再执行命令
然后执行`ps aux|grep elasticsearch可以查看是否启动`
![](/images/微信截图_20240709132251.png)
启动成功之后我们通过ip加端口访问es
![](/images/微信截图_20240709132436.png)
到此 es已经成功运行了