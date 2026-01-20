# 首次启动请访问3000端口
****应该可以看到一个登录页面****

<img width="441" height="621" alt="b39524d829a842eaa4f7c11d1a92596c" src="https://github.com/user-attachments/assets/9aa29380-efa8-42c1-aaae-6346ddaa69b9" />


但是在这之前你还****不能开放****这个网页

如果你想使用mcsm用户名验证的话
# 管理后台
将网页后缀替换成/root
# <img width="197" height="48" alt="f8b72b86b2650701c7e87af29e948634" src="https://github.com/user-attachments/assets/704de191-7207-4794-a14f-d928a41f6e3b" />
看到此页面代表成功进入

<img width="531" height="470" alt="6e404811c954e7a084dc27b7f4313887" src="https://github.com/user-attachments/assets/f381cfae-7e50-461e-aa04-208af8768da6" />

密码默认是admin123456 
> 在配置文件中的  
`"rootAdmin": {`段中

# mcsm对接

****点击“MCSM对接选项”****
* 面板地址 (mcsm.panelUrl) 前端!! 不是后端
* MCSM API Key (mcsm.apiKey) 拥有管理员权限的api key 
* 守护进程 ID (mcsm.daemonId) 并不是必填 为以后做新功能做预留
* 用户数据路径 (mcmcsm存放用户数据的路径

<img width="447" height="486" alt="71d7f19506e3b24d84ffdbaf7dd7160a" src="https://github.com/user-attachments/assets/7b8cd6ff-b7c0-4dee-8b27-9ccc24dd3448" />
里面有很多json的就是了

Linux默认在/opt/mcsmanager/web/data/User


# 如果你都完成了
# 恭喜你完成对接!
# 请重启
# 现在用户注册时只能使用已经存在的用户名
<img width="399" height="824" alt="d3b71921939b8d6226cde5df202b2a13" src="https://github.com/user-attachments/assets/dff2c60a-c27a-44b8-a80d-7153fc01e99a" />

# 通过bcrypt来验证密码功能(未完成)