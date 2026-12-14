# Readable Java

[readable-java](../configs/codex/skills/readable-java/SKILL.md) 适用于普通 Java、Spring Boot 和 Quarkus 的需求开发、重构和代码评审。重点是让接手的人看得懂业务判断，能下断点核对中间值，也能从异常追到失败原因。

## 安装

将 [readable-java 目录](../configs/codex/skills/readable-java) 整体放入 `$CODEX_HOME/skills/`，未设置 `CODEX_HOME` 时使用 `~/.codex/skills/`。也可以在已安装 Codex 内置技能的环境中执行以下命令。

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo egene-huang/dev-toolkit --ref master --path configs/codex/skills/readable-java
```

如果之前装过 ECC 的 `java-coding-standards`，确认新技能可用后再把旧目录移出技能目录，避免两套规范同时触发。

## 使用与验证

可在 Java 项目里直接提出需求，或用 `$readable-java` 显式调用。下面两种任务可以检验它是否做出了合理取舍。

- **调整门槛**。把满 100 元减 10 元改成满 80 元减 10 元，其他规则不变。核对 79.99、80.00、80.01 元的结果和流水写入次数。原有的 SKU 去重、排序流水线即使超过四步，表达清楚就保留。
- **评审推送逻辑**。一条发票推送失败后，按约定需继续推送其余发票。检查能否定位失败的发票和原始异常，是否把外部写操作藏在 `filter` 中。评审建议应保留继续处理的业务约定。

技能内的行数、层数、参数量和链长仅提示复查。优先看改动能否减少跳转、解释判断依据或方便排查。项目已有的强制检查仍按项目执行。

## 五份参考资料

| 来源 | 采用的做法 |
| --- | --- |
| [ECC · Java Coding Standards](https://github.com/affaan-m/ECC/blob/main/skills/java-coding-standards/SKILL.md) | 基于原技能改写，保留框架识别、类型安全、异常处理和测试习惯。随技能保留 [MIT 许可](../configs/codex/skills/readable-java/LICENSE)。 |
| [decebals · Clean Code](https://github.com/decebals/claude-code-java/blob/main/skills/clean-code/SKILL.md) | 用业务名称代替模糊动作，区分主流程和实现细节。 |
| [piomin · Code Quality](https://github.com/piomin/claude-ai-spring-boot/blob/1.4.0/skills/code-quality/references/smells.md) | 将方法长度、参数数量、嵌套和调用链视作线索，结合本次改动判断是否值得调整。 |
| [阿里巴巴 · Java 开发手册](https://github.com/alibaba/p3c) | 按用途处理常量与魔法值，简化控制流，保留异常上下文。 |
| [OpenJDK · 局部变量指南](https://github.com/openjdk/amber-docs/blob/master/site/guides/lvti-style-guide.md) | 就近声明局部变量，用中间结果分隔不同业务阶段，避免阅读时依赖 IDE。 |
