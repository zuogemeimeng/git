# 知衡阅卷 —— 多学科试卷智能批阅与知识诊断系统

上传试卷图片和答题内容，结合 PPT、教材等资料批改试卷，给出分数、错误原因和正确答案。

## 目录结构

| 文件夹 | 内容 |
| --- | --- |
| `1-template` | 原始 Skill 代码（exam-paper-review，含 SKILL.md、references、assets、scripts） |
| `2-front` | 前端页面：login.html、home.html、css、js |
| `3-back` | 后端：Python 标准库，server.py / user_store.py / yanzhengma.py / demo_store.py / upload_store.py |
| `4-start` | 启动器：知衡阅卷.exe（双击启动并打开浏览器）+ 启动器源码 + 使用说明.txt |
| `5-data` | 内置样例数据 sample_data.json（《离散数学》期中卷 15 题，67/100），不自动加载，由管理员在网页上手动导入 |

## 快速开始

1. 解压或克隆本仓库，进入 `4-start`，双击 `知衡阅卷.exe`。
2. 浏览器自动打开 `http://127.0.0.1:8765/login.html`；没有自动打开就手动输入。
3. 管理员账号 `zuogemeimeng` 和 `15723209543`，密码都是 `123456`（固定，不能修改，也不能被注册）；普通用户在登录页自行注册。
4. 登录后：左侧选模块 → 中间选操作 → 右侧看结果 → 底部「下载报告」。
5. 管理员在「用户信息管理 → 导入样例数据」里点「导入内置样例」，各模块才有结果可看。
6. 「上传资料」模块（左边第一个）可以传真实的试卷/答卷文件（jpg/png/pdf/docx/pptx/txt/md/zip，单个 8MB 以内）。
   首次启动时若 `uploads` 是空的，程序会把 5-data/default_uploads 里的三份默认资料（试卷、张三答卷、参考答案）放进去，方便测试。

用户数据保存在桌面 `data/users.json`，上传的文件在桌面 `data/uploads`（首次启动自动创建）。

## 八大模块

材料清点 → 题目识别 → 独立求解 → 逐题批阅 → 失分诊断 → 知识精讲 → 原思路订正 → 整卷报告，另有「用户信息管理」。

## 说明

- 样例数据为内置样例，仅供功能演示，不是真实学生答卷。
- `1-template` 内的材料遵循其自带的 LICENSE.md。
