---
name: browser-automation
description: 浏览器自动化测试与网页数据抓取。用于：UI自动化测试、网页截图、动态内容抓取、表单自动填写、页面交互操作。
---

# Browser Automation Skill

使用 OpenClaw 内置的 browser 工具进行浏览器自动化。

## 常用操作

### 1. 打开网页
```
browser(action=open, url="https://example.com")
```

### 2. 获取页面快照
```
browser(action=snapshot)
```
返回页面 DOM 结构，可用于定位元素。

### 3. 截图
```
browser(action=screenshot, type="png")
```

### 4. 点击元素
```
browser(action=act, request={
  kind: "click",
  ref: "e12"  // snapshot 返回的元素引用
})
```

### 5. 输入文本
```
browser(action=act, request={
  kind: "type",
  ref: "e12",
  text: "hello world"
})
```

### 6. 滚动
```
browser(action=act, request={
  kind: "scroll",
  height: 500
})
```

### 7. 等待元素出现
```
browser(action=act, request={
  kind: "wait",
  ref: "e12",
  timeMs: 5000
})
```

## 工作流程

### 抓取动态网页内容
1. `browser(action=open, url=...)` 打开页面
2. `browser(action=snapshot)` 获取 DOM
3. 分析需要操作的元素引用
4. 使用 `act` 进行点击/输入等操作
5. 再次 snapshot 获取结果

### UI 自动化测试
1. 打开目标页面
2. 截图作为基线
3. 执行操作（点击、填表等）
4. 再次截图对比
5. 报告差异

### 登录流程
1. 打开登录页
2. snapshot 找到用户名/密码输入框
3. 使用 kind:type 输入账号密码
4. 找到登录按钮并 click
5. 验证是否登录成功

## 元素定位

使用 snapshot 返回的引用（ref）：
- `ref` 是元素在当前 snapshot 中的唯一 ID
- 同一元素在连续 snapshot 中 ID 可能变化
- 建议用 `refs="aria"` 获取更稳定的 aria ref

## 注意事项

- 动态内容页面先等待加载完成再操作
- 敏感操作（登录、支付）先确认用户
- 定期检查页面结构是否变化
- 使用 `compact=true` 减少返回数据量
