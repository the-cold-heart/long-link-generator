# 长链接生成器

一个纯前端的长链接生成器，将原始链接和创建时间编码为二进制格式（0=c, 1=n）。

> 本项目使用 Qwen3-Coder 开发

## 🌟 功能特点

- **纯前端实现**：无需后端支持，所有功能都在浏览器中完成
- **自动跳转**：访问生成的长链接会自动跳转到原始链接
- **二进制编码**：使用创新的 c/n 编码方式（0=c, 1=n）
- **双向转换**：支持生成和解码长链接
- **响应式设计**：完美适配移动端和桌面端
- **美观界面**：现代化的渐变色彩设计

## 🚀 使用方法

### 1. 生成长链接
1. 在输入框中填写原始链接
2. 点击"生成长链接"按钮
3. 复制生成的长链接

### 2. 自动跳转
- 直接访问生成的长链接，页面会自动跳转到原始链接

### 3. 手动解码
1. 在解码区域输入编码后的链接
2. 点击"解码链接"按钮
3. 查看原始链接和创建时间信息

## 🔧 技术实现

### 编码原理
- 将原始链接和时间戳组合成字符串
- 转换为二进制格式
- 将 `0` 替换为 `c`，`1` 替换为 `n`
- 存储在URL的锚点（hash）部分

### 核心算法
```javascript
// 字符串转二进制编码
function stringToBinary(str) {
    let binary = '';
    for (let i = 0; i < str.length; i++) {
        let charCode = str.charCodeAt(i);
        let charBinary = charCode.toString(2).padStart(8, '0');
        binary += charBinary;
    }
    return binary.replace(/0/g, 'c').replace(/1/g, 'n');
}

// 二进制解码转字符串
function binaryToString(binaryStr) {
    let binary = binaryStr.replace(/c/g, '0').replace(/n/g, '1');
    let str = '';
    for (let i = 0; i < binary.length; i += 8) {
        let byte = binary.substr(i, 8);
        if (byte.length === 8) {
            let charCode = parseInt(byte, 2);
            str += String.fromCharCode(charCode);
        }
    }
    return str;
}
```

## 📱 兼容性

- 现代浏览器（Chrome, Firefox, Safari, Edge）
- 移动端浏览器
- 支持 HTTPS 环境下的剪贴板API

## 🛠️ 部署方式

### 静态部署
1. 下载 `index.html` 文件
2. 部署到任何静态网站托管服务：
   - GitHub Pages
   - Vercel
   - Netlify
   - 云服务器

### 本地使用
直接在浏览器中打开 `index.html` 文件即可使用。

## 🔒 安全性

- 所有数据存储在URL中，不涉及服务器存储
- 原始链接和时间信息对用户可见
- 无用户数据收集
- 纯静态文件，无安全风险
