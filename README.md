# 中文电商评论购买意愿标注

`comment-purchase-intent` 让 Codex 或 Claude Code 结合商品标题，逐条判断评论者本人是否对当前商品有购买倾向。模型直接在当前对话中判断，Python 负责读写 CSV、核对行序和保存断点。运行需要对应客户端和可用的 Python 3 环境。

| 商品标题 | 评论 | 标签 | 判断依据 |
| --- | --- | --- | --- |
| 无线耳机 | 这个价格真便宜。 | 0 | 只评价价格 |
| 无线耳机 | 准备下单发现没货。 | 1 | 缺货前已有购买计划 |
| 无线耳机 | 去年买过，这次再来一个。 | 1 | 表达本次复购意愿 |

## 安装与调用

在存放 `Comments.csv` 的项目根目录打开终端，选择对应客户端的命令。Git 会把技能和两份参考文件一起安装。下面的命令适用于首次安装。

**Codex**

```sh
git clone https://github.com/buaaxu/comment-purchase-intent.git .agents/skills/comment-purchase-intent
```

在该项目打开 Codex 会话，输入：

```text
$comment-purchase-intent 请先说明输入字段和标注口径，用上表中的三条示例演示判断，暂不启动正式标注。
```

**Claude Code**

```sh
git clone https://github.com/buaaxu/comment-purchase-intent.git .claude/skills/comment-purchase-intent
```

在项目根目录启动 Claude Code，输入：

```text
/comment-purchase-intent 请读取标注规则，用“没货了”和“准备下单发现没货”演示判断，暂不启动正式标注。
```

在多个项目中复用时，可把克隆目标改为用户主目录下的 `.agents/skills/comment-purchase-intent`（Codex）或 `.claude/skills/comment-purchase-intent`（Claude Code）。[Codex 技能文档](https://developers.openai.com/codex/skills/) · [Claude Code 技能文档](https://code.claude.com/docs/en/skills)

## 正式标注与恢复

1. 准备自己的 `Comments.csv`，表头依次为 `num,baoliao_title,comment_content`。协议按原研究的 **106221 条数据记录**验收。换用其他规模的数据集时，先在本地技能副本的 `SKILL.md` 和 `references/execution.md` 中同步调整预期记录数。
2. 用上述客户端的调用方式输入“请按技能完整标注 Comments.csv。先检查环境，复用或创建 Python 辅助程序，再试标前 10 条，通过校验后继续正式标注”。试标写入独立的 `Comments_purchase_intent_TEST.csv`。
3. 正式标注通常每批 100 条。每批通过校验后，程序原子保存到 `Comments_purchase_intent_partial.csv`。中断后，在同一项目调用技能并输入“请核对口径版本和断点与原文件的连续前缀，从首条未完成记录继续”。
4. 完成后查看 `Comments_purchase_intent.csv` 和验收摘要。输出保留原三列并追加 `purchase_intent`。比较不同模型的结果时，请分别保存各自的断点和输出。

标注口径版本为 `purchase-intent-v2`。有关反讽、历史购买、购买主体及条件式意愿的判断，见[标注定义](references/classification.md)。断点校验与最终验收见[执行协议](references/execution.md)。

## 许可证

[MIT License](LICENSE)
