# Windows 系统搭建 DVWA 靶场完整教程（含 2 种数据库方案）

> 免责声明：本文仅用于本地靶场的网络安全学习与练习，严禁对任何未授权的网站、系统进行渗透测试，请遵守《网络安全法》。

## 环境说明

- 操作系统：Windows 10
- 推荐集成环境：**XAMPP**，一键集成 Apache + PHP + MySQL，无需单独配置环境
- 靶场：DVWA（Damn Vulnerable Web Application）
- 浏览器：Google Chrome
- 虚拟机：VMware 17 Pro

> 注意：DVWA 对 PHP 版本有要求。老版 DVWA 1.0.x 建议搭配 PHP 5.6；新版 DVWA 已支持 PHP 7.4 / 8.x，请按你下载的 DVWA 版本选择对应 XAMPP，高版本 PHP 配老版 DVWA 容易出现大量报错。

## 一、下载 XAMPP（或 phpStudy）

官网：https://www.apachefriends.org ，下载 Windows 版，正常安装，一路下一步即可。安装完成后打开 XAMPP，启动以下两个服务：

- Apache（默认端口 80）
- MySQL（默认端口 3306）

> 如果 80 端口被占用，可以在 Apache 的配置里修改 `httpd.conf` 更换端口。

![XAMPP 官网下载 Windows 版](https://i-blog.csdnimg.cn/direct/f0ae1611bf9c4d1aa18d30c6f20b5087.png#pic_center)

![XAMPP 控制面板](https://i-blog.csdnimg.cn/direct/e5ca4c7ef28449cbbb38e59f5237b356.png#pic_center)

![启动 Apache 服务](https://i-blog.csdnimg.cn/direct/883981d7cd0d43a09232046ba9c6d095.png#pic_center)

![启动 MySQL 服务](https://i-blog.csdnimg.cn/direct/968432d979ac43428907b4c1ed6e2fc2.png#pic_center)

![服务运行状态](https://i-blog.csdnimg.cn/direct/284aec8c30864188b18e252e73c3e525.png#pic_center)

![端口占用查看](https://i-blog.csdnimg.cn/direct/db435d4477594f9396d0a4bf2c3f733d.png#pic_center)

![端口配置入口](https://i-blog.csdnimg.cn/direct/faf2df97b477434ba91263c3851a7181.png#pic_center)


## 二、放入 DVWA 源码

1. GitHub 地址：https://github.com/digininja/DVWA
   - 能访问 GitHub：直接下载 ZIP 压缩包；
   - GitHub 打不开：找国内镜像包下载。
2. 解压后，把整个 DVWA 文件夹放到 XAMPP 的网站根目录：`C:\xampp\htdocs\DVWA`

![DVWA 源码目录](https://i-blog.csdnimg.cn/direct/18ce3aee36b34fcda1f5f87cb40c5b5b.png#pic_center)

![放入 htdocs 根目录](https://i-blog.csdnimg.cn/direct/21846958836944989028f7a09fa14e71.png#pic_center)

![目录层级检查](https://i-blog.csdnimg.cn/direct/dc4b784d364c4be3b3519686643cbc50.png#pic_center)


> 注意：不要多层嵌套，不能出现 `htdocs\DVWA\DVWA` 这种结构。

## 三、配置数据库（方案一：root 账号 / 方案二：独立用户）

### 方案一：使用 root 账号（XAMPP 默认 root 无密码）

进入目录：`C:\xampp\htdocs\DVWA\config`

1. 复制 `config.inc.php.dist`；
2. 粘贴，将副本重命名为 `config.inc.php`；
3. 用记事本 / Notepad++ 打开 `config.inc.php`，找到下面这一段，修改数据库信息：

```php
$_DVWA[ 'db_server' ]   = getenv('DB_SERVER') ?: '127.0.0.1';
$_DVWA[ 'db_database' ] = getenv('DB_DATABASE') ?: 'dvwa';
$_DVWA[ 'db_user' ]     = getenv('DB_USER') ?: 'root';
$_DVWA[ 'db_password' ] = getenv('DB_PASSWORD') ?: '';
$_DVWA[ 'db_port' ]     = getenv('DB_PORT') ?: '3306';
```

![config.inc.php 文件位置](https://i-blog.csdnimg.cn/direct/bcc07dbe9cf0452baea813a15ee2ca3a.png#pic_center)

![数据库配置项截图](https://i-blog.csdnimg.cn/direct/d68d51e47ba74f53a9893bd86c3fc171.png#pic_center)


> 👉 XAMPP 里 MySQL 默认账号是 root，**默认密码为空！** 不要填 root，这里留空，这是 XAMPP 最容易踩的坑。

### 方案二：新建 dvwa 专用数据库用户（推荐，附 SQL 建库教程）

> 适用场景：不想直接用 root 账号连接 DVWA，单独新建 dvwa 专用数据库账号（更规范，新版 DVWA 默认配置里自带 dvwa 用户）。

**操作步骤：**

1. XAMPP 控制面板启动 MySQL，打开 XAMPP Shell；
2. 登录 MySQL（若 root 设过密码，用 `mysql -u root -p` 回车后输密码）：

```bash
mysql -u root
```

3. 依次执行下面 4 条 SQL 语句，直接复制运行：

```sql
-- 创建 dvwa 数据库账号，密码 p@ssw0rd
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';

-- 给 dvwa 账号授予 dvwa 库下全部权限
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';

-- 刷新权限，立即生效
FLUSH PRIVILEGES;

-- 如果 dvwa 数据库不存在，则创建，字符集 utf8mb4
CREATE DATABASE IF NOT EXISTS dvwa CHARACTER SET utf8mb4;
```

4. 执行完毕，输入 `exit;` 退出 mysql。

**对应修改 DVWA `config.inc.php` 配置（一般不用改，数据库建好即可）：**

```php
$_DVWA[ 'db_server' ]   = getenv('DB_SERVER') ?: '127.0.0.1';
$_DVWA[ 'db_database' ] = getenv('DB_DATABASE') ?: 'dvwa';
$_DVWA[ 'db_user' ]     = getenv('DB_USER') ?: 'dvwa';
$_DVWA[ 'db_password' ] = getenv('DB_PASSWORD') ?: 'p@ssw0rd';
$_DVWA[ 'db_port' ]     = getenv('DB_PORT') ?: '3306';
```

> 这里 user 是 `dvwa`，密码是 `p@ssw0rd`，要和 SQL 语句里一一对应。

**知识点 & 坑说明：**

1. 两种方案对比
   - 方案 A：直接用 root 账号连接（简单，适合学习靶场）；
   - 方案 B：新建独立 dvwa 用户（规范写法，生产环境不推荐直接用 root 对接 Web 程序，新版 DVWA 默认就是 dvwa 用户）。
2. 报错排查
   - 提示用户已存在：可先删除旧用户 `DROP USER 'dvwa'@'localhost';`；
   - 字符集设置 utf8mb4：支持完整中文、emoji，避免乱码。
3. 权限说明：`dvwa.*` 代表 **dvwa 这个数据库里面所有表**，不是全部数据库。

## 四、创建 dvwa 数据库

1. XAMPP 控制面板，点 MySQL 旁边的 `Admin`，会自动打开 phpMyAdmin；
2. 左侧【新建数据库】，数据库名称填写：`dvwa`，排序规则选 `utf8mb4_general_ci`，创建。

![phpMyAdmin 入口](https://i-blog.csdnimg.cn/direct/592037000e2f40f8a75c94e427ea55c8.png#pic_center)

![新建数据库界面](https://i-blog.csdnimg.cn/direct/93d915c198934fdb9d0e79af167f58b5.png#pic_center)


## 五、访问 DVWA 初始化页面

浏览器访问：

```
http://127.0.0.1/DVWA
```

![DVWA 初始化页面](https://i-blog.csdnimg.cn/direct/62373ea2955f49bb97b131368055c8f2.png#pic_center)


## 六、登录 DVWA

默认账号：`admin`，默认密码：`password`。登录后左侧菜单 `DVWA Security`，切换安全等级：Low / Medium / High / Impossible。练习 Brute Force 暴力破解时，优先选 Low 级别。

![DVWA 登录页](https://i-blog.csdnimg.cn/direct/7fa92f65ad494b20b44560dfc1252bee.png#pic_center)

![安全等级选择](https://i-blog.csdnimg.cn/direct/9de75705d90a478cbf35900b371cb6a0.png#pic_center)

![Brute Force 模块入口](https://i-blog.csdnimg.cn/direct/647d6523c63c48febc899d67f97e22f6.png#pic_center)

![Low 级别页面](https://i-blog.csdnimg.cn/direct/3b191262b2274ee4bd6d4141a627a050.png#pic_center)

![Medium 级别页面](https://i-blog.csdnimg.cn/direct/52be4d9f7e9c4154a178f6cac088afea.png#pic_center)

![High 级别页面](https://i-blog.csdnimg.cn/direct/b515490ef0914557a07f222a75ee6936.png#pic_center)


## 七、XAMPP 专属高频坑点

1. ❌ **数据库密码填错**：XAMPP 的 MySQL root 默认是空密码，很多人习惯填 root，直接导致数据库连接失败。
2. ❌ **路径带中文、空格**：文件夹名字、路径全程用英文，不要中文文件夹。
3. ❌ **虚拟机 Kali 访问 Windows 上的 DVWA**：Kali 和 Windows 要在同一个局域网；Windows 防火墙放行专用网络，访问地址用 Windows 本机 IP，例如 `http://192.168.x.x/DVWA`。

## 八、后续实验衔接

搭好靶场之后，左侧菜单 Brute Force 就是暴力破解模块，接下来可以测试：

- Hydra 进行 Web 表单爆破（容易误报）；
- Burp Suite Intruder 抓包爆破；
- Python 自定义 curl 脚本爆破，对比三种工具的优缺点。

---

> 原始仓库：https://github.com/webarserker/DVWA-setup-tutorial
