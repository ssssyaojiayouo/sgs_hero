# 三国杀 · 将魂合成数据可视化

静态站点：**前端只读展示**，**数据层是仓库里的一个 JSON 文件**，**管理端用于离线更新数据**。部署到 GitHub Pages 后，任何人通过网址即可访问前端。

## 文件结构（全部位于仓库根目录，没有子文件夹）

```
.github/workflows/deploy.yml   push 后自动部署（GitHub 只认仓库根目录的这个位置）
index.html                    公开前端：14 张图表 + 武将档案，只读
admin.html                    管理端：录入 / 编辑 / 删除 / 批量粘贴 / 导出 JSON
data/data.json                数据层：前端每次打开都读取它 ← 你唯一需要更新的文件
.nojekyll                     空文件，让 Pages 原样发布（勿删）
README.md                     本说明
部署步骤.md                   逐步操作指南
```

> 前端用相对路径 `./data/data.json` 读数据，管理端同理。所以 `data/` 这一层文件夹要保留，但它只是数据目录，不是站点目录。

## 一、生成网页链接

1. 在 GitHub 新建**公开**仓库，分支名保持 `main`；把上面这些文件**直接放在仓库根目录**（不要套任何外层文件夹）。
2. **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
3. push 后 `.github/workflows/deploy.yml` 自动运行，Actions 页显示绿色对勾后，网址为：

```
https://<你的GitHub用户名>.github.io/<仓库名>/
```

若用户名 `ssssyaojiayouo`、仓库仍叫 `sgs_hero_satistic`，链接即：

```
https://ssssyaojiayouo.github.io/sgs_hero_satistic/
```

工作流上传的是仓库根目录（`path: .`），因此 `index.html` 正好落在站点根路径，网址最干净。

> 隐藏文件提醒：用网页端「Add files via upload」拖文件夹时，`.github/`、`.nojekyll` 这类以点开头的文件**会被浏览器跳过**。请按 `部署步骤.md` 的命令行方式推送，或用「Create new file」手工新建这两个文件。

## 二、随时更新数据（后端）

前端不会写入任何东西，数据完全来自 `data/data.json`。更新流程：

1. 打开 `admin.html`（**本地双击**打开即可；也可访问 `https://<用户名>.github.io/<仓库名>/admin.html`，联网打开时会自动拉取仓库里的最新数据）。
2. 用「＋ 新增武将」、档案表的「编辑 / 删除」、详情里的「追加一次半价开放」或「批量粘贴录入」修改数据。改动即时反映在管理端的全部图表上，并暂存在浏览器本地。
3. 点 **「↓ 导出 JSON」**，得到备份文件。
4. 用该文件**覆盖**仓库中的 `data/data.json`，commit & push。
5. GitHub Actions 自动重新部署；访客刷新前端页面即可看到新数据（前端对 `data/data.json` 使用 `no-store`，不会读旧缓存）。

小提示：
- 管理端的修改只影响**你自己浏览器**，不会改动线上内容；只有把导出的 JSON 提交到仓库才会生效。
- 「导入 JSON」可把线上 `data/data.json` 载回管理端继续编辑；「恢复为 Excel 原始数据」可回到初始快照。
- 若不想把管理端公开，可删除仓库里的 `admin.html`，仅在本机保留一份用于更新数据，前端完全不受影响。

## 三、说明

- 本地直接双击 `index.html` 时浏览器会阻止读取本地 JSON，此时会**自动回退到页面内置的初始快照**（仅用于预览）；挂到 GitHub Pages 后自动切换为读取 `data/data.json`。
- 页面里写死的统计数字（档位数、事件数、武将数、统计区间等）均为运行时注入，后端更新数据后文案会自动跟着变，无需改 HTML。
- 前端不依赖任何外部库、CDN 或第三方服务，图表全部为内嵌 SVG。
