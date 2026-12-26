# 不断更排期台

**面向本地生活代运营团队的短视频库存和制作排期工具。**

同时服务多个商家时，按每家店的更新规则算出库存还能撑多久，以及最晚哪天要写本、拍摄和开剪。

[下载并本地体验](https://github.com/DAYKKK03/shangjiapaiqi/archive/refs/heads/main.zip) · [部署说明](#静态部署) · [报告问题](https://github.com/DAYKKK03/shangjiapaiqi/issues)

## 产品功能

| 工作场景 | 排期台能做什么 |
| --- | --- |
| 查哪家店快断更 | 按单数日、双数日或自定义星期计算发片日、库存覆盖日期和预计断更日。 |
| 倒推制作节点 | 从预计断更日反推出最晚写本、拍摄和开剪时间。 |
| 盯拍摄进度 | 用批次看板查看阶段和逾期情况，完成批次后自动补入库存。 |
| 排处理优先级 | 红色表示无库存或 3 天内预计断更，黄色表示 7 天内预计断更，其余显示绿色。 |

## 直接使用

1. [下载 ZIP](https://github.com/DAYKKK03/shangjiapaiqi/archive/refs/heads/main.zip) 并解压。
2. 在浏览器打开解压目录中的 `index.html`，用内置商家示例体验库存、排期和批次操作。
3. 修改的记录保存在当前浏览器。可点击右上角「恢复示例数据」重置体验。

当前为本地运行的静态版。数据保存在当前浏览器的 `localStorage`，不会跨设备或浏览器同步。

## 静态部署

- **Vercel**：导入仓库，Framework Preset 选 `Other`，使用仓库根目录。配置见 [vercel.json](vercel.json)。
- **Netlify**：导入仓库，Publish directory 填 `.`。配置见 [netlify.toml](netlify.toml)。

两种方式均无需安装依赖或运行构建命令。

## 飞书模板

- [飞书多维表格搭建说明](feishu-bitable-setup.md)
- [搭建操作清单](templates/飞书搭建操作清单.md) · [每日使用 SOP](templates/每日使用SOP.md)
- [商家总览表 CSV](templates/商家总览表_初始化.csv) · [拍摄批次表 CSV](templates/拍摄批次表_初始化.csv)

## 产品维护

由 [Kael](https://github.com/DAYKKK03) 独立开发与维护，属于同一组内容生产工具。[脚本工坊](https://github.com/DAYKKK03/script-workshop-core)负责选题和脚本生产。
