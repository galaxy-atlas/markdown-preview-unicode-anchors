# Markdown Preview Unicode Anchors

Follow a link such as `[Setup](guide.md#安装步骤)` in VS Code’s built-in Markdown preview and land on the matching heading. This extension supports Chinese, Japanese, Korean, accented Latin text and other Unicode characters.

## Try it

1. Create two files in the same folder. In `index.md`, add the link below.
2. In `guide.md`, add the heading below, with enough text before and after it to make scrolling visible.
3. Open `index.md` and run **Markdown: Open Preview to the Side**. Click **Setup** in the preview.

`index.md`

```md
[Setup](guide.md#安装步骤)
```

`guide.md`

```md
## 安装步骤
```

Keep `markdown.preview.openMarkdownLinks` set to `inPreview` and `markdown.preview.scrollPreviewWithEditor` enabled. Both are defaults. Inline links and reference links work with the same heading fragment.

## How it works

The extension keeps the heading ID that VS Code generated and adds a URL-encoded alias on the same source line. The preview can then find either spelling. The extension leaves ASCII headings unchanged. It does not edit files, access the network, collect telemetry or change navigation history.

Tested with the built-in Markdown preview in VS Code 1.151.1. The extension relies on the preview’s `code-line` and `data-line` markup. Other preview engines may use different heading IDs.

## 中文说明

在 VS Code 内置 Markdown 预览中点击跨文件链接时，此扩展可以将页面定位到中文等非 ASCII 标题。保留原有标题、链接和文末引用定义即可。

在 Markdown 源码编辑器中执行 **Markdown: 打开侧边预览**，然后点击预览中的链接。若要在同一个动态预览标签中打开目标文档，请保留上述两项默认设置。扩展不改变返回快捷键的行为。

## Development

Use Node.js 22.14 or newer. Run `npm ci`, `npm test` and `npm run package` to build the VSIX. To check navigation in VS Code, start an Extension Development Host with `code --extensionDevelopmentPath=.` from the repository root and follow the example above.

## License

[MIT](https://github.com/galaxy-atlas/markdown-preview-unicode-anchors/blob/main/LICENSE)
