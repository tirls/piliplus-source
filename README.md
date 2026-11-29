# PiliPlus 自托管源

每天从 [PiliPlus 官方 Releases](https://github.com/bggRGjQaUbCoE/PiliPlus/releases) 生成 SideStore / AltStore 源（`apps.json`）。

- 只读取官方仓库 `bggRGjQaUbCoE/PiliPlus`
- 每次生成后检查：所有下载地址必须以 `https://github.com/bggRGjQaUbCoE/PiliPlus/releases/download/` 开头，否则中止、不提交
- 生成工具 altgen 固定在 0.2.12 版本，不会自动升级

## 设置步骤

1. 在 GitHub 新建一个**公开**仓库（不要 fork），例如 `piliplus-source`。
2. 把这个文件夹里的文件上传进去，包括 `.github/workflows/update-source.yml`。
3. 打开仓库的 **Settings → Actions → General**，在 **Workflow permissions** 里选择 **Read and write permissions**，保存。
4. 打开 **Actions** 标签页，选中 **Update source**，点 **Run workflow** 手动运行一次。运行成功后，仓库里会出现 `apps.json`。
5. 在 SideStore → **Sources** → **+** 里添加：

   ```
   https://raw.githubusercontent.com/tirls/piliplus-source/main/apps.json
   ```

6. 从这个源安装 PiliPlus。之后官方发布新版本，第二天这个源就会更新，SideStore 也会提示更新。

## 维护

- 如果仓库连续 60 天没有新提交，GitHub 会停用定时任务，停用前会发邮件。收到邮件后，到 Actions 页面点 **Enable workflow** 就能恢复。
- 如果 workflow 失败并提示“发现非官方下载地址”，说明生成结果不正常。这时源不会更新，先别安装新版本。
