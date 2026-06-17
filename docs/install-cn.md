# 安装说明

Job OK 是一个本地 Skill。推荐安装到 `~/.codex/skills/job-ok`，这样每个 Codex 工作区都可以使用。

## 个人级安装

```bash
git clone https://github.com/GresonKwan/job-ok.git ~/.codex/skills/job-ok
```

如果目录已存在，先备份旧版本：

```bash
mv ~/.codex/skills/job-ok ~/.codex/skills/job-ok.backup
git clone https://github.com/GresonKwan/job-ok.git ~/.codex/skills/job-ok
```

## 项目级安装

进入你的项目目录：

```bash
mkdir -p .agents/skills
git clone https://github.com/GresonKwan/job-ok.git .agents/skills/job-ok
```

项目级安装只在当前项目内生效，适合团队项目或课程项目。

## 使用安装脚本

在仓库根目录运行：

```bash
python3 scripts/install_local.py
```

安装到当前项目：

```bash
python3 scripts/install_local.py --project
```

覆盖已有安装：

```bash
python3 scripts/install_local.py --force
```

## 国内网络建议

- GitHub clone 慢时，可以下载 ZIP 后手动复制。
- PDF/DOCX 解析依赖是可选的，不影响基础使用。
- 安装可选依赖时可以使用清华 PyPI 镜像：

```bash
python3 -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements-optional.txt
```

## 验证

重启 Codex 或新开会话后输入：

```text
$job-ok
```

如果能触发 Skill，说明安装成功。
