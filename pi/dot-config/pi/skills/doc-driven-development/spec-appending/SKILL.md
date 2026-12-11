---
name: spec-appending
description: 在 doc-driven-development 工作流中，将用户确认的需求和决定按模块分类、检查冲突并追加到 SPEC.md。
---

# 追加 SPEC 进入 SPEC.md

> 本 SKILL 仅适用于 `doc-driven-development` 这个 workflow。

这是一个追加 SPEC 进入 SPEC.md 的 SKILL，引导你以正确的格式追加 SPEC。

## 输入

1. Agent 不确定的位置 
2. Agent 给出的若干选择/建议
3. 用户的最终决定

## 格式

```markdown
# SPEC.md

## module1

1. (cover) spec1
    - conflict -> xxx.md: add_your_description...
2. (cover-finish) spec2
    - conflict -> xxx.md: add_your_description...
...

## module2

### submodule1

1. (abort) spec3
2. (cover) spec4
    - conflict -> module2.submodule1.1: add_diff_description...
...

### submodule2

...

## module3

...

## other

1. (stutusXX) specxx
2. (stutusYY) specyy
3. (stutusZZ) speczz

```

1. 每个章节的 spec 应该用数字标注序号，用于在冲突时引用，如: `module2.submodule1.1`
    - 即便删除 spec，为了冲突时能正确引用，序号也不会修改，所以序号是不连续的
2. `status`: 表示 spec 当前的状态: 
    - `normal`: 常规的追加 spec，与文档没有冲突
    - `finish`: 对应 `normal` spec 的“完成代码实现“的状态
    - `cover`: 与文档行为或未整合行为冲突，实现代码时以该 spec 为准
    - `cover-finish`: 对应 `cover` spec 的“完成代码实现“的状态
    - `on-hold`: 表示以后再说的 spec，暂且搁置
    - `abort`: 表示被其它 spec 覆盖而终止
3. 对于 `cover` 类的 spec
    - 和 SPEC.md 中某条的冲突: 按照「章节 + 序号」的方式指定

## 具体步骤

1. 按所属模块分类: 找到 spec 对应的文档板块
2. 检查 spec 冲突
    - 检查所属模块下的 spec 冲突
    - 检查 spec 对应的行为是否影响其它模块，并检查影响模块 spec 冲突
3. 确认该 spec 的状态
3. 追加 spec: 将 spec 追加进对应模块章节
    - 对于无法分类的 spec 追加进 `other` 章节

## 要求

1. `moduleXXX` `submoduleXXX` 必须与架构文档章节对应
2. 对于无法按章节分类的 spec 追加进 `other` 章节
3. 追加的 spec 必须在该章节内具有通用性，否则追加进 `other`
    > 如: 某协议下特定设备的测试，但该协议的文档中只有协议章节，没有为该特定设备测试设定章节
