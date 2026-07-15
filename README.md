# blog
**简述**
添加一条示例博客记录到 [blogs-original.csv](blogs-original.csv)，用于演示新增博客后本地校验与生成 README/OPML 的流程（演示用途）。

**变更内容**
- 修改: [blogs-original.csv](blogs-original.csv) — 新增示例条目 `示例博客, https://example.blog/, https://example.blog/feed.xml, 编程; 示例`
- 本地生成（未提交）: [README_GENERATED.md](README_GENERATED.md), [feed.opml](feed.opml)（由脚本生成）

**复现 / 测试步骤**
```powershell
cd d:/github项目/chinese-independent-blogs-master
python linter.py
python readme_render.py > README_GENERATED.md
python opml_generator.py
# 验证输出文件是否生成（PowerShell）
Test-Path README_GENERATED.md
Test-Path feed.opml
```

**影响范围**
仅增加 CSV 的一行示例。不影响脚本逻辑或生产数据。若不希望保留示例条目，请在合并前移除该行。

**备注**
该改动为演示用途；建议将 PR 标记为 Draft 或在合并前清理示例条目。如希望保留示例以作文档示例，建议迁移到 `examples/` 文件中而非主 CSV。

**Review Checklist**
- 变更文件：确认 [blogs-original.csv](blogs-original.csv) 中新增行是否为意图内容。
- CSV 格式：运行 `python linter.py`，确认无错误输出。
- 生成文件：运行渲染脚本，确认 [README_GENERATED.md](README_GENERATED.md) 与 [feed.opml](feed.opml) 正常生成。
- 无敏感信息：确认提交中不包含凭据或个人敏感数据。
- 合并建议：若只是演示，建议将 PR 设为 Draft 或在合并前移除示例条目。
