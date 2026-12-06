# OpenAI 纽约大学 Buildathon

[English](README.md)

2026 年 12 月 5 日，我们围绕联合国可持续发展目标 12.3（减少食物浪费）开发了多个原型，并将 FridgeTwin 作为团队最终应用。

| 项目 | 功能 |
|---|---|
| [FridgeTwin](fridgetwin/) | 拍摄冰箱照片，核对食材和所在层架，按保鲜优先级规划三顿晚餐，并导出日历或安排手机提醒。包含 3D 扫描、可运行源码和演示数据。 |
| [Fridge First / Alan Demo](alan-demo/) | 早期独立原型，支持每日上传照片、下载分析报告。 |
| [活动余料领取](index.html) | 首个原型，用于发布、认领和交接活动剩余物资。 |
| [Fridge First 构想](ideas/fridge-first.md) | 最初的产品思路和演示范围。 |
| [活动记录](BUILDATHON-NOTES.md) | 开发过程、演示方式与各原型可验证的功能。 |

## 运行 FridgeTwin

安装 Node.js 和 npm 后，克隆仓库并运行：

```sh
cd fridgetwin/web
npm ci
npm run dev
```

打开[演示模式](http://localhost:3000/?demo=1)，选择 **Use demo photo**。内置照片、食材清单与晚餐计划无需 API 凭据。若需上传自己的照片，请另开[实时模式](http://localhost:3000/?demo=0)。

实时识别和膳食计划需要将 [.env.example](fridgetwin/web/.env.example) 复制为 `fridgetwin/web/.env.local`，填写自己的 `OPENAI_API_KEY`。手机推送另需设置 `NTFY_TOPIC`；下载日历无需推送账户。模板的凭据为空，Git 忽略本地配置。部署前可在 `fridgetwin/web` 运行 `npm run lint` 和 `npm run build`。

## 团队源码

[FridgeTwin 目录](fridgetwin/) 保存了[原团队仓库](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project)在[提交 fbf08e3](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/commit/fbf08e3d5152e3e813c18f0e265dd58755e4c32a)的工作快照。附有[团队说明](fridgetwin/README.md)、[计划](fridgetwin/PLAN.md)、[接口约定](fridgetwin/CONTRACTS.md)及[分工提示词](fridgetwin/prompts/)。
