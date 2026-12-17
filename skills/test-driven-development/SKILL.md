---
name: test-driven-development
description: 在实现任何功能或修复 bug 时，以及在编写实现代码之前使用。
---

# 测试驱动开发（TDD）

## 概述

先写测试 >> 观察它失败 >> 编写尽可能简洁的代码使其通过。

**理由**：如果没有观察到测试失败，就不知道它是否测试了正确的东西。

## 何时使用

- 新功能。
- Bug 修复。
- 重构。
- 行为变更。

**例外情况：**
- 一次性原型。
- 生成的代码。
- 配置文件。

## Red-Green-Refactor

### RED - 编写失败的测试

编写一个小测试，展示期望的行为。

**Good:**
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
清晰的名称，测试真实行为，单一关注点。
<!-- Good:end -->

**Bad:**
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
模糊的名称，测试的是 mock 而非代码。
<!-- Bad:end -->

**要求：**
- 单一行为。
- 清晰的名称。
- 真实代码（除非不可避免，否则不使用 mock）。

### 验证 RED - 观察它失败

```bash
npm test path/to/test.test.ts
```

确认：
- 测试失败（而非报错）。
- 失败信息符合预期。
- 因功能缺失而失败（而非拼写错误）。

### GREEN - 简洁的代码

编写尽可能简洁的代码使测试通过。

**Good:**
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好足以通过测试。
<!-- Good:end -->

**Bad:**
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI（不过度工程化）
}
```
过度工程化。
<!-- Bad:end -->

### 验证 GREEN - 观察它通过

```bash
npm test path/to/test.test.ts
```

确认：
- 测试通过。
- 其他测试仍然通过。
- 输出干净（无错误、无警告）。

**测试失败了？** 修正代码，重新验证。必要的话，重新思考。

### REFACTOR - 重构代码

仅在测试通过后：
- 消除重复。
- 改进命名。
- 提取辅助函数。

保持测试通过，不要添加新行为。

### 重复

为下一个功能编写下一个失败的测试。

## 好的测试

| 质量 | 好的 | 差的 |
|------|------|------|
| **精简** | 单一关注点。名称中有"和"？拆分它。 | `test('validates email and domain and whitespace')` |
| **清晰** | 名称描述行为 | `test('test1')` |
| **展示意图** | 展示期望的 API | 模糊代码应该做什么 |

## 为何顺序很重要

### 我先写完代码，再写测试来验证它能用

先写代码再写测试，测试会立即通过。立即通过什么也证明不了：
- 可能测试了错误的东西。
- 可能测试了实现，而非行为。
- 可能遗漏了你忘记的边界情况。
- 你从未看到它捕获过 bug。

测试先行迫使你看到测试失败，证明它确实在测试某些东西。

### 我已经手动测试了所有边界情况

手动测试是临时的。你以为你测试了所有情况，但是：
- 没有测试记录。
- 代码变更时无法重新运行。
- 在压力下容易遗漏情况。
- 我试的时候能用 ≠ 全面覆盖。

自动化测试是系统化的。它们每次以相同方式运行。

### 删除 X 小时的工作太浪费了

沉没成本谬误，时间已经过去了。

真正的"浪费"是保留无法信任的代码，没有真正测试的可运行代码是技术债务。

### TDD 太教条了，务实意味着灵活变通

TDD 本身就是务实的：
- 在 commit 前发现 bug 比事后调试更快。
- 防止回归（测试立即捕获破坏）。
- 记录行为（测试展示如何使用代码）。
- 支持重构（放心修改，测试捕获破坏）。

### TDD 的关键优点

- 事后测试回答"这段代码做了什么？"测试先行回答"这段代码应该做什么？"
- 事后测试受易受实现偏见影响：测试的是构建的东西，而非需求；验证的是记得的边界，而非发现的边界。
- 测试先行强制在实现之前发现边界情况。

事后测试容易得到覆盖率，但失去了测试有效的证明。

## 验证清单

在标记工作完成之前：

- [ ] 每个新函数/方法都有测试。
- [ ] 在实现之前观察了每个测试失败。
- [ ] 每个测试因预期原因失败（功能缺失，而非拼写错误）。
- [ ] 为每个测试编写了简洁的代码使其通过。
- [ ] 所有测试通过。
- [ ] 输出干净（无错误、无警告）。
- [ ] 测试使用真实代码（仅在不可避免时使用 mock）。
- [ ] 覆盖了边界情况和错误场景。

以上情况需全部完成。

## 遇到困难时

| 问题 | 解决方案 |
|------|----------|
| 不知道如何测试 | 写出期望的 API。先写断言。征求人类伙伴的意见 |
| 测试太复杂 | 设计太复杂。简化接口 |
| 必须 mock 一切 | 代码耦合度太高。使用依赖注入 |
| 测试设置庞大 | 提取辅助函数。仍然复杂？简化设计 |

## 测试反模式

- 测试 mock 行为而非真实行为。
- 在不理解依赖的情况下使用 mock。
- 在生产中添加仅用于测试的方法。

## 调试集成

发现了 bug？编写一个能重现它的失败测试。遵循 TDD 循环，测试证明修复有效并防止回归。
