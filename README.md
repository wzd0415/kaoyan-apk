# 考研答题 · 安卓套壳（在线版）

## 这个壳解决什么

手机清理软件清"缓存/垃圾"时，会顺手清掉浏览器里的网页数据——模型文件、题库、答题记录全没了。

套壳后，网页跑在 **App 自己内部**，数据写进 App 私有目录：

- 清理软件一般不碰 App 私有数据
- 只有"卸载 App"或手动"清除数据"才会丢
- 用的是系统 WebView 内核，**性能和浏览器里一样**

## 在线版 = 壳装一次，内容永远最新

`capacitor.config.json` 里已经指向：

```json
"server": { "url": "https://wzd0415.github.io/kaoyantiku/" }
```

意思是：App 打开时直接加载你线上的网页。

- 你改网页 → 传 GitHub → 手机打开就是新版，**不用重装 APK**
- 题库、答题记录、模型缓存都存在 App 里，清理软件清不掉

## 怎么打出 APK（不用装 Android Studio）

### 1. 建仓库

新建一个 GitHub 仓库（比如 `kaoyan-apk`，Private 也行）。

### 2. 上传文件

```
package.json
capacitor.config.json
www/                          ← 整个文件夹（保底用的离线资源）
.github/workflows/build-apk.yml
```

> `.github` 是隐藏目录。用「Add file → Create new file」，文件名直接输
> `.github/workflows/build-apk.yml`，粘内容进去。

### 3. 等编译

上传后自动开始（也可去 Actions 点 `Run workflow`），约 3–5 分钟。

### 4. 下载安装

Actions → 最新运行 → 底部 **Artifacts** → `kaoyan-quiz-apk.zip` → 解压得 `app-debug.apk`
→ 传手机 → 安装时允许"未知来源"。

## 以后更新内容

只改网页、传 GitHub，**APK 不用动**。

## 注意

- 首次打开需联网；模型 23MB 只下一次，之后走 App 内缓存
- 网址必须 HTTPS（现在是）
- 如果以后换域名，要改 `server.url` 这一行并重新装一次
- 只支持 Android；iOS 另需 macOS + Xcode
