# AI Training Landing

一个参考 **OpenMAIC 风格** 重构的 AI 教学培训平台官网落地页，适合：

- 企业 AI 内训
- 训练营招生页
- 顾问服务官网
- 课程交付介绍页
- GitHub + Vercel 快速部署

## 在线预览

- Vercel: https://ai-training-landing-mauve.vercel.app
- GitHub: https://github.com/kelcey2023/ai-training-landing

## 这个项目现在包含什么

- 更接近产品官网的首页结构
- Open-style 项目表达方式
- 企业培训 / 招生 / 顾问三类场景说明
- 合作方式与 FAQ
- 报名按钮 / 静态表单区
- 微信二维码展示区（当前为占位样式，可替换真实二维码）

## 文件结构

```bash
.
├── index.html      # 主页面
├── vercel.json     # Vercel 静态部署配置
└── .gitignore
```

## 本地预览

任选一种：

```bash
python3 -m http.server 8765
```

然后打开：

```bash
http://127.0.0.1:8765/
```

## 部署到 Vercel

这个项目是纯静态 HTML，可直接导入 Vercel：

1. 导入 GitHub 仓库
2. Framework 选择 `Other`
3. 直接 Deploy

通常不需要额外构建命令。

## 推荐下一步

### 1. 替换真实信息
建议优先替换这些内容：

- 品牌名
- 联系邮箱
- 微信二维码
- 报名表单跳转链接
- 真实案例与客户名

### 2. 接入真实表单
当前页面中的表单是静态展示版，建议接到：

- 飞书表单
- Google Form
- Typeform
- 问卷星
- 自建表单接口 / webhook

### 3. 绑定自定义域名
可在 Vercel 中绑定：

- `www.yourdomain.com`
- `train.yourdomain.com`
- `ai.yourdomain.com`

## 适合继续扩展的方向

- 多页面官网
- 课程详情页
- 讲师页
- 案例页
- 学员报名页
- 后台表单管理
- CRM / 飞书表格联动

## License

如需商用，建议根据你的品牌和业务继续二次改造后再正式投放。
