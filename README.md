# LibreTV 数据源管理与订阅使用说明

本文档用于说明如何在 **LibreTV** 中配置、订阅及维护影视点播源（VOD）与直播源（IPTV），解决批量导入报错、订阅链接失效及搜索并发超时等常见问题。

---

## 一、 仓库文件说明

本仓库存放适用于 LibreTV 的标准 `LibreTV-SourceList` 格式 JSON 配置文件：

* **`libretv_4_sources.json`**：极简稳定版（包含 4 个基础点播源，响应最快，适合日常主力搜索）。
* **`libretv_top7_sources.json`**：精选常用版（包含 7 个主流高可用点播源，兼顾片源覆盖率与速度）。
* **`libretv_sources.json` / `libretv_sources_2.json`**：全量备选源库（收录数十个采集接口，适合作为备选池按需开启）。

---

## 二、 订阅直链地址（Raw URL）

在 LibreTV 中添加远程订阅时，**必须使用 `raw.githubusercontent.com` 原始文件直链**，不可填 `.git` 仓库地址或 `/blob/` 网页预览地址：

* **4 源极简版订阅链接**：
  ```text
  https://raw.githubusercontent.com/Biita/LibreTV_SourceList/main/libretv_4_sources.json
  ```
* **7 源精选版订阅链接**：
  ```text
  https://raw.githubusercontent.com/Biita/LibreTV_SourceList/main/libretv_top7_sources.json
  ```
* **全量源库订阅链接**：
  ```text
  https://raw.githubusercontent.com/Biita/LibreTV_SourceList/main/libretv_sources.json
  ```

---

## 三、 导入与订阅步骤

### 1. 通过「数据源订阅」导入（推荐）
1. 打开 LibreTV 网页端，点击右上角 **设置**（齿轮图标）。
2. 进入 **源管理 → 数据源订阅**。
3. 在输入框中粘贴上方的 **Raw 订阅直链**，点击 **订阅**。
4. 切换到 **源管理 → 点播源**，点击筛选栏的 **来自订阅** 即可查看已导入的接口。

### 2. 更新订阅与分享
* **更新订阅**：当仓库中的 JSON 文件更新后，进入 **数据源订阅** 点击对应订阅右侧的 **同步/刷新** 按钮即可拉取最新列表。
* **生成分享链接**：若已在本地整理好源列表，可直接在 **数据源订阅** 页面点击 **发布为链接** 生成临时分享订阅地址。

---

## 四、 常见问题与避坑指南

### 1. 提示「订阅内容格式不正确（缺少 sources / liveSources 数组）」
* **原因**：填入的是 GitHub 网页链接（含 `/blob/`）或 `.git` 克隆地址，返回的是 HTML 页面而非纯 JSON 数据。
* **解决**：在 GitHub 文件页面点击右上角 **Raw** 按钮，复制地址栏中的 `raw.githubusercontent.com` 链接重新订阅。

### 2. 在「设置 → 数据」导入时提示「不是 LibreTV 的配置文件」
* **原因**：「设置 → 数据 → 导入配置」仅支持导入整机备份文件（`LibreTV-Settings_*.json`），不支持直接导入纯源列表。
* **解决**：请改用 **设置 → 源管理 → 数据源订阅** 进行导入。

### 3. 搜索时提示大量「超时」或搜索结果为空
* **原因**：同时启用的点播源过多（例如一次性开启 50+ 个源），会导致搜索时浏览器/服务端并发请求拥堵、触发目标站点限流，进而使可用源被系统自动暂停。
* **解决**：
  1. **控制启用数量**：日常搜索建议只保留 **4 ~ 7 个**主力源（推荐使用 `libretv_4_sources.json` 或 `libretv_top7_sources.json`），其余源取消勾选作为备用。
  2. **手动恢复源状态**：进入 **点播源** 列表，找到显示冷却倒计时或被暂停的源，点击 **恢复** 并重新勾选。
  3. **清理无效接口**：切勿将 `?url=` 结尾的第三方视频解析接口（Jx 解析）填入点播源，此类接口无法用于搜索且会拖慢整体响应。

### 4. 自部署网络与代理说明
* 若在 Docker 或自建服务器部署 LibreTV 时部分采集站无法访问，请检查服务端环境变量是否正确配置了 `HTTP_PROXY` / `HTTPS_PROXY`（Node.js 进程默认不会继承系统级代理）。

---

## 五、 标准 JSON 格式参考

如需自行增删接口，请保持以下 JSON 结构（注意合法逗号与双引号）：

```json
{
  "sources": [
    {
      "name": "示例点播源",
      "url": "https://example.com/api.php/provide/vod/",
      "adult": false
    }
  ],
  "liveSources": [
    {
      "name": "示例直播源",
      "url": "https://example.com/live.m3u",
      "epg": "https://example.com/epg.xml"
    }
  ]
}
```