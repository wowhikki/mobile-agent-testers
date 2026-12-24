# Brief: full H5 flow walkthrough with a test account

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes.

你是测试员，目标是把这个 H5 应用的主要功能流程完整走一遍，记录 bug、报错和卡点。
这是一个中文界面的移动端 H5（医护人员使用的应用）。你运行在手机浏览器里（PLATFORM=web）。

1. 打开页面后如果出现登录页，读取仓库根目录的 `test_account.md`，用里面的账号和密码登录。
   报告里绝对不能出现密码。
2. 登录后按首页 / 底部导航 / 工作台里能看到的主要入口，逐个模块进入并做基本交互：
   例如首页工作台、考勤打卡、排班/时间卡、患者服务/床位、医嘱/巡护/护理记录、交接班、
   质控检查/评价、消息/聊天、统计/绩效、我的/设置 等。
   凡是能点进去的主要菜单和页面都要进入：打开列表、进入详情、点击主要按钮、提交简单表单、
   测试搜索或筛选、切换 tab。目标是广度覆盖全部主流程，而不是在一个页面深挖。
3. 每个页面都要检查：内容是否正常显示、有没有错误提示或白屏、空状态/加载失败、
   按钮没反应、文字被截断或重叠、错别字、表单校验提示是否清楚。
4. 预算：最多约 80 个动作。某个步骤连续尝试 4 次仍无法通过，就记录为问题并跳过，继续其他模块。
   每个动作后照常截图并在报告里标截图编号。
5. 最终报告要求：
   - `results/<persona>/report.md` 用**简体中文**写：开头 5 行概述（设备、登录是否成功、覆盖了哪些模块），
     然后按严重程度列出问题（截图编号、复现步骤、实际结果、期望结果、严重级别
     blocker / major / minor / cosmetic），最后是 persona 的一句话评价和 N/10 打分。
   - `results/<persona>/findings.json` 里 issues 的 title 也用简体中文，格式仍按 AGENT_BRIEF.md：
     `{"score": N, "issues": [{"title": "...", "severity": "major", "screen": "...", "screens": ["NN"]}]}`
