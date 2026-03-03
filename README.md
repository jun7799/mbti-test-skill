# MBTI 专业性格测试 Skill

Claude Code 专用的 MBTI 性格测试技能包。

## 功能特性

- **100题专业版测试** - 4个维度各25题，科学准确
- **交互式提问** - 使用 AskUserQuestion 工具，每轮4题
- **5级同意度** - 非常同意/同意/中立/不同意/非常不同意
- **断点续测** - 进度自动保存，随时继续
- **历史记录** - 保存所有测试结果，可对比变化
- **详细报告** - 类型 + 4维度百分比 + 优势挑战 + 职业建议

## 安装方法

1. 下载本仓库
2. 将 `mbti-test` 文件夹复制到 `~/.claude/skills/` 目录
3. 重启 Claude Code 或发送 `/mbti-test` 命令

## 使用方法

对 Claude 说以下任一语句即可触发：
- "测一下 MBTI"
- "我想知道我的性格类型"
- "MBTI 测试"
- "继续上次测试"

## 测试维度

| 维度 | 说明 | 题目数 |
|------|------|--------|
| E/I | 外向 vs 内向 | 25题 |
| S/N | 感觉 vs 直觉 | 25题 |
| T/F | 思考 vs 情感 | 25题 |
| J/P | 判断 vs 知觉 | 25题 |

## 文件结构

```
mbti-test/
├── SKILL.md              # 主流程说明
└── references/
    ├── questions.md      # 100道专业题库
    └── descriptions.md   # 16种类型详细解读
```

## 数据存储

- 测试进度：`~/.mbti_test_progress.json`
- 历史记录：`~/.mbti_test_history.json`

## 许可证

MIT License
