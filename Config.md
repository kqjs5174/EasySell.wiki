## 好的,完成了初始化,网页可以访问了,但是你还要进行进一步的初始化

# 第一步
### 进入Mcsm的页面,你需要一个管理员账号
### 找到右上角的个人资料按钮 点击他
<img width="220" height="95" alt="image" src="https://github.com/user-attachments/assets/4b3ce3a5-8552-4753-8e60-a22ee05f3903" />

### 弹出弹窗后,底部就是我们要的东西 APIKEY
<img width="536" height="736" alt="892db815e9ef23db9f499a741bdd9c8e" src="https://github.com/user-attachments/assets/45d74206-c6dc-4b3d-a9e8-ffea73937127" />

### 注意!!
#### **妥善保管 勤更换**
#### **妥善保管 勤更换**
#### **妥善保管 勤更换**
#### **妥善保管 勤更换**

### 这个东西很重要,不要告诉任何人

### 好的,现在复制他,然后粘贴到程序的配置文件
### 替换掉YOUR_API_KEY_HERE
<img width="615" height="133" alt="QQ_1778422366482" src="https://github.com/user-attachments/assets/75ac89b9-1343-4c91-aa15-3e83eb1189e2" />

### 同时把Mcsm的地址也写上去,替换https://panel.example.com:23333 注意是前端的地址,也就是网页
### 启动程序试试
### 注意看日志,如果出现:MCSM 面板Api状态: 可用 就代表成功了,但是我还是推荐你的Mcsm面板为最新版本
<img width="368" height="59" alt="image" src="https://github.com/user-attachments/assets/df5615a3-b1c5-49a8-896b-85a140c92eee" />

### 接下来配置Mcsm用户数据位置,也就是路径,这个配置用于登录
### 找到你的Mcsm的文件 里面应该包含了前端(web)和后端(daemon)文件夹
<img width="222" height="114" alt="image" src="https://github.com/user-attachments/assets/ebc34cd9-08d2-49e6-9ae3-b85b8b45b05e" />

### 路径应该在web的data的User 我的完整路径就是/opt/mcsmanager/web/data/User
### 写进配置文件的userDataPath
<img width="585" height="79" alt="2d4b1c1ca95fb9381943a2781f42c9d1" src="https://github.com/user-attachments/assets/63f7585f-9a75-42f7-8def-bbc044640586" />

### 我其实更希望Mcsm在api中显示加密密码,但是目前版本并没有

## 恭喜你! 完成了基础配置,接下来我们就要访问网页去了