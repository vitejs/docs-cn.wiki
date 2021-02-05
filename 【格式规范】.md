## 提交规范

可以查看 [这次提交](https://github.com/vitejs/docs-cn/commit/5ddceb357850ff4b9c270d0b601741df538e6b7b) 的 commit message 作为示例，了解提交信息的既定书写格式：

```text
(目的): (主题)
  hash: (对应到官方英文文档的某次更新 commit hash)
  time: (由 `new Date().toLocaleString()` 生成的时间戳)
```

## 文档格式规范

### 链接、斜体、粗体与行内代码等

对于 Markdown 中上述的行内简单样式，为了保证 Vitepress 中良好的渲染效果，我们提倡在文档中使用如下的格式：

```markdown
<!-- 链接 -->
这是一个 [链接](https://github.com/vitejs/vite) 指向 Vite 官方仓库

<!-- 加粗 -->
这是一个 **加粗** 的文字

<!-- 斜体 -->
这是一个 _斜体_ 的文字 <!-- Good -->
这是一个 *斜体* 的文字 <!-- 不推荐 -->

<!-- 行内代码 -->
这是一个 `code` 行内代码
```

你可能已经注意到，在两端我们都加上了空格，这是为了保证文档视图中不会出现字符靠太近而黏合的问题。

这里的规则可能暂时和 Vue.js 中文文档的风格不太一致，望周知。