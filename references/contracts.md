# 中间文档约定

文档与脚本使用 UTF-8。正文使用普通 Markdown；结构注释采用单行 HTML comment，其中嵌入 JSON，渲染时不显示。

```markdown
<!-- paper-meta: {"version":1,"language":"en","source":"input.pdf"} -->
# Paper title

<!-- paper-note: {"id":"p001","kind":"paragraph","source_pages":[1],"section":"abstract"} -->
Original paragraph.

<!-- paper-note: {"id":"fig01","kind":"figure","source_pages":[2],"after":"p012","original_asset":"assets/original/fig01.png","layout":{"width":"column","subpanels":["a","b"]},"status":"verified"} -->
![Figure 1](assets/original/fig01.png)

Figure 1. Caption.

<!-- paper-note: {"id":"eq01","kind":"equation","source_pages":[3],"number":"1","status":"needs_review","detail":"下标识别不确定，需核对源页"} -->
$$ E = mc^2 \tag{1} $$
```

译文沿用相同 ID、source_pages、original_asset。图像的 Markdown 链接改为 `assets/translated/` 下的图内已翻译资源，original_asset 继续指向原图，不能随链接替换而改掉。翻译 detail 等字段中的自然语言，不翻译字段名、定位信息与枚举值。

kind 可使用 paragraph、heading、figure、table、equation、footnote、layout、uncertainty。status 使用 verified 或 needs_review。图内文字尚未翻译时必须标记 needs_review，不允许把“保留原图＋图外对照”记为完成。

稳定 ID 分配后不重新编号，新增内容使用新 ID。图片清单区分逻辑图、多子图、重复使用和装饰元素。复杂表格的合并单元格、原列结构、跨栏、强调、表线和文字方向放入 layout 或 detail。

另存 `layout.json`，至少记录原页尺寸、栏数、定位单元 bbox、字号、行距、字体层级、图表区域、页眉页脚及配色。版式数据以原 PDF 为依据。渲染器同时读取译文 Markdown 和原版式资料，不把 Markdown 当作视觉模板。

检查原文与译文 ID 覆盖、逻辑图数量与顺序、资源路径、公式及表格编号的可追溯性、PDF 正文与图注的呈现。字符数量只能发现可疑遗漏，不能证明翻译正确。图内翻译和版式相似性需要视觉检查。
