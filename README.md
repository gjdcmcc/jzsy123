# 九紫商云产品展示网站

React + Vite 静态网站，首页及四个可跳转的业务分区。运行：

```bash
npm install
npm run dev
```

生产构建：`npm run build`；预览构建：`npm run preview`。部署方法见 `部署说明.md`。

品牌和二维码配置在 `src/config.js`。企业微信二维码文件为 `public/assets/wecom-qr.png`；更新活码时用原图替换此文件并重新部署。图片和压缩视频存于 `public/assets/`；原始大图仅在本地 `assets-original/`，不包含在部署包。

页面内容在 `src/main.jsx`，样式在 `src/style.css`。首页和分区使用 URL 哈希跳转，可在静态托管环境运行。视频按可见性延迟加载；移动端、省流量或减少动态效果设置下保留轻量方案。

网站按钮展示企业微信二维码，不会收集或提交表单。画面中的经营场景为示意；产品截图、案例和合作资质在公开前应核实使用范围。
