# GitHub 更新发布目录

此目录只用于整理将要上传到 GitHub Release 的公开更新文件。

## 目录约定

- `releases/<版本号>/`：某一版本待发布的安装包和更新清单。
- 例如：`releases/0.1.1/SeeyonSuperClient-Setup-0.1.1.exe`
- 同目录必须放置：`update-manifest.json`

## 安全要求

只允许放入通过下列方式构建的升级安装包：

```powershell
.\scripts\release\build-installer.ps1 -WithoutPrivateConfiguration
```

严禁放入或上传：私有配置、`.env`、`*.local.json`、临时私有 ZIP、或默认验证安装包（它可能包含无感导入私有配置的内容）。

## 发布流程（后续执行）

1. 将版本同步为目标版本，例如 `0.1.1`。
2. 构建不含私有配置的安装包。
3. 在本目录创建 `releases/<版本号>/`，复制安装包。
4. 使用 `publish-update-manifest.ps1` 生成同目录的 `update-manifest.json`。
5. 仅把该目录的 `.exe` 和 `update-manifest.json` 上传到公开 GitHub Release。

> 当前目录只是本地发布整理区；没有执行上传，也没有复制任何现有安装包。

## 下载地址

 https://github.com/pengbingxin/github-release/releases
