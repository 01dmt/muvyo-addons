# 01dmt Muvyo 插件仓库

个人 Muvyo 第三方插件发布仓库（命名空间：`01dmt`）。

## 安装方式

在 Muvyo「设置中心 → 插件 → 第三方插件 → 插件仓库」中添加本仓库地址即可浏览并安装插件。

## 本地开发与发布流程

1. 在 `src/01dmt.<插件名>/` 下编写源码（`manifest.json`、`main.js`、`README.md`）。
2. 本地调试打包：
   ```bash
   python3 mv_addon.py sign ./src/01dmt.<插件名> --zip --no-encrypt
   ```
3. 正式签名并更新仓库索引：
   ```bash
   python3 mv_addon.py sign ./src/01dmt.<插件名> -o .
   python3 mv_addon.py verify ./plugins/01dmt.<插件名>
   ```
4. 仓库索引签名（首次需先生成私钥 `repo-signing.pem`，切勿提交）：
   ```bash
   # 仅首次执行
   python3 scripts/sign_index.py init-key --key repo-signing.pem

   # 每次发布执行
   python3 scripts/sign_index.py sign --key repo-signing.pem
   python3 scripts/sign_index.py verify
   ```
5. 仅提交加密签名产物（`index.json`、`index.json.sig`、`plugins/`）。
