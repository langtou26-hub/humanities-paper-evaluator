# PDF 输入处理规范

> marxist-paper-evaluator v1.2.0 · Phase -1 参考文档

## 概述

本技能从 v1.2.0 起支持 PDF 直接输入。用户提供 PDF 文件路径后，系统在 Phase 0 之前自动提取文本，无需手动粘贴。

---

## 工具链

### 主工具：pdftotext（poppler-utils）

```bash
pdftotext -layout "<input.pdf>" /tmp/marxist_eval_paper.txt
```

**为什么是 `-layout`？** 论文 PDF（尤其中文人文社科论文）的排版结构——段落缩进、标题居中、引用块缩进——对后续 Agent 识别"这是摘要"、"这是正文"、"这是引用"非常重要。`-layout` 尽可能保留物理排版，帮助 Agent 推断逻辑结构。

**安装**：
- macOS: `brew install poppler`
- Linux (Debian/Ubuntu): `sudo apt install poppler-utils`
- Linux (RHEL/Fedora): `sudo dnf install poppler-utils`

### 后备工具：pypdf（Python）

```bash
python3 -c "
import sys
from pypdf import PdfReader
reader = PdfReader(sys.argv[1])
text = '\n'.join([page.extract_text() or '' for page in reader.pages])
print(text)
" "<input.pdf>" > /tmp/marxist_eval_paper.txt
```

**安装**：`pip3 install pypdf`

**注意**：pypdf 的文本提取质量通常不如 pdftotext，中文排版保留更差。仅在 pdftotext 不可用时使用。

### 不可用的方案

| 方案 | 原因 |
|------|------|
| Microsoft markitdown (Python) | 当前环境安装的 `markitdown` 包版本为 0.0.1a1，不包含 MarkItDown 类，无法使用 |
| macOS `textutil` | 不支持 PDF 格式 |
| 在线 API | 论文可能包含未发表或敏感内容，不应上传到第三方服务 |

---

## 支持的 PDF 类型

| PDF 类型 | 支持 | 说明 |
|----------|------|------|
| 数字原生 PDF（文字可选中） | ✅ 完全支持 | 大多数知网/期刊导出的 PDF |
| LaTeX 生成的 PDF | ✅ 完全支持 | 数学公式可能丢失，但哲学论文一般不涉及 |
| 扫描版 PDF（图片） | ❌ 不支持 | 需要 OCR 预处理，建议用 Adobe Acrobat / ABBYY 转为可复制文本 |
| 混合 PDF（部分文字+部分图片） | ⚠️ 部分支持 | 文字页正常提取，图片页为空 |
| 加密/受保护 PDF | ❌ 不支持 | pdftotext 需要密码 |
| 破损 PDF | ❌ 不支持 | 文件头损坏时无法读取 |

### 如何判断 PDF 类型

提取后检查文本长度：
- **≥ 2000 字符**：正常，几乎肯定是数字原生 PDF
- **500-2000 字符**：可能包含大量图片/表格/公式，或部分页面为扫描件
- **< 500 字符**：几乎肯定是扫描版或图片 PDF

---

## 文本清理规则

### 需要移除的内容

| 模式 | 示例 | 方法 |
|------|------|------|
| CNKI 网络首发声明 | "网络首发：在编辑部工作流程中……" | 匹配"网络首发"到"视为正式出版"的整块 |
| 期刊页眉重复行 | 每页顶部的"统一战线学研究 2026" | 每页首行去重 |
| 孤立页码 | 单独一行只有数字 1-999 | 正则 `^\d{1,3}$` |
| 连续空行 > 3 | `\n\n\n\n` → `\n\n` | 压缩为双空行 |

### 必须保留的内容

- 标题（含副标题）
- 作者及单位
- 摘要（"摘 要："标记）
- 关键词（"关键词："标记）
- 正文各级标题（一、/（一）/ 1. / 1.1 等层级）
- 正文段落
- 脚注/尾注（如可识别）
- 参考文献列表
- 收稿日期/基金项目标注

### 不保证保留的内容

- 表格数据（pdftotext 对表格的处理不稳定）
- 多栏排版中的栏间文本顺序（可能错乱）
- 数学公式
- 图片描述

---

## 安全与隐私

1. **临时文件位置**：提取文本写入 `/tmp/marxist_eval_paper.txt`，该文件在系统重启时自动清除
2. **不上传**：PDF 内容不发送到任何外部服务，完全在本地处理
3. **会话内使用**：提取的文本在当前 Claude Code 会话内使用，会话结束后不保留

---

## 调试检查清单

| 问题 | 检查项 |
|------|--------|
| 提取文本为空或乱码 | PDF 是否为扫描版？用 `pdftotext -raw` 再试一次 |
| 中文显示为乱码 | locale 设置？尝试 `export LANG=zh_CN.UTF-8` |
| 段落边界错误 | 改用 `pdftotext -raw`（放弃排版保留，但换行更准确） |
| 某几页缺失 | 这些页可能是图片/表格，属于预期行为 |
| 参考文献丢失 | 参考文献可能在 PDF 末页，检查是否被页眉/页脚清理误伤 |
| 提取速度很慢 | 论文 PDF 通常 < 50 页，应在 2 秒内完成。如 > 10 秒，检查磁盘空间或 PDF 是否异常大（> 50MB） |

---

## 已知局限

1. **不处理多栏排版**：部分学术期刊使用双栏排版（如《中国社会科学》），pdftotext 可能将左栏第一行 + 右栏第一行拼在一起。这是 pdftotext 的固有局限，暂无可靠解决方案。多栏 PDF 建议先手动粘贴文本。
2. **不处理"选段"模式**：用户可能只想评价论文的某一部分（如"只看第三章"）。当前设计是全文提取，由 Agent 自行聚焦。未来版本可能支持"指定页码范围"。
3. **不处理非 PDF 格式**：不支持 `.docx`（Microsoft Word）、`.epub`（电子书）等格式。这些格式建议用户先导出为 PDF 或直接粘贴文本。
