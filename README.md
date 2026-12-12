# 二次元换脸写真（anime-coser-face-transfer）

双图合成 COSER 写真的 AI 技能包：**素材1 只锁脸**（脸型、五官比例、眼睛、鼻子、嘴唇、肤色、自然表情、发际线不偏移），**素材2 还原除脸以外的一切**（构图、服装、道具、场景、光影），多层精细合成精修、发丝重构、光效绘制，2K 画质、9:16 竖版输出。

## 文件结构

```
anime-coser-face-transfer/
├── SKILL.md              # 技能主体：触发说明、提示词模板、负面词、执行步骤
└── agents/
    ├── doubao.yaml        # 豆包技能面板显示配置
    └── openai.yaml        # 兼容配置
```

## 使用

把两张图发给 Agent，说明“图一是素材1、图二是素材2”，或直接调用 `$anime-coser-face-transfer`。

## 参考资料

- 技能规范：Anthropic Agent Skills / Claude Skills（`SKILL.md` + `agents/` 配置）
