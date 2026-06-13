# rymo-az-hub

Azure / Microsoft 系クラウド基盤の設計・検証・運用標準化を整理するプロフィール用ハブです。

扱う範囲は、Azure Governance / Policy / RBAC / Bicep、Azure Virtual Desktop、Microsoft Entra ID / Intune、AD DS / DNS、Microsoft Entra Cloud Sync、CloudOps Runbook です。
単体の構築手順ではなく、責任分界、監査性、再実行性、公開時の情報保護まで含めて整理することを重視しています。

## Featured portfolios

| Repository | Theme | Focus |
|---|---|---|
| [azure-platform-governance-portfolio](https://github.com/rymo-az-hub/azure-platform-governance-portfolio/tree/public-review-v1) | Azure Governance / Policy Baseline | Azure Policy、RBAC、Tag、Log、Cost、Bicep、What-If、Validate、Teardown、Evidence |
| [m365-avd-ad-cloudsync-portfolio](https://github.com/rymo-az-hub/m365-avd-ad-cloudsync-portfolio/tree/public-review-v1) | Microsoft 365 / AVD / AD DS / Cloud Sync | Entra ID、Intune、AVD、AD DS、Cloud Sync、PHS、Sign-in logs、CloudOps Runbook |

## How to read this profile

- Azure基盤統制、Policy、RBAC、Bicep、What-If / Validate の流れは `azure-platform-governance-portfolio` に整理しています。
- Microsoft 365、AVD、AD DS、Entra Cloud Sync、Intune を組み合わせた運用検証は `m365-avd-ad-cloudsync-portfolio` に整理しています。
- このリポジトリでは、上記2つへの導線と、クラウド基盤・運用設計・自動化に関する技術軸を簡潔に示します。

## Portfolio focus

### Azure Governance / Policy Baseline

Azure利用を広げる前に必要となる最小限の統制基盤を、SubscriptionスコープのPoCとして整理しています。

主な確認範囲は、Azure Policy、RBAC、Tag標準、Log / Monitoring、Cost管理、例外運用、Evidence、Bicep、Azure CLI / PowerShellです。

What-If、Deploy、Validate、Teardownまでを通し、設計だけでなく、検証・後片付け・公開用証跡まで含めて扱っています。

### Microsoft 365 / AVD / AD DS / Cloud Sync

小規模企業を想定し、Microsoft 365、Microsoft Entra ID、Microsoft Intune、Azure Virtual Desktop、AD DS、Microsoft Entra Cloud Sync、Password Hash Sync を組み合わせたクラウド・ハイブリッド基盤を検証しています。

AVD接続、Intune準拠、Cloud Sync通常同期、Graph確認、PHSサインイン、Sign-in logs確認、検証後のVM停止までをRunbookと公開用Evidenceで整理しています。

## Technical areas

- Azure Governance / Azure Policy / RBAC
- Bicep / Azure CLI / PowerShell
- Azure Virtual Desktop
- Microsoft Entra ID
- Microsoft Intune
- AD DS / DNS
- Microsoft Entra Cloud Sync
- Password Hash Sync
- CloudOps Runbook
- Evidence / Publication control

## Design principles

- 作業ログではなく、設計意図・判断理由・運用影響が追える形にする
- What-If / DryRun / Validate / Teardown を重視する
- 実務との差分、責任分界、制約、リスクを明示する
- 公開版にはraw evidence、スクリーンショット原本、CSV/JSON原本、Tenant ID、Object ID、UPN、IP、token、passwordを含めない
- README、docs、Runbook、Evidenceの役割を分けて整理する

## Notes

各リポジトリは個人検証用のポートフォリオです。
実案件の本番設計ではなく、設計・検証・運用整理・公開統制の考え方を示すための公開用成果物として整理しています。
