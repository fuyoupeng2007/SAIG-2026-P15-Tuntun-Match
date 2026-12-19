# SAIG 2026 · 第 15 题 · 豚豚需求匹配

选手 37 · [在线体验](https://fuyoupeng-p15.onrender.com/) · [演示录屏](https://github.com/fuyoupeng2007/SAIG-2026-P15-Tuntun-Match/releases/download/p15-v1/P15.mp4)

用虚拟学生和模拟求助演示候选排序。先预览 19 位候选人的排序，按空闲时间、距离、意愿和信用解释分数，再确认询问前三位。模拟全部拒绝可换一批，有人接单后停止询问。在现场十题中可查看和导出回执。请勿输入真实学生信息。

在根目录执行 `docker build -t tuntun15 .` 和 `docker run --rm -p 8080:8080 tuntun15`，打开 http://localhost:8080/ 。前端入口 frontend/Demo15.tsx，后端 backend/main.py，部署入口 site15.py。各访客独立演练，服务重启后可能重置。
