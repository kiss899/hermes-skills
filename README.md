# hermes-skills

可复用技能（程序性记忆），用于 [Hermes Agent](https://hermes-agent.nousresearch.com/)——Nous Research 开源的 AI Agent 框架。

## 技能列表

| 技能 | 说明 |
|---|---|
| [windows-disk-space-audit](skills/windows-disk-space-audit/) | 排查并回收 Windows 磁盘空间。基于 PowerShell，规避 MSYS `du` 卡死与 GBK 编码问题。 |

## 安装

```bash
# 直接安装单个技能
hermes skills install kiss899/hermes-skills/windows-disk-space-audit

# 或将本仓库添加为技能源（tap），再浏览/安装
hermes skills tap add kiss899/hermes-skills
hermes skills browse
```

## 目录结构

```
hermes-skills/
├── README.md
└── skills/
    └── windows-disk-space-audit/
        └── SKILL.md
```

## 许可证

MIT
