# Windows系统搭建DVWA靶场完整教程(含2种方案)

> 免责声明：本文仅用于本地靶场网络安全学习，严禁对任何未授权网站、系统进行渗透测试，遵守《网络安全法》 标题可选：Windows搭建DVWA靶场｜从零开始，踩坑记录

## 环境说明

操作系统：Windows10  

推荐集成环境：**XAMPP**，一键集成 Apache + PHP + MySQL，不用单独配置环境

新手首选 靶场：DVWA（Damn Vulnerable Web Application）

浏览器：Google浏览器

虚拟机：VMware17Pro

> 注意：DVWA对PHP版本有要求，推荐选择 PHP 5.6 版本，高版本PHP会出现大量报错！

## 一、下载XAMPP（phpStudy）

官网：https://www.apachefriends.org 下载Windows版，正常安装，一路下一步。 安装完成打开XAMPP，启动两个服务：

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202205638454.png" alt="image-20261202205638454" style="zoom: 33%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202210749558.png" alt="image-20261202210749558" style="zoom: 67%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202210757507.png" alt="image-20261202210757507" style="zoom: 67%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211130557.png" alt="image-20261202211130557" style="zoom:67%;" />

![image-20261202211137486](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211137486.png)

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211252725.png" alt="image-20261202211252725" style="zoom:67%;" />

- <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211347788.png" alt="image-20261202211347788" style="zoom: 50%;" />
- Apache
- MySQL 端口默认 80、3306，看端口：Apache 默认 80，MySQL 默认 3306；如果 80 被占用，可以在 Apache 的 config 里修改 httpd.conf 改端口

## 二、放入 DVWA 源码

1. Github 地址：https://github.com/digininja/DVWA 两种方案：
   1. 能访问 GitHub：直接下载 ZIP 压缩包
   2. GitHub 打不开：找国内镜像包下载
2. 解压，把整个 DVWA 文件夹放到 XAMPP 的网站根目录： `C:\xampp\htdocs\DVWA`

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211919153.png" alt="image-20261202211919153" style="zoom: 50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211944810.png" alt="image-20261202211944810" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202211949767.png" alt="image-20261202211949767" style="zoom:50%;" />

> 注意：不要多层嵌套，不能是 `htdocs\DVWA\DVWA`

## 方案一：使用 root 账号（XAMPP 默认 root 无密码）

进入目录：`C:\xampp\htdocs\DVWA\config`

1. 复制 `config.inc.php.dist`

2. 粘贴，重命名副本为 `config.inc.php`

3. 用记事本 / Notepad++ 打开 `config.inc.php`

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202213226447.png" alt="image-20261202213226447" style="zoom: 50%;" />

找到下面这一段，修改数据库信息：

![image-20261202221937219](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202221937219.png)

```
$_DVWA[ 'db_server' ]   = getenv('DB_SERVER') ?: '127.0.0.1';
$_DVWA[ 'db_database' ] = getenv('DB_DATABASE') ?: 'dvwa';
$_DVWA[ 'db_user' ]     = getenv('DB_USER') ?: 'root';
$_DVWA[ 'db_password' ] = getenv('DB_PASSWORD') ?: '';
$_DVWA[ 'db_port' ]     = getenv('DB_PORT') ?: '3306';
```

👉 XAMPP 里 MySQL 默认账号 root，**默认密码是空！** 不要填 root，这里留空，这是 XAMPP 最容易踩的坑！

## 四、创建 dvwa 数据库

1. XAMPP 控制面板，点 MySQL 旁边的 `Admin`，会自动打开 phpMyAdmin

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202213449363.png" alt="image-20261202213449363" style="zoom: 67%;" />

2. 左侧【新建数据库】，数据库名称填写：`dvwa`，排序规则选 `utf8mb4_general_ci`，创建。

   <img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202213508936.png" alt="image-20261202213508936" style="zoom: 67%;" />



### 方案二：新建 dvwa 专用数据库用户（推荐，下面附带 SQL 建库教程）

> 适用场景：不想直接用 root 账号连接 DVWA，单独新建 dvwa 专用数据库账号（更规范，新版 DVWA 默认配置里自带 dvwa 用户）

#### 操作步骤

1. XAMPP 控制面板，启动 MySQL，打开 XAMPP Shell
2. 登录 MySQL（我们刚刚已经把 root 密码设置为`111`）

```
mysql -u root
```

1. 依次执行下面 4 条 SQL 语句，直接复制运行

```
-- 创建dvwa数据库账号，密码 p@ssw0rd
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';

-- 给dvwa账号授予dvwa库下全部权限
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';

-- 刷新权限，立即生效
FLUSH PRIVILEGES;

-- 如果dvwa数据库不存在，则创建，字符集utf8mb4
CREATE DATABASE IF NOT EXISTS dvwa CHARACTER SET utf8mb4;
```

1. 执行完毕，输入 `exit;` 退出 mysql

#### ✅ 对应修改 DVWA config.inc.php 配置(一般不用修改,改数据库即可)

```
$_DVWA[ 'db_server' ]   = getenv('DB_SERVER') ?: '127.0.0.1';
$_DVWA[ 'db_database' ] = getenv('DB_DATABASE') ?: 'dvwa';
$_DVWA[ 'db_user' ]     = getenv('DB_USER') ?: 'dvwa';
$_DVWA[ 'db_password' ] = getenv('DB_PASSWORD') ?: 'p@ssw0rd';
$_DVWA[ 'db_port' ]     = getenv('DB_PORT') ?: '3306';
```

> 这里 user 是`dvwa`，密码是`p@ssw0rd`，和 SQL 里一一对应！

#### 💡知识点 & 坑说明（写进博客）

1. 两种方案对比

- 方案 A：直接用 root 账号连接（简单，适合学习靶场）
- 方案 B：新建独立 dvwa 用户（规范写法，生产环境不推荐直接使用 root 对接 web 程序，新版 DVWA 默认就是 dvwa 用户）

1. 报错排查

- 提示用户已存在：可以先删除旧用户 `DROP USER 'dvwa'@'localhost';`
- 字符集设置 utf8mb4：支持完整中文、emoji，避免乱码

1. 权限说明：`dvwa.*` 代表**dvwa 这个数据库里面所有表**，不是全部数据库

## 五、访问 DVWA 初始化页面

浏览器访问：

```
http://127.0.0.1/DVWA
```

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202213736254.png" alt="image-20261202213736254" style="zoom:50%;" />

## 六、登录 DVWA

默认账号：`admin` 默认密码：`password` 登录后左侧菜单 `DVWA Security`，切换安全等级：Low / Medium / High / Impossible 我们练习 Brute Force 暴力破解，优先 Low 级别。

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214155431.png" alt="image-20261202214155431" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214206036.png" alt="image-20261202214206036" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214211968.png" alt="image-20261202214211968" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214217394.png" alt="image-20261202214217394" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214226399.png" alt="image-20261202214226399" style="zoom:50%;" />

<img src="C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20261202214240511.png" alt="image-20261202214240511" style="zoom:50%;" />

## 七、XAMPP 专属高频坑点

1. ❌ 数据库密码填错！ XAMPP 的 MySQL root 默认是空密码，很多人习惯填 root，直接数据库连接失败。
2. ❌ 文件夹名字、路径带中文、空格 路径全程英文，不要中文文件夹。
3. ❌ 虚拟机 Kali 访问 Windows 上的 DVWA Kali 和 Windows 要在同一个局域网；Windows 防火墙放行专用网络，访问地址用 Windows 本机 IP，例如 `http://192.168.x.x/DVWA`

## 八、后续实验衔接

搭好靶场之后，左侧菜单 Brute Force 就是暴力破解模块，接下来可以测试：

- Hydra 进行 Web 表单爆破（容易误报）
- Burp Suite Intruder 抓包爆破
- Python 自定义 curl 脚本爆破，对比三种工具的优缺点