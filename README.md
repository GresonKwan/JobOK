# Job OK 求职 Skill

[![Skill](https://img.shields.io/badge/Codex%20Skill-job--ok-blue)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)

Job OK 是一个面向中文求职者的本地 Codex Skill。

一句话：**不替你编经历，不替你海投，只把你的真实经历变成可投递、可面试、可复盘的求职证据系统。**

适合学生、实习生、应届生和早期职场人，用 Codex 建立自己的求职工作流：

- 挖掘真实经历里的优势；
- 把优势转成岗位信号；
- 整理用户提供的真实 JD；
- 生成岗位匹配表；
- 给出可追溯的简历优化建议；
- 训练自我介绍、项目回答和面试表达；
- 跟踪投递结果并持续复盘。

## 它不做什么

Job OK 不是“自动投递神器”：

- 不编造经历；
- 不承诺 offer；
- 不自动投递；
- 不自动私信 HR；
- 不批量爬取招聘平台；
- 不绕过登录、验证码或平台限制；
- 不替企业做候选人排名或招聘决策。

## 快速安装

### 方式一：个人级安装

```bash
git clone https://github.com/GresonKwan/JobOK.git ~/.codex/skills/job-ok
```

然后重启 Codex 或新开会话，输入：

```text
$job-ok
```

### 方式二：下载 ZIP 后安装

如果 GitHub clone 较慢，可以下载 ZIP，解压后把整个文件夹复制到：

```text
~/.codex/skills/job-ok
```

### 方式三：用安装脚本

```bash
python3 scripts/install_local.py
```

安装到当前项目：

```bash
python3 scripts/install_local.py --project
```

更多说明见 [docs/install-cn.md](docs/install-cn.md)。

## 30 秒开始

在 Codex 里输入：

```text
$job-ok
我是应届生，目标是深圳的 AI 应用实习/产品运营实习。我会上传简历，并粘贴 3 个真实 JD。请先问我必要问题，再帮我建立求职案例目录。
```

Job OK 默认会创建：

```text
job-search-cases/<yyyy-mm-dd-user-slug>/
├── profile.yaml
├── experience-assets.md
├── strengths.md
├── target-roles.csv
├── jobs.jsonl
├── job-matches.csv
├── resume-review.md
├── interview-story-bank.md
├── interview-practice.md
└── application-tracker.csv
```

## 工作流

```text
Intake
  ↓
真实经历资产库
  ↓
优势证据链
  ↓
岗位假设
  ↓
真实 JD 整理
  ↓
岗位匹配表
  ↓
简历优化
  ↓
面试表达训练
  ↓
投递跟踪与复盘
```

## 可选依赖

基础使用不需要安装依赖。只有解析 PDF/DOCX 简历时才需要：

```bash
python3 -m pip install -r requirements-optional.txt
```

国内网络可使用镜像：

```bash
python3 -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements-optional.txt
```

## 目录结构

```text
.
├── SKILL.md
├── agents/openai.yaml
├── references/
├── assets/templates/
├── scripts/
├── examples/quick-start/
└── docs/
```

## 合规边界

用户可以粘贴 Boss 直聘、猎聘、领英、学校就业网等来源的 JD，也可以上传截图、导出表或浏览器可见页面。

Job OK 只整理和分析用户授权提供的信息，不做后台批量抓取，不自动投递，不自动联系招聘方。

更多边界见 [docs/safety-cn.md](docs/safety-cn.md)，常见问题见 [docs/faq-cn.md](docs/faq-cn.md)。

## License

MIT
