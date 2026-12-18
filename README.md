# 新电脑优化流程（Windows 10）

> 一台新装 Windows 10 电脑从系统安装到常用软件配置的完整操作清单。

## 一、系统下载与安装

1. 打开 [next.itellyou.cn](https://next.itellyou.cn/)，选择需要的系统镜像，复制 BT 链接。
2. 让 Work Buddy 下载：`帮我下载【BT链接】到【D:\English\win10】`
3. 硬盘格式化：选 GPT（GUID）；或转换分区表类型为 MBR（MBR）。
4. 用 [微PE工具箱](https://www.wepe.com.cn/) 制作 U 盘启动盘，安装系统。

## 二、系统初始设置

### 1. 显示“此电脑”图标

路径：`个性化` → `主题` → `桌面图标设置`

![个性化-主题-桌面图标设置入口](images/image1.png)

在“桌面图标设置”中勾选需要显示的图标（计算机、回收站、控制面板等），点击确定。

![桌面图标设置窗口](images/image2.png)

### 2. 启用内置 Administrator 账户并禁用当前账户

1. 右键“此电脑” → `管理` → `本地用户和组` → `用户`，双击 `Administrator`，取消勾选“帐户已禁用”。

   ![Administrator 属性-取消勾选帐户已禁用](images/image3.png)

2. 选择 Administrator 登录，系统会重新启动。
3. 重启后再次右键“此电脑” → `管理` → `本地用户和组` → `用户`，双击刚才自己创建的账户（示例为 `2233`），勾选“帐户已禁用”。

   ![自建账户属性-勾选帐户已禁用](images/image4.png)

## 三、安装软件

按顺序执行以下 21 步（路径可按自身磁盘规划调整）：

1. 安装火绒杀毒软件：https://www.huorong.cn/
2. 安装 Work Buddy：https://www.workbuddy.cn/
3. Work Buddy：`帮我安装 GitHub 上的 Clash Verge 到本地【C:\English\Clash Verge】`
4. Work Buddy：`帮我下载 https://gitee.com/springxian/win10-optimize 到【C:\English\win10优化软件】`
   包含：① 安装 WinRAR ② 关闭杀毒 ③ 激活 Windows ④ 关闭 Windows 更新 ⑤ 关闭不需要的系统自带软件 ⑥ 安装驱动
5. Work Buddy：`下载图吧工具箱到【C:\English\图吧工具箱】`，走官方直连的“立即下载”
6. Work Buddy：`下载 360 驱动大师单文件版到【C:\English\win10优化软件】`
   > 注意：必须按步骤执行，360 会安装一堆软件，要靠火绒拦截（单文件版驱动精灵覆盖不到时再使用）。
7. Work Buddy：`帮我安装 GitHub 上的 TrafficMonitor 到本地【C:\English\TrafficMonitor】`
8. Work Buddy：`安装 Fliqlo 翻页时钟屏保到本地 C 盘【C:\English\Fliqlo】`，并在 `个性化` → `锁屏界面` → `屏保设置` → `屏幕保护程序设置` 中选择 Fliqlo
9. Work Buddy：`安装微软应用商店调整亮度软件 Twinkle Tray，走 Clash 7897 端口`（开始菜单开启）
10. Work Buddy：`安装 WinDynamicDesktop 到【C:\English\WinDynamicDesktop】，走 Clash 7897 端口`（下载壁纸也走该端口）
11. Work Buddy：`安装 PotPlayer 到【C:\English\potplayer】`
12. Work Buddy：`下载安装 uTools 到【C:\English\utools】`
13. Work Buddy：`安装天翼云盘到本地【E:\English\TYCloud】`
14. Work Buddy：`帮我下载并安装微软官方运行库`
15. Work Buddy：`安装 Windows .NET 10 运行环境`：https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/runtime-desktop-10.0.16-windows-x64-installer?cid=getdotnetcore

## 四、软件配置与收尾

16. TrafficMonitor 设置：显示任务栏窗口 / 不显示主窗口 → 任务栏窗口设置 → 显示设置（CPU + 内存）
17. uTools → 设置 → 偏好设置 → 打开超级面板 → 长按右键
18. 用图吧工具箱里的 Geek 卸载 360、360 驱动大师、驱动精灵
19. 登录微软账号，自动下载扩展并同步收藏夹
20. 登录谷歌账号
21. 安装 WPS

---

*本文整理自飞书知识库文档《新电脑优化流程》。*