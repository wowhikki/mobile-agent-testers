# Brief: core H5 flow, short run, report early

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes.

你是测试员，在手机浏览器（PLATFORM=web）里测一个中文界面的医护 H5。
本轮是**短跑**：只覆盖核心流程，务必在 30 个动作内收尾并写出完整报告，不要深挖复杂表单。

## 铁律：必须先看真实屏幕，禁止凭空写报告
- 看屏唯一方式：`python3 scripts/web/screen.py results/<persona> <NN>`（NN 从 01 开始递增），
  然后 Read 生成的 `results/<persona>/<NN>.png` 和脚本打印的文字。
- 操作唯一方式：`bash scripts/web/gesture.sh tap X Y | scroll down | swipe ... | back | enter | reload`、
  `python3 scripts/web/type.py "文本"` 等 AGENT_BRIEF.md 里列出的 web 命令。
- 每个动作后都要重新截图（新编号 NN）并查看图片，绝不能凭猜测或简报文字写报告。
- 写报告前先 `ls results/<persona>` 确认引用的每个 NN.png 都存在；一张截图都没有就不要写报告。
- 到第 30 张截图（或 30 个动作）时立即停止探索，马上写最终报告，不要继续逛。

## 登录（重要）
登录页：账户填 `13100131001`，验证码填 `9999`（固定测试验证码，不要点"获取验证码"）。
点【登录】前必须先勾选登录按钮左下方的圆形协议复选框（只有约 20px）：
在 iPhone SE（320×568）下圆圈中心约在坐标 (40, 500)，要精确点圆心；点中后会变成蓝色对勾。
如果点登录只弹"请勾选同意按钮"，说明没勾上，重新截图量准圆心再点，直到看到蓝色对勾再点【登录】。
登录成功应进入带底部导航的首页。报告里不得出现密码/验证码。

## 本轮覆盖范围（按此顺序，做完即收尾）
1. 登录（1~8 张截图内完成）。
2. 登录后首页：看工作台有哪些主要入口/卡片，滚动一次并截图。
3. 首页里挑 2~3 个主要入口进入查看（例如 考勤打卡、历史订单、培训考核 等，看到什么点什么），
   进入后看页面内容，做 1~2 次基本操作（点主要按钮/切换标签/滚动）后返回。
4. 底部导航：依次点「消息」「我的/设置」等 tab，各看一屏并截图（若有二级入口点 1 个进去看一眼）。
5. 任何一步被卡住，最多尝试 3 次就记录为问题并跳到下一项。
6. 完成后立刻写报告，不要再测试更多模块。

## 环境说明（不是应用问题，不要写进报告）
- 界面是简体中文（面向中国用户）：不要上报“无英文界面/无语言切换”。
- 站点托管在 GitHub Pages，极少数资源 404 或加载慢不算业务问题（除非页面因此完全白屏）。

## 最终报告（简体中文）
- `results/<persona>/report.md`：开头 5 行概述（设备、登录是否成功、覆盖了哪些页面/模块），
  按严重程度列出遇到的问题（截图编号、复现步骤、实际结果、期望结果、
  级别 blocker / major / minor / cosmetic），最后 persona 一句话评价 + N/10 打分。
- `results/<persona>/findings.json`：`{"score": N, "issues": [{"title": "中文标题", "severity": "major", "screen": "...", "screens": ["NN"]}]}`
- 若确实没发现明显 bug，也要如实写“未发现问题/仅小问题”，不要硬凑。
