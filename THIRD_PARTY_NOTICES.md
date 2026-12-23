# 第三方组件与许可声明（THIRD PARTY NOTICES）

本仓库自有代码（页面、样式、脚本、题库与工具脚本）以 **Apache License 2.0 + NO CLAUDE 附款**发布，见根目录 [LICENSE](LICENSE)。本文件列出项目使用或分发的第三方组件，它们仍适用各自的许可证，不受本项目的 NO CLAUDE 附款影响。

## 随仓库分发（`vendor/pyodide/`）

| 组件 | 版本 | 许可证 | 版权 / 来源 |
| --- | --- | --- | --- |
| Pyodide | 0.26.4 | MPL-2.0 | Copyright (c) Pyodide contributors · <https://github.com/pyodide/pyodide> |
| numpy（Pyodide wheel） | 1.26.4 | BSD-3-Clause | Copyright (c) NumPy developers |
| pandas（Pyodide wheel） | 2.2.0 | BSD-3-Clause | Copyright (c) pandas developers |
| python-dateutil（Pyodide wheel） | 2.9.0.post0 | Apache-2.0 / BSD-3-Clause 双许可 | Copyright (c) dateutil contributors |
| pytz（Pyodide wheel） | 2024.1 | MIT | Copyright (c) Stuart Bishop |
| six（Pyodide wheel） | 1.16.0 | MIT | Copyright (c) Benjamin Peterson |
| tzdata（Pyodide wheel） | 2024.1 | Apache-2.0 | Copyright (c) Python Software Foundation |
| Python 标准库（`python_stdlib.zip`） | 3.12.1 | PSF License | Copyright (c) Python Software Foundation |

以上文件位于 `vendor/pyodide/`，保持上游原样未修改。

## 通过 CDN 加载（不随仓库分发）

| 组件 | 版本 | 许可证 | 来源 |
| --- | --- | --- | --- |
| CodeMirror 5 | 5.65.16 | MIT | <https://github.com/codemirror/codemirror5>（jsDelivr CDN） |
| sql.js（SQLite WASM） | 1.10.3 | MIT（SQLite 本身为公有领域） | <https://github.com/sql-js/sql.js>（jsDelivr CDN） |

## 说明

- 各许可证全文以组件上游仓库发布为准；如需随仓库分发第三方组件的许可证原文，可在 `vendor/pyodide/` 下补充对应 LICENSE 文件。
- 本项目的 Apache-2.0 正文与 NO CLAUDE 附款见根目录 [LICENSE](LICENSE)；免责声明见 [DISCLAIMER.md](DISCLAIMER.md)。
