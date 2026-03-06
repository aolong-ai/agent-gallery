# Browser Automation 常用代码片段

## 基础操作

### 打开并等待加载
```javascript
// 打开页面
{action: "open", url: "https://example.com"}

// 等待 2 秒让页面加载
{action: "act", request: {kind: "wait", timeMs: 2000}}

// 获取快照
{action: "snapshot"}
```

### 截图对比
```javascript
// 截图
{action: "screenshot", type: "png"}

// 带偏移截图
{action: "screenshot", type: "png", x: 0, y: 0, width: 800, height: 600}
```

## 表单操作

### 填写输入框
```javascript
{action: "act", request: {
  kind: "type",
  ref: "e5",
  text: "要输入的文字"
}}
```

### 清空输入框
```javascript
{action: "act", request: {
  kind: "type",
  ref: "e5",
  text: ""
}}
```

### 下拉选择
```javascript
// 点击打开下拉
{action: "act", request: {kind: "click", ref: "e10"}}

// 选择选项（需要先 snapshot 看到选项）
{action: "act", request: {kind: "click", ref: "e11"}}
```

### 提交表单
```javascript
{action: "act", request: {
  kind: "click",
  ref: "e15",
  submit: true
}}
```

## 等待策略

### 等待元素出现
```javascript
{action: "act", request: {
  kind: "wait",
  ref: "e20",
  timeMs: 10000
}}
```

### 等待元素消失
```javascript
{action: "act", request: {
  kind: "wait",
  textGone: "loading",
  timeMs: 10000
}}
```

### 等待导航
```javascript
// 点击后等待新页面
{action: "act", request: {
  kind: "click",
  ref: "e25"
}}
// 再 snapshot 确认
{action: "snapshot"}
```

## 滚动操作

### 滚动到指定位置
```javascript
{action: "act", request: {
  kind: "scroll",
  height: 500  // 向下滚动 500px
}}

{action: "act", request: {
  kind: "scroll",
  height: -500  // 向上滚动
}}
```

### 滚动到元素可见
```javascript
{action: "act", request: {
  kind: "click",
  ref: "e30",
  slowly: true  // 缓慢滚动使元素可见
}}
```

## 高级操作

### 拖拽元素
```javascript
{action: "act", request: {
  kind: "drag",
  startRef: "e40",
  endRef: "e45"
}}
```

### 悬停
```javascript
{action: "act", request: {
  kind: "hover",
  ref: "e50"
}}
```

### 执行 JavaScript
```javascript
{action: "act", request: {
  kind: "evaluate",
  fn: "document.querySelector('.modal').style.display = 'none'"
}}
```

### 文件上传
```javascript
{action: "act", request: {
  kind: "fill",
  ref: "e60",
  values: ["/path/to/file.png"]
}}
```

## 调试技巧

### 查看元素信息
使用 snapshot 后，检查返回的每个元素的：
- role: 角色（button, textbox, link 等）
- name: 可访问名称
- ref: 唯一引用

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| 元素找不到 | 增加 wait 等待加载 |
| 点击无效 | 尝试用 ref 或使用 slowly |
| 输入被覆盖 | 先 click 聚焦再输入 |
| 页面跳转 | 跳转后重新 snapshot |

## 完整示例：登录 GitHub

```javascript
// 1. 打开登录页
{action: "open", url: "https://github.com/login"}

// 2. 获取页面结构
{action: "snapshot"}

// 3. 输入用户名 (假设 ref 是 e5)
{action: "act", request: {
  kind: "type",
  ref: "e5",
  text: "your-username"
}}

// 4. 输入密码 (假设 ref 是 e8)
{action: "act", request: {
  kind: "type",
  ref: "e8",
  text: "your-password"
}}

// 5. 点击登录按钮 (假设 ref 是 e10)
{action: "act", request: {
  kind: "click",
  ref: "e10"
}}

// 6. 等待跳转并验证
{action: "act", request: {kind: "wait", timeMs: 3000}}
{action: "snapshot"}
```
