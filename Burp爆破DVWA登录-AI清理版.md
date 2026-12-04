# 【Web 安全入门】Burp Intruder 爆破 DVWA 登录（Low 级别）

> 手把手｜用 Kali + Burp Suite 爆破跑在 Windows 上的 DVWA 靶场

## 一、实验环境

| 角色 | 配置 |
| --- | --- |
| 靶机 | Windows，XAMPP 运行 DVWA |
| 攻击机 | Kali Linux（Firefox + Burp Suite） |
| 安全等级 | DVWA → Low（无 token 校验，适合新手） |
| 目标 | 跨主机访问靶场 → 抓包 → 表单爆破 → 跑完字典后筛查结果 |

## 二、靶机 Windows 端准备

1. 打开 XAMPP Control Panel，启动 Apache 和 MySQL。

2. 打开 cmd，执行 `ipconfig`，记下 Windows 靶机 IP，本例为 `192.168.56.138`。

   ![用 ipconfig 查看靶机 IP](images/image-20261204195049408.png)

3. 先在 Windows 本机浏览器确认 DVWA 能正常打开，排除靶场自身的问题。

   ![Windows 本机访问 DVWA](images/image-20261204195320473.png)

4. 保证后续跨主机访问不被拦截。练习时可以临时关闭防火墙；更规范的做法是保留防火墙，只放行 Apache 所需的 80、443 端口（MySQL 3306 仅本机调试用，不必对外放开）。

   ![关闭 Windows 防火墙](images/image-20261204211113240.png)

## 三、Kali 访问靶机

1. 打开 Kali 自带的 Firefox。

   ![Kali 的 Firefox](images/image-20261204195110148.png)

2. 地址栏输入靶机 IP，例如 `http://192.168.56.138/dvwa`。

3. 能打开 DVWA 登录页，说明两台机器网络已经通了。

   ![DVWA 登录页面](images/image-20261204195155177.png)

4. 用 DVWA 默认账号登录（用户名 `admin`，密码 `password`），进入左侧菜单 **DVWA Security**，把安全等级设为 Low。

   ![将 DVWA Security 设为 Low](images/image-20261204195505082.png)

## 四、火狐浏览器代理配置

1. 点右上角三条横线菜单 → **设置**。

   ![Firefox 菜单](images/image-20261204200425816.png)

2. 在设置页搜索框里直接搜「代理」，或翻到【常规】→【网络设置】，点旁边的 **设置…**。

   ![常规 - 网络设置](images/image-20261204200450878.png)

3. 弹出连接设置窗口，选择 **手动代理配置**。

   ![手动代理配置](images/image-20261204200621384.png)

4. 填写代理参数：

   - HTTP 代理：`127.0.0.1`，端口：`8080`
   - 勾选 **也将此代理用于 HTTPS**，让 HTTPS 流量同样走 Burp
   - 「不使用代理」这一栏先清空，本次靶场是内网 IP，留着会被跳过、抓不到包

   > **踩坑提示**：代理地址优先填 `127.0.0.1`。如果 Burp 只监听环回地址，填本机网卡 IP 反而连不上代理。

5. 点【确定】保存。

## 五、Burp 抓登录数据包

### 5.1 安装 Burp Suite

新版 Kali 一般自带 Burp Suite Community，先在终端确认有没有：

```bash
burpsuite
```

能弹出界面就直接用；提示命令不存在，再从下面两种方式里选一个。若终端命令找不到，也可以直接从 Kali 应用菜单里搜 "Burp Suite" 启动。

**方式一：apt 源安装（推荐）**

```bash
sudo apt update
sudo apt install burpsuite -y
```

- 优点：命令简单，自动适配系统环境，做 DVWA 爆破完全够用
- 缺点：版本不一定是官网最新
- 启动：终端输入 `burpsuite`，或从应用菜单启动

**方式二：官网手动下载社区版**

1. 打开 <https://portswigger.net/burp/communitydownload>，下载 Linux 版安装脚本（`.sh`）
2. 进入下载目录，先 `ls` 核对实际文件名，再执行：

```bash
cd ~/Downloads
ls -l BurpSuiteCommunity*.sh
chmod +x BurpSuiteCommunity*.sh
./BurpSuiteCommunity*.sh
```

3. 按图形向导完成安装

- 优点：能拿到最新版本
- 缺点：安装包大，吃网络

> **踩坑提示**：先检测系统是否自带，别急着装；安装包务必从官网获取，第三方网盘的「绿色版」常带捆绑程序。

### 5.2 首次启动与抓包

1. 第一次启动 Burp 会弹出配置向导，一路 Next 即可，不用改。

   ![Burp 初始向导 1](images/image-20261204201532386.png)

   ![Burp 初始向导 2](images/image-20261204201601593.png)

   ![Burp 初始向导 3](images/image-20261204201610552.png)

2. 切换到 **Proxy → Intercept**，点 **Intercept is off** 使其变成 **Intercept is on**。

   ![开启 Intercept](images/image-20261204200936493.png)

3. 点 **Proxy**，切到 **HTTP history**，这里记录所有经过代理的请求。

   ![Proxy - HTTP history](images/image-20261204201655085.png)

   ![HTTP history 列表](images/image-20261204201831671.png)

4. 回到火狐的 DVWA 登录框，账号密码随便填（例如 `111` / `111`），点登录。

   ![随便填账号密码登录](images/image-20261204202044769.png)

5. 回到 Burp，能看到抓到的 POST 登录包，账号密码明文躺在参数里。

   ![抓到的 POST 登录包](images/image-20261204202239869.png)

6. 看懂表单参数：`username`、`password`、`Login`，Low 级别这里没有 `user_token`。

7. 右键数据包 → **Send to Intruder**，然后切到 Intruder 页面。

   ![发送到 Intruder](images/image-20261204202521672.png)

## 六、Intruder 爆破配置

### 6.1 准备本地字典

本次练习用的字典放在 Kali 桌面的 `password` 文件夹里，路径为 `~/桌面/password/`（即 `/home/kali/桌面/password/`），里面共三个文件：

- `username.txt`：用户名字典，对应 Payload 1
- `user.txt`：备用用户名字典
- `password.txt`：密码字典，对应 Payload 2

![本地字典目录](images/image-20261204212954-dict.png)

> 命令行查看/核对字典内容（目录名是中文「桌面」，路径要加引号）：

```bash
ls -l ~/桌面/password/
cat ~/桌面/password/username.txt
cat ~/桌面/password/password.txt
```

> 补充：Kali 自带大字典在 `/usr/share/wordlists/`，常用的 `rockyou.txt` 默认是压缩包，需先解压：
>
> ```bash
> sudo gunzip /usr/share/wordlists/rockyou.txt.gz
> ```
>
> 社区版有每秒 1 次的请求限制，学习阶段先从上面的小字典里挑少量条目跑通流程，别急着上 rockyou。

### 6.2 标记爆破位置

1. 先在请求体里选中 `username` 后面的参数值，点右侧 **Add §**，给用户名加上 payload 标记（这是 Payload 1）。

   ![给用户名位置加 §](images/image-20261204203211168.png)

2. 再选中 `password` 后面的参数值，点 **Add §**，给密码加上 payload 标记（这是 Payload 2）。

   ![给密码位置加 §](images/image-20261204202927168.png)

3. 因为要同时跑 `username` 和 `password` 两个位置，顶部攻击类型下拉选 **Cluster bomb**（笛卡尔积交叉组合）。

   ![选择 Cluster bomb](images/image-20261204203057967.png)

   > **分支提示**：如果已经知道用户名（比如已知是 `admin`），只需要爆密码，攻击类型改成 **Sniper**，只给密码位置加 § 即可，不用跑笛卡尔积，效率高很多。

### 6.3 加载字典并启动

1. 切到 Payload 1（用户名位置），点右侧 **Load**，加载本地用户名字典 `~/桌面/password/username.txt`。

   ![Payload 区 Load 字典](images/image-20261204203331021.png)

   ![选择字典文件](images/image-20261204203438228.png)

2. 先放少量条目测试。社区版有每秒 1 次的请求限制，字典一大就得跑几个小时，学习阶段没必要。

   ![先少量测试](images/image-20261204203523729.png)

3. 切到 Payload 2（密码位置），同样点 **Load**，加载密码字典 `~/桌面/password/password.txt`。

   ![加载密码字典](images/image-20261204203659546.png)

4. 配置完成，点 **Start attack** 开始跑。

   ![Start attack](images/image-20261204203739167.png)

   跑起来会先弹一个提示，这就是社区版的限速通知。

   ![社区版限速提示](images/image-20261204203835642.png)

   > Burp Suite 社区版内置的 Intruder 是演示版，部分功能受限、爆破会限速。需要完整功能得用专业版，官网可以了解授权方式。

5. 弹窗里会列出两个窗口选项，选下面那个 **Intruder attack** 才进得去。

   ![选择 Intruder attack 窗口](images/image-20261204204039091.png)

   > **踩坑**：点了 Start attack 却看不到结果，先别急着重试——攻击结果窗口可能被挡在 Burp 主窗口后面，切到弹出的 **Intruder attack** 窗口即可。

## 七、跑完字典，筛查返回结果

1. 等进度跑完，这里显示 90，代表一共发了 90 次请求，是账号字典和密码字典的交叉组合数。

   ![90 次请求跑完](images/image-20261204204413529.png)

2. 接下来判断哪一组账号密码是对的，常见三种方法。

**方法一：看状态码（DVWA 场景参考价值有限）**

- 注意：**DVWA 的登录成功和失败返回的都是 `200`**，不要看到 200 就以为登录成功；200 只代表服务器正常返回了页面。
- `302` 重定向是其他多数站点登录成功后的典型跳转信号，但 DVWA Low 不走这套，不能拿 302 来判断 DVWA 的结果。

![按状态码查看请求](images/image-20261204210404903.png)

**方法二：看响应长度**

原理是登录成功和失败返回的页面体积不一样。

1. 点列表表头 **Length**（响应长度）排序，把长度明显不同的那几条挑出来（注意 `Response received` 列是响应时间，不是长度，别点错）
2. 缺点：有的场景长度碰巧相同，不能当作唯一依据

![按响应长度排序](images/image-20261204210711409.png)

**方法三：关键词匹配（最准）**

先用已知账号（如 `admin / password`）正常登录一次，看返回内容里出现什么词，再拿这些词去比对爆破结果。

- 成功特征：`Welcome`、`Login successful`、`You have logged in`、`DVWA`
- 失败特征：`incorrect`、`wrong`、`failed`、`Invalid`、`Username and/or password`
- 补充：失败响应同样会下发 `PHPSESSID`，**不能一见 Set-Cookie 就判定成功**；要看登录前后 Session 是否绑定了已认证身份。

![关键词匹配结果，命中显示 1 match](images/image-20261204205753447.png)

Burp 里的两种用法：

- 手动：点开某条请求，切到 `Response`，Ctrl+F 搜关键词
- 自动标记：Intruder → **Settings → Grep - Match**，填入成功关键词，跑完会自动打勾

![Grep - Match 设置](images/image-20261204205211699.png)

![自动打勾的结果](images/image-20261204205218523.png)

3. 拿到疑似正确的账号密码，回到 Kali 的 Firefox 手动登录验证一遍，确认无误。

   ![手动登录验证结果](images/image-20261204210845612.png)

## 八、踩坑记录

1. 找不到靶机 IP：Windows 上用 `ipconfig` 看，别记错网卡（`arp -a` 查的是邻居表，看不到本机 IP）。
2. 访问不通：先查防火墙是否放行 80/443 端口，再确认两台机器在同一个网段。
3. 别对 Medium / High 级别直接爆破：
   - Medium：返回包里带 `user_token`，且密码错误时 token 会刷新；
   - High：每次请求都携带动态 token；
   - Impossible：额外有账号锁定和响应延时，纯爆破不可行。
4. Cluster bomb 是笛卡尔积，字典一大速度断崖式下跌，先小规模验证思路。

## 九、实验小结

本次用 Kali + Burp Suite 对 Windows XAMPP 搭建的 DVWA（Low 级别）登录表单做爆破，完整走了一遍跨主机访问靶场、火狐代理配置、抓包、Intruder 配置和结果甄别的流程。

1. 代理的作用是把浏览器流量转给 Burp，方便拦截和修改数据包。火狐默认没有代理，地址优先填 `127.0.0.1`。
2. Burp 社区版的 Intruder 是演示版本，有限速、部分功能受限，但做基础靶场练习完全够用。
3. 别拿 HTTP 状态码判断 DVWA 登录结果，DVWA 成功失败都返回 `200`。甄别优先级：关键词匹配 > 响应长度 > Cookie 会话绑定 > 状态码 / 响应时间。
4. Low 级别不校验 CSRF Token，适合入门；Medium、High 有动态 Token，Impossible 还有锁定和延时，直接爆破必然失效。
5. 表单爆破只是安全测试手段，仅限自己授权范围内的靶场练习，禁止对未授权站点做渗透测试。
