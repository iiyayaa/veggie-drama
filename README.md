# 蔬菜有戏 · Veggie Drama

Studio 课堂交互原型。真实照片、按形状贴合的九种表情，以及手掌 / 刀 / 锅铲鼠标互动。

这是独立的 GitHub Pages 发布目录。网页无需构建，所有运行资源均在仓库根目录，使用相对路径，支持 GitHub Pages 项目子路径。

## 发布

将目录内容提交到 GitHub 仓库的 main 分支，在仓库 Settings → Pages → Build and deployment → Source 中选择 GitHub Actions。随后运行 Deploy Veggie Drama to GitHub Pages 工作流。之后每次推送 main 都会自动发布。

也可选择 Deploy from a branch，使用 main 分支的 / (root) 目录。

## 本地体验

```sh
python3 -m http.server 8765
```

访问 http://localhost:8765 。推荐桌面 Chrome / Edge。摄像头需要 HTTPS 或 localhost。

上传后自动分析背景与轮廓以放置五官。复杂背景可点击“调整贴合”，再点击目标。使用鼠标清洗揉搓、点击切菜和按住拖动翻炒。形状识别并不判断蔬菜类别，互动不会实际改变真实照片中的食材。

照片和相机数据仅在浏览器本地处理。示例彩椒照片来自 https://images.unsplash.com/photo-1563565375-f3fdfdbefa83 。
