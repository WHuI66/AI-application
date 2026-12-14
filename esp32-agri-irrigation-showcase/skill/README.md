# ESP32 Agricultural Systems Skill

`esp32-agri-systems` 用于设计、审查和排查 ESP32 农业现场系统，包括：

- 大棚环境与土壤监测
- 分区灌溉、水泵和阀门控制
- 养殖、仓储与离网农业节点
- 本地状态机、故障矩阵和安全停机
- 供电、通信、断网缓存、BOM、验收与维护

## 安装

将 `esp32-agri-systems` 文件夹复制到 Codex Skills 目录：

```powershell
Copy-Item `
  -Recurse `
  .\esp32-agri-systems `
  "$HOME\.codex\skills\esp32-agri-systems"
```

在 Codex 中使用：

```text
$esp32-agri-systems 设计一个...
```

## 目录

```text
esp32-agri-systems/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── site-intake.md
    ├── system-design.md
    ├── greenhouse-irrigation.md
    └── implementation-and-acceptance.md
```

技能强调本地控制、失效安全、强弱电隔离、真实功耗核算、断网策略、现场标定
和可执行验收，而不是只生成一份元器件清单。
