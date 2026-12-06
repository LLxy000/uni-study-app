# 大学知识学习与备考平台 · 安卓外壳

把已发布的网页打包成可安装的安卓应用（APK）。页面本体仍在线上，外壳负责全屏承载、返回键、断网重试与外链跳系统浏览器。

- 线上页面：https://4mgz7y9y2mj49.doubao.link/app/app_17kemeut2vb
- 应用包名：`com.doubao.unistudy`
- 最低系统：Android 5.0（API 21）

## 自动构建

推送到 `main` 分支即触发 `.github/workflows/build.yml`，在 GitHub Actions 云端完成：

1. 安装 JDK 17 与 Android SDK 34
2. 下载图标并生成各密度启动图
3. 生成自签名密钥库并对 APK 签名
4. 编译 release APK 并发布到 Release

产物在仓库 Releases 页面，手机浏览器可直接下载安装。

## 本地构建

```bash
keytool -genkeypair -v -keystore app/release.keystore -alias unistudy \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass unistudy -keypass unistudy -dname "CN=Uni Study, O=Doubao, C=CN"
gradle assembleRelease
```

## 说明

- 自签名证书，安装时系统会提示「未知来源」，需手动允许。
- 需要联网加载内容，没有离线缓存。
- 学习数据存在应用内 WebView 的 localStorage，与手机浏览器里的记录相互独立。
