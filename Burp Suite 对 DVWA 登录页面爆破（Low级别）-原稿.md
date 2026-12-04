# 【Web安全入门】Burp Intruder 爆破 DVWA 登录（Low）

标题：手把手｜Kali + Burp 爆破 Windows 上 DVWA 靶场

## 一、实验环境

- 靶机：Windows（XAMPP 运行 DVWA）
- 攻击机：Kali Linux（Firefox + Burp Suite）
- 安全等级：DVWA → Low（无 token 校验，适合新手）
- 目的：学会跨主机访问靶场、抓包、表单爆破、跑完字典后筛查返回结果

## 二、第一步：靶机 Windows 准备（截图点）

1. 打开 XAMPP Control Panel，启动 Apache、MySQL

2. Windows 打开 cmd，执行 `arp -a` 或者 `ipconfig`，拿到 Windows 靶机 IP（例：192.168.56.138）

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204195049408.png" alt="image-20261204195049408" style="zoom: 67%;" />

3. 确认 DVWA 可以在 Windows 本机浏览器正常打开

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204195320473.png" alt="image-20261204195320473" style="zoom:50%;" />

   

4. 因为是测试环境，所以需要关掉靶机的防火墙，方便后续访问

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204211113240.png" alt="image-20261204211113240" style="zoom: 67%;" />





## 三、第二步：Kali 访问靶机（截图点）

1. 打开 Kali 的 Firefox 浏览器

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204195110148.png" alt="image-20261204195110148" style="zoom:50%;" />

1. 地址栏输入靶机 Windows 的 IP，例如 `http://192.168.56.138/dvwa`
2. 成功进入 DVWA 登录页面，说明网络通了
3. 进入 DVWA 页面，登录，把安全等级设置为 Low

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204195155177.png" alt="image-20261204195155177" style="zoom: 50%;" />

4.进入这里就可以开始第一关啦

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204195505082.png" alt="image-20261204195505082" style="zoom:50%;" />

## 四、火狐浏览器代理配置（截图点 1：代理设置界面）

1. 打开 Kali 自带 Firefox，点右上角三条横线菜单 → **设置**

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204200425816.png" alt="image-20261204200425816" style="zoom:50%;" />

2. 在设置页面顶部搜索框直接搜 `代理`，或者往下翻到【常规】→【网络设置】，点旁边的 **设置…** 按钮

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204200450878.png" alt="image-20261204200450878" style="zoom:50%;" />

3. 弹出连接设置窗口，选择：**手动代理配置**

4. 填写：

   - HTTP 代理：`127.0.0.1`，端口：`8080`

   - > 踩坑提示：代理地址优先填写 `127.0.0.1`；如果 Burp 仅监听环回地址，填写本机网卡 IP 会导致代理连接失败。

   - <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204200621384.png" alt="image-20261204200621384" style="zoom: 67%;" />

   - 勾选：**将此代理服务器用于所有协议**（HTTPS 也走这个代理）

   - “不使用代理” 这一栏：**先清空**（本次靶场是内网 IP，防止被跳过抓不到包）

5. 点击【确定】保存代理配置。

## 四、第三步：Burp 抓登录数据包（截图点）

1. ### Kali 中 Burp Suite 安装说明

   新版 Kali 镜像一般自带 Burp Suite Community 社区版，先检测是否已安装： 打开终端，输入命令：

   ```
   burpsuite
   ```

   如果可以正常弹出 Burp 界面，代表已经安装完成，直接使用即可；如果提示命令不存在，再选择下面两种方式安装。

   #### 方式1：apt 源安装（稳定省心，推荐）

   ```
   sudo apt update
   sudo apt install burpsuite -y
   ```

   - 优点：命令简单，自动适配系统环境，满足 DVWA 爆破实验完全够用
   - 缺点：版本不一定是官网最新版
   - 启动：终端输入 `burpsuite`

   #### 方式2：官网手动下载最新社区版

   1. 访问官网：https://portswigger.net/burp/communitydownload，选择 Linux 版本下载 `.sh` 安装脚本
   2. 进入下载目录，执行安装命令：

   ```
   cd ~/Downloads
   chmod +x burpsuite_community_linux_*.sh
   ./burpsuite_community_linux_*.sh
   ```

   1. 根据图形向导完成安装

   - 优点：获取最新版本
   - 缺点：安装包体积较大，依赖网络

   > 踩坑提示：优先检测是否自带；安装包务必从官网获取，不要使用第三方网盘资源，避免捆绑恶意程序。

2. Burp 开启 Intercept 拦截

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204200936493.png" alt="image-20261204200936493" style="zoom: 67%;" />

3. 然后会弹出一个面板，一路绿灯

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204201532386.png" alt="image-20261204201532386" style="zoom:67%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204201601593.png" alt="image-20261204201601593" style="zoom:67%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204201610552.png" alt="image-20261204201610552" style="zoom: 67%;" />

1.点击Proxy，切换到抓包页面，再点击HTTPhistory页面

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204201655085.png" alt="image-20261204201655085" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204201831671.png" alt="image-20261204201831671" style="zoom:50%;" />

1. 
2. 再切换回火狐 DVWA 登录框随便填账号(例如：111) 密码(例如：111)，点登录

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204202044769.png" alt="image-20261204202044769" style="zoom: 50%;" />

1. 回到Burp 抓到 POST 登录包，可以明显看到我们输入的账号密码，被明文显示在这里
2. 看懂表单参数：`username`、`password`、`Login`、`user_token(LOW这里暂时没有)`

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204202239869.png" alt="image-20261204202239869" style="zoom: 50%;" />

1. 右键数据包 → Send to Intruder，然后前往Intruder页面

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204202521672.png" alt="image-20261204202521672" style="zoom:50%;" />

## 五、第四步：Intruder 爆破配置（截图点）

1.用鼠标选中密码位置后，点击Add$

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204202927168.png" alt="image-20261204202927168" style="zoom: 67%;" />

1. 因为是需要 `username` 和 `password` 两个位置添加 §，所以点击上面的下拉列表选中Cluster bomb attack

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203057967.png" alt="image-20261204203057967"  />

2.同样操作，选取password位置，点击Add$添加

![image-20261204203211168](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203211168.png)

3.点击第一个username位置，再点击右边load，上传本地的字典

![image-20261204203331021](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203331021.png)

4.选择打开，就可以把本地存储的用户名字典都导入

![image-20261204203438228](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203438228.png)

5.先上传几个测试，因为免费版有最大请求限制1/s一次，所以多了需要几个小时，这里用少量演示

![image-20261204203523729](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203523729.png)

6.密码password同理，上传本地字典

![image-20261204203659546](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203659546.png)

7.配置好之后，点击 Start attack 开始跑字典

![image-20261204203739167](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203739167.png)

注.这个就是免费版限速提示

Burp Intruder Burp Suite 社区版内置的是 Intruder 演示版本，部分功能被禁用，爆破攻击会进行时间限速。 如需完整版功能，可以访问 PortSwigger 官网了解 Burp Suite 专业版。

![image-20261204203835642](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204203835642.png)

8.这里会开2个窗口，选中2.intrude attack就行（坑点：这里没有开启提升，笔者泪目，半天不知道怎么运行）

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204204039091.png" alt="image-20261204204039091" style="zoom:50%;" />



## 六、第五步：跑完字典，筛查返回结果（重点）

1.等跑完，这里是90，也就是发送90次匹配，账号密码交叉验证这样子。

![image-20261204204413529](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204204413529.png)

2.查看密码对是否成功

​	方法一：状态码判断

- `302` 重定向：很多网站登录成功会跳转，是非常典型的成功信号
- 误区：Status Code 全是 200，**200 只是服务器正常返回页面，不等于登录成功**

![image-20261204210404903](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204210404903.png)

​	方法二：通过长度（Length / Response received）判断，一般登录成功的页面返回字段可能最多，也可能最少，可以拿去登录看看

原理：登录成功和失败返回的网页体积不一样

1. 直接点击列表表头 `Response received` 排序，单独挑出长度不一样的那一条
2. 缺点：个别场景长度碰巧一样，不能单独作为唯一依据

![image-20261204210711409](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204210711409.png)

​	方法三：如果有能够正常登录的账号，可以先登录看看返回什么内容，然后点击下面的输入框，输入返回提示这里是 Welcome，示例是2个账号密码，第一个没命中，第二命中了，就会显示1match

- 成功特征：`Welcome`、`Login successful`、`You have logged in`、`DVWA`、`set-cookie`（出现登录后的 Cookie 经常代表成功）
- 失败特征：`incorrect`、`wrong`、`failed`、`Invalid`、`Username and/or password`

![image-20261204205753447](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204205753447.png)

Burp 操作方式：

- 手动：点开这条请求，切换到 `Response`，Ctrl+F 搜索文字
- 自动标记：在 Intruder → Settings → Grep - Match，填入成功关键词，跑出来会自动打勾

![image-20261204205211699](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204205211699.png)

![image-20261204205218523](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204205218523.png)

4.拿到疑似准确的账号密码后，回到 Kali 火狐手动登录验证

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261204210845612.png" alt="image-20261204210845612"  />

## 七、踩坑记录

1. 找不到靶机 IP：Windows 用 `ipconfig` 查看，不要记错
2. 访问不通：检查防火墙、是不是同一个网段
3. Medium/High 级别不要直接爆破：token 会动态刷新，包全部失效
4. Cluster bomb 是笛卡尔积，字典大跑的很慢

## 八、实验小结

本次实验使用 Kali + Burp Suite 对 Windows XAMPP 搭建的 DVWA（Low 级别）登录表单进行爆破，完整练习了跨网段靶场访问、火狐代理配置、HTTPS 证书导入、抓包、Intruder 爆破配置以及结果甄别。

1. 代理的作用是把浏览器流量转发给 Burp，方便拦截修改数据包；火狐默认无代理，代理地址优先使用 `127.0.0.1`。
2. Burp 社区版的 Intruder 为演示版，存在限速、部分功能受限，做基础靶场学习完全够用。
3. 不要依靠 HTTP 状态码判断登录结果，DVWA 登录成功与失败都返回 200。甄别爆破结果优先顺序：响应关键词匹配 > 302 重定向 > Cookie 变化 > 响应长度 > 响应时间。
4. Low 级别没有对 CSRF Token 做校验，适合入门练习；Medium、High 级别存在动态 Token 校验，直接爆破会失效。
5. 表单爆破只是安全测试手段，仅限自己授权的靶场练习，禁止对未授权网站进行渗透测试。