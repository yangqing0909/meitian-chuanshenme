# 每天穿什么 · iOS 打包说明（大白话版）

## 这是什么

一个「每天穿什么」App（最终版界面：高级极简黑白灰、大留白）：
首次打开先问你的名字，确认后进主页，主页写着「每天都要有好心情，{你的名字}」。
定位看天气、选场合（上班/约会/运动/宅家…）推荐今天穿哪套，推荐结果拼成一张搭配图，
每件可以单独换；衣服拍照加进衣橱（自动转动画风，可切原图对比）或手动填，
衣橱从空开始、没有示例衣服；还有自己搭配、穿搭日记（哪天穿了哪套、衣服洗没洗，
待洗的推荐时自动避开）。底栏是极简平面样式，输入框点击不会出方框。

App 本体在 `www/index.html`，是一个单页网页应用，打包进 iOS 壳子里跑。
数据（衣橱、日记）存在手机本地，不上传任何服务器。天气用的是免费的 Open-Meteo 接口，不用注册不用 key。

## 为什么要绕一圈

编译 iOS App 必须用苹果的 Xcode，只能在 Mac 上跑。
我们这台机器是 Linux，编不了。所以办法是：把工程传到 GitHub，
用 GitHub 免费提供的云端 Mac（GitHub Actions）帮我们编译，
编出来一个**未签名 IPA**，再用你买的证书签名安装。签一次就能一直用。

## 第一步：把工程传到 GitHub

1. 打开 github.com，登录你的账号（没有就先注册一个，免费）。
2. 右上角「+」→「New repository」，仓库名随便起，比如 `meitian-chuanshenme`。
   选 **Private（私有）**，其他都别勾，点「Create repository」。
3. 把这个工程文件夹里的所有文件传上去。两种办法：
   - **网页上传（不用装东西）**：在新建的仓库页面点「uploading an existing file」，
     把文件夹里的文件拖进去。注意：`.github` 文件夹是隐藏的，拖拽时要确保它也传上去了
     （在 Mac 上按 Cmd+Shift+. 显示隐藏文件；Windows 在文件资源管理器里勾「隐藏的项目」）。
     如果 `.github/workflows/build-ipa.yml` 没传上去，后面就不会自动编译。
   - **用 git 命令**（电脑上装了 git 的话）：
     ```
     cd meitian-chuanshenme-ios
     git init
     git add .
     git commit -m "每天穿什么 最终版"
     git branch -M main
     git remote add origin https://github.com/你的用户名/meitian-chuanshenme.git
     git push -u origin main
     ```

## 第二步：触发云端编译

传上去之后，push 到 `main` 分支会自动开始编译。
也可以手动触发：仓库页面上方点 **Actions** → 左边选 **Build unsigned IPA** → 右边 **Run workflow**。

等几分钟，Actions 页面里那次运行变成绿色对勾，就是编好了。
如果变红叉，点进去看是哪一步报错，把报错截图发给我看。

> 私有仓库每月有 2000 分钟免费的 Actions 时间（macOS 机器按 10 倍扣，
> 实际约等于 200 分钟 Mac 时间），编译一次大概 5~10 分钟，够用很多次了。

## 第三步：下载未签名 IPA

点进那次绿色运行的详情页，拉到最下面 **Artifacts** 区域，
点 `meitian-chuanshenme-unsigned-ipa` 下载，解压得到 `unsigned.ipa`。

## 第四步：用你的证书签名安装

这一步按你买证书的商家给的办法来，一般是：

1. 打开商家给的签名网站或签名工具（很多是网页版，上传 IPA + 证书文件就能签）。
2. 上传 `unsigned.ipa`，选你的证书，点签名。
3. 签好后按商家给的链接/二维码在 iPhone 上安装。
4. 第一次打开如果提示「未受信任的企业级开发者」，
   去 iPhone「设置 → 通用 → VPN与设备管理」里点信任。

证书别发给任何人，包括我——签名这步你自己在商家那边完成就行。

## 没有 GitHub 仓库 / 不想用 GitHub 的备选

- **Codemagic**（codemagic.io）：专门给移动 App 用的云编译，免费额度每月 500 分钟 Mac 时间。
  注册后连上 GitHub 仓库（或者直接上传工程压缩包），选 iOS 构建，
  构建命令填 `npm install && npx cap add ios && npx cap sync ios`，
  然后用它的 Xcode 构建步骤关掉签名，产物选 `.ipa`。
- **Bitrise**（bitrise.io）：类似，也有免费额度，配置稍微复杂一点。
- 找朋友借一台 Mac：装 Node 和 Xcode，在工程目录跑
  `npm install && npx cap add ios && npx cap sync ios && npx cap open ios`，
  在 Xcode 里把 Signing 关掉（Signing & Capabilities 里取消 Automatically manage signing），
  然后 Product → Archive，导出未签名包再自己打包成 IPA。

## 以后改功能怎么办

改 `www/index.html` 就行，改完重新传 GitHub，自动重新编译出新 IPA，
再签名安装覆盖旧的。衣橱和日记数据存在手机本地，覆盖安装一般不会丢
（但卸载重装会丢，重要的话先在 App 里截图留底）。

## 工程文件说明

- `www/index.html` —— App 本体（全部功能都在这一个文件里）
- `capacitor.config.ts` —— App 名字「每天穿什么」、包名 `com.suhb.meitianchuanshenme`
- `package.json` —— 依赖清单（Capacitor 核心 + 定位 + 相机插件）
- `.github/workflows/build-ipa.yml` —— 云端 Mac 编译脚本
