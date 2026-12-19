# AI 短剧技能发布中心

[查看可下载版本](https://github.com/Abramfreemm/AI-Drama-Skill-Releases/releases)

## 下载与安装

1. 按技能名称查看版本说明。预发布版供内部试用。
2. 展开 Assets，下载以技能名和版本号命名的 ZIP 及同版本 JSON。GitHub 自动生成的 Source code 仅包含本仓库的说明文件。
3. 在 macOS 上执行 `shasum -a 256 文件名.zip`，与 JSON 的 sha256 对照。仅从可信来源安装。校验和用于发现文件损坏。
4. 备份旧版技能，解压 ZIP，将包含 SKILL.md 的目录放入 ~/.codex/skills/。重新启动宿主。保留原项目和设置。

## 短剧站位规划师

技能标识为 `drama-blocking`。需要 Python 3.10+ 和 Blender 5.3。安装后使用 `$drama-blocking` 并指定剧本与集数范围。首次使用请在独立项目测试。
