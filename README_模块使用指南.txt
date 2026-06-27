高僧祈福服务模块 - 集成使用指南
=====================================

## 概述
这是一个自包含的可嵌入模块，可以直接集成到任何现有网页中而不会影响其他元素。

## 特点
✅ 所有CSS都使用 `mb-` 前缀，避免与其他样式冲突
✅ 不包含全局样式（body、html、font-family等）
✅ 响应式设计（适配手机、平板、电脑）
✅ 独立的HTML结构，易于维护
✅ 所有链接都是可点击的

## 使用方法

### 方法 1：直接包含（推荐）
在你的HTML页面中复制以下代码到需要显示模块的位置：

```html
<!-- 在你的HTML文件中的适当位置粘贴以下内容 -->
<!-- 高僧祈福服务模块开始 -->
<!-- 从 monk_blessing_module.html 复制所有内容 -->
<!-- 高僧祈福服务模块结束 -->
```

### 方法 2：使用 iframe 嵌入
```html
<iframe 
    src="monk_blessing_module.html" 
    width="100%" 
    height="800" 
    frameborder="0" 
    style="border: none;">
</iframe>
```

### 方法 3：使用 JavaScript 动态加载
```html
<div id="monk-blessing-module"></div>

<script>
    fetch('monk_blessing_module.html')
        .then(response => response.text())
        .then(html => {
            document.getElementById('monk-blessing-module').innerHTML = html;
        });
</script>
```

## 模块内容
- 6个祈福服务项目，包括：
  1. 供养僧人 - 链接到网站
  2. 贴金祈福 - 链接到网站
  3. 车祈福 - 链接到WhatsApp
  4. 经文钱桶 - 链接到网站
  5. 冲花水 - 链接到WhatsApp
  6. 日常祈福 - 显示提示信息

## 样式隔离说明
所有CSS类名都使用 `.mb-` 前缀：
- `.mb-container` - 主容器
- `.mb-content-box` - 内容框
- `.mb-header` - 标题区域
- `.mb-services-grid` - 网格布局
- `.mb-service-item` - 单个服务项
- `.mb-circle` - 圆形图标容器
- `.mb-footer` - 页脚

这种命名方式确保不会与你现有网站的CSS产生冲突。

## 背景样式说明
注意：模块依赖于父元素的背景来显示效果。
- 如果需要为模块添加背景，可以在 `.mb-container` 添加背景样式
- 或者在包含模块的外层div添加背景

示例：
```html
<div style="background: linear-gradient(135deg, #6B4423 0%, #D4872C 100%); padding: 40px 20px;">
    <!-- 粘贴模块代码 -->
</div>
```

## 自定义选项

### 修改颜色
编辑CSS中的渐变颜色值：
```css
.mb-circle-1 { background: linear-gradient(135deg, #FFB84D 0%, #FFA500 100%); }
```

### 修改间距
调整 `.mb-services-grid` 的 `gap` 值：
```css
.mb-services-grid {
    gap: 50px; /* 改变数值 */
}
```

### 修改字体
在 `.mb-content-box` 或各元素添加 `font-family` 属性

## 兼容性
✅ Chrome
✅ Firefox
✅ Safari
✅ Edge
✅ 移动浏览器

## 支持的响应式断点
- 桌面: 768px 以上
- 平板: 600px - 768px
- 手机: 600px 以下

## 注意事项
1. 确保父容器有足够的宽度（推荐最小400px）
2. 如果在iframe中使用，需要处理跨域问题
3. WhatsApp链接需要互联网连接
4. 某些链接可能需要用户安装相应的应用

## 遇到问题？
- 检查所有CSS类名是否包含 `mb-` 前缀
- 确认链接URL是否正确
- 在浏览器开发者工具中检查是否有冲突的CSS样式
- 尝试使用不同的集成方法

---
祝使用愉快！🙏