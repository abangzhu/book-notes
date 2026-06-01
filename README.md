# Book Notes Inbox

一个本地优先的阅读摘录收集 MVP，用来把纸质书照片、电子书摘录、微信读书导出内容统一整理到 Obsidian 和 Flomo。

## 当前能力

- 导入图片、TXT、Markdown。
- 为纸质书照片保留原图证据，并支持粘贴 OCR 全文或调用自定义 OCR endpoint。
- 按句子长度、观点密度、历史摘录偏好生成候选摘录。
- 保存摘录到浏览器 LocalStorage。
- 按书籍、来源、标签检索。
- 生成 Obsidian Markdown。
- 配置 Flomo incoming webhook 并尝试批量推送。

## 使用方式

直接用浏览器打开 `index.html`。

如果浏览器限制剪贴板或下载能力，可以在目录里启动一个静态服务：

```bash
python3 -m http.server 4173
```

然后访问：

```text
http://localhost:4173
```

## 数据模型

每条摘录会保存为：

```json
{
  "bookTitle": "书名",
  "author": "作者",
  "source": "paper | ebook | weread",
  "quote": "摘录正文",
  "note": "个人想法",
  "tags": ["标签"],
  "page": "页码或位置",
  "chapter": "章节",
  "imageDataUrl": "纸质书照片证据",
  "createdAt": "ISO 时间"
}
```

## 接入真实 OCR 的下一步

当前版本把 OCR 做成可替换边界：上传图片后保留图片，用户可以粘贴 OCR 文本，也可以在设置里填入 OCR endpoint 后从导入区直接调用。前端负责候选摘录和归档。

下一步可以加一个后端端点：

```text
POST /ocr
Content-Type: application/json

{
  "imageDataUrl": "data:image/jpeg;base64,..."
}
```

返回：

```json
{
  "text": "整页 OCR 文本",
  "blocks": [
    {
      "text": "段落文本",
      "bbox": [0, 0, 100, 40],
      "confidence": 0.96
    }
  ]
}
```

前端可以用 `blocks` 做图片区域高亮和点选摘录。

## 产品路线

1. 本地单页 MVP：跑通导入、确认、归档、导出。
2. 桌面版：用 Tauri 直接写入 Obsidian vault，并绕开浏览器跨域限制推送 Flomo。
3. OCR 服务：接入视觉模型，完成书页矫正、整页 OCR、段落候选。
4. 偏好模型：用历史摘录、标签和用户确认行为训练排序，让纸质书照片能自动推荐更像用户会保存的句子。
5. 微信读书适配：优先支持用户导出文本导入，再评估是否需要登录态自动同步。
