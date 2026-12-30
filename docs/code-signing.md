# Windows 代码签名（GlobalSign OV + Azure Key Vault）

与 wist-agentd 同一套：证书 GlobalSign OV（大禹安全（长沙）信息科技有限责任公司，
指纹 FC3EC213AF5FDCBA2FF9B42B3E8DEBBAED0028B0，有效期至 2027-12-30），私钥在
Azure Key Vault `dayu-codesigning` Premium HSM（证书名 codesigning4096，不可导出）。

仓库 vars 与 Entra 联合凭据配在公开镜像仓 `dayu-sec/warp-ztna-client`；流水线源文件在
`deploy/client-ci/workflows/release-client.yml` 与 `signing-azure.yml`，由 `Mirror client`
组装进公开仓 `.github/workflows/`；本文件同步为公开仓 `docs/code-signing.md`。

## 触发
推 `client-v*` tag 且仓库 vars `ENABLE_CODE_SIGNING=true` 时，release-client.yml
的 windows job 自动签名：OIDC 登录 Azure → Tauri signCommand 签 app exe 与 MSI →
验签断言指纹/时间戳。关开关则出未签名包。日常 push/PR 不签名。

## 配置清单
- 仓库 vars：`ENABLE_CODE_SIGNING=true`、`AZURE_CLIENT_ID`、`AZURE_TENANT_ID`
  （非机密；不需要 subscription-id，azure/login 用 allow-no-subscriptions）。
- Entra 应用 wist-agentd-signing 加 flexible 联合凭据（普通主体精确匹配，
  tag 通配必须用声明匹配表达式）：
  `claims['sub'] matches 'repo:dayu-sec@267215319/warp-ztna-client@1415293161:ref:refs/tags/client-v*'`
- Key Vault 权限已在该应用上配好（证书 Get/密钥 Sign+Get/机密 Get），无需重复。

## 注意
- 只签自家 app exe 与 MSI；MSI 内的 netbird.exe/wintun.dll 是上游已签名产物，不重签。
- signCommand 只经 CI `--config` 注入，不写进 tauri.windows.conf.json，本地构建不受影响。
- OV SmartScreen 信誉靠下载量累积，初期弹窗不等于签名坏。
- Azure 免费试用约 2027-01-24 到期，需转即用即付，否则 Key Vault 停用、签名中断。
