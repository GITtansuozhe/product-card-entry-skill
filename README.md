# 商品卡片资料整理 Skill

协助 AI 根据选品表核对商品、规格、售价、货款、运费和视频，并填写商品整理插件中的卡片。默认保留未保存状态，由使用者检查。

## 安装

在支持 Agent Skills 的 Codex 中，告诉助手：

```text
从 https://github.com/GITtansuozhe/product-card-entry-skill 安装 product-card-entry 技能
```

也可以将仓库中的 `product-card-entry` 文件夹复制到 `~/.codex/skills/product-card-entry`，然后重新启动 Codex。其他支持 SKILL.md 格式的 AI 工具可按其技能安装方式使用；浏览器控制和插件支持取决于具体工具。

## 使用

例如：“使用 product-card-entry，核对我的选品表中指定商品，填写已导入的商品卡片，填完不要保存。”首次使用时提供选品表和工作表、目标商品、店铺、插件位置、广告账号及视频分配规则。表格列以实际表头为准。

需要有权限访问选品表和插件，以及可用的浏览器操作工具。它是给 AI 的操作说明，并非独立软件；不会自行绕过登录或验证。保存、创建记录和商品发布须按使用者指示进行。建议先用少量商品验证实际页面。
