# MoonTV 资源库

接入自定义 MoonTV / LunaTV 远程订阅源或苹果CMS（MacCMS v10）JSON 接口源，在 Muvyo 虚拟库中浏览分类、搜索、选集与播放。

## 配置步骤

1. **填写订阅或源配置**（以下方式可任选其一或叠加）：
   - **远程订阅链接**：直接填入 LunaTV / MoonTV 订阅地址（自动识别 Base58、Base64 或明文 JSON），例如 `https://raw.githubusercontent.com/hafrey1/LunaTV-config/main/LunaTV-config.txt`。
   - **自定义源配置**：支持粘贴 MoonTV `config.json`（含 `api_site`）、Base58 编码串，或按行填写 `名称|接口地址`。
   - **只启用指定源**：当订阅包含几十个源时，建议填入 2–5 个常用源的名称关键词（如 `豆瓣,卧龙,茅台`），只启用这些源。
2. **添加允许访问的域名**：
   在插件「连接设置 → 允许访问的源站与媒体域名」中，每行填入一个公网域名（支持 `*.example.com`），包括：
   - 订阅链接所在域名（如 `raw.githubusercontent.com`）
   - 所启用源站的 API 域名
   - 封面图片域名与 `.m3u8` 播放分片所在的 CDN 域名
3. **挂载虚拟库**：
   保存并启用插件后，前往 Muvyo「封面 & 虚拟库」新建虚拟库，来源选择「MoonTV 资源库」并挑选对应源或分类即可。
