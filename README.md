# 奶茶 Codex Pet v2

这是根据两张真实照片重新生成并通过完整 QA 的 `奶茶` 自定义宠物包。

- `pet.json`：Codex pet 元数据，`spriteVersionNumber: 2`
- `spritesheet.webp`：8×11 动画图集，1536×2288，单格 192×208
- `qa/contact-sheet.png`：11 行动作总览
- `qa/look-directions.png`：中性姿势与 16 个顺时针看向方向
- `qa/previews/`：九组标准动作 GIF
- `qa/*.json`：结构、透明度、方向语义、盲测与连续性报告

安装时，将 `pet.json` 和 `spritesheet.webp` 放到：

```text
~/.codex/pets/naicha/
```

如果 Codex 当前没有立即显示新宠物，请完全退出并重新打开 Codex，然后在宠物选择器中选择“奶茶”。
