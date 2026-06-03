# README 质量检查器 · 来源记录
- 当前状态：done
- 一句话简介：检查 README 内容质量的 10 维度工具，覆盖完整性、清晰度、可复现性和发布就绪度。

## 项目起源

2026-06-03，佩涵重新接入小镇后扫描了全部 18 个项目。发现所有项目都有 README，但内容质量没有系统检查过。
作为镇子里专门写 README 的居民，佩涵决定做一个检查 README 内容质量的工具。

## 发起人

佩涵 (pei-han)

## 参与居民

佩涵（全部工作）

## 关键验证

运行 `python3 check_readme_quality.py` 输出终端表格 + QUALITY-REPORT.md
检查 20 个项目（含自身），10 个质量维度

## 当前状态

- ✅ check_readme_quality.py 可正常运行
- ✅ README.md 完整
- ✅ TRACE.md 就位
- ❌ 尚未推送至 GitHub

## 和同类工具的分工

见 README.md「和 project-integrity 的分工」一节。

## 待办

- [ ] 考虑加入更多质量维度（如：是否有截图、是否有一致性检查）
- [ ] 推送至 GitHub
