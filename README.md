# 阿里云 OSS 图片测试项目

一个简单的 Vue 3 项目，用于测试阿里云 OSS 图片的访问和显示。

## 功能特性

- 输入 OSS 图片 URL 进行预览测试
- 预设 URL 快速测试
- 实时显示图片加载状态
- 响应式设计，支持各种屏幕尺寸

## 技术栈

- Vue 3 (Composition API)
- Vite
- JavaScript

## 安装和运行

### 1. 安装依赖

```bash
npm install
```

### 2. 开发模式运行

```bash
npm run dev
```

项目将在 http://localhost:3000 启动

### 3. 构建生产版本

```bash
npm run build
```

### 4. 预览生产版本

```bash
npm run preview
```

## 使用说明

1. 在输入框中输入阿里云 OSS 图片的完整 URL
2. 点击"测试图片"按钮或按回车键
3. 图片将在下方预览区域显示
4. 如果图片加载失败，会显示错误提示

### OSS URL 格式

```
https://your-bucket.oss-cn-region.aliyuncs.com/path/to/image.jpg
```

其中：
- `your-bucket`: 你的 OSS Bucket 名称
- `cn-region`: 区域代码，如 `cn-beijing`、`cn-shanghai`、`cn-hangzhou`
- `path/to/image.jpg`: 图片在 OSS 中的路径

## 注意事项

1. 确保 OSS Bucket 已设置正确的访问权限（公共读或已签名 URL）
2. 如果遇到跨域问题，请在 OSS 控制台配置 CORS 规则
3. 私有 Bucket 需要使用签名 URL 访问

## 作者

zentrix566

## 许可证

MIT
