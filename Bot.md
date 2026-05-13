# 面板自带QQ群Bot功能,下面教如何开启

## 第一步
### 你需要一个onebot v11协议的框架个人推荐NapCat
### 链接:https://napneko.github.io

### 当然,只要是同一个协议就好
### 下面拿NapCat做例子框架

### 确保你的框架已经登录QQ,


### NapCat首页
<img width="1005" height="734" alt="868efe6bd10053f2cdd3e85276bfc70b" src="https://github.com/user-attachments/assets/ba73922c-9e73-4c0f-a43f-ad1f136f35fc" />

### 找到侧边栏 点击网络配置
<img width="223" height="171" alt="4a6e48c5194589b6d44662f06c735332" src="https://github.com/user-attachments/assets/ca7a0505-ede2-4a93-959f-760f494835e5" />

### 在新的页面左上角点击新建按钮
<img width="555" height="306" alt="c76638f0388a7712122f3c9d65e46f1e" src="https://github.com/user-attachments/assets/953176d4-7e9f-45ba-9273-72c3231a1a68" />

### 选择Websocket服务器
<img width="309" height="250" alt="d943d65e043551ea90ab084123314cff" src="https://github.com/user-attachments/assets/828d0735-6581-4545-8706-5ee11c16c3f7" />

### 在弹窗中打开 "开启" 选项,然后名字随便定,端口没占用就好
### Host输入框127.0.0.1代表只在本地开放,只允许本地访问,可以不设置Token
### 0.0.0.0代表允许所有人访问,强制设置Token
<img width="625" height="750" alt="99f1efa57a9aea2e8a5d6ac807a58e5b" src="https://github.com/user-attachments/assets/45f0559b-f540-43e0-9a39-a18232eb424f" />

### 最后点击保存即可

### 好的,假设我的服务开在本地,我设置为127.0.0.1 设置Token为gfsdjfh
### 打开EasySell项目底下的配置文件(config.yml)
### 找到 onebot: 段
<img width="262" height="99" alt="4632f074995ef8b3c2ba34ebe0361406" src="https://github.com/user-attachments/assets/323a6dd0-717d-4e15-af90-7c0305fb2b54" />

### 先把enabled改为true
<img width="256" height="57" alt="ffed920df8d69ac54352b3fac98d9017" src="https://github.com/user-attachments/assets/f7cfbe1c-6fdb-417f-95f7-f8177b9c8662" />

### ws_url写你的ip+端口 我的开放在本地的3034端口就是127.0.0.1:3034
### access_token: 写你的Token,如果没有可以留空
### target_group: 写你的QQ群号,机器人的账号必须已经加了这个群聊,目前不支持多群聊
### verify_timeout: 120 是连接超时的时间,没有特殊需求可以不用改

### 现在启动程序
### 看日志的连接是否成功
<img width="476" height="196" alt="e5bbf4e6cb51317cc3990e8e78ae252a" src="https://github.com/user-attachments/assets/062be5f6-c719-4307-9f0d-21f7564b4102" />
