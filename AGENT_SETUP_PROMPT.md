# 雨课堂监控 · 通用搭建提示词

把下面提示词正文整段复制，粘贴给你的个人 AI 助手，一次就能把雨课堂监控搭起来。

不需要提前准备任何文件。助手会按提示词里的接口和规则从头写好脚本、建好每 30 分钟的轮询。你只需要准备好雨课堂的两个 cookie 值（提示词里会教你怎么取）。

提示词里没有任何账号信息，里面的课程名、任务名都是占位例子，换谁用都行。里面也不写任何特定产品的名字和用法，助手按自己平台支持的方式实现定时和通知就行。

---

以下为提示词正文，从“请帮我搭建”复制到最后一段：

请帮我搭建一个长江雨课堂任务监控（只读提醒）。

## 你要帮我做什么
帮我搭一套雨课堂监控：每 30 分钟自动查一次我的雨课堂，发现新作业/考试/预习就通知我，截止前 24 小时和 6 小时各提醒一次。只读，绝不答题、不提交、不点"开始考试"。

如果你手头已经有 poll.py 等现成文件，直接用它们，不用重写；没有就按下面的规则从头写。

## 认证（关键）
- 雨课堂域名：https://changjiang.yuketang.cn
- 登录凭证是两个 cookie：csrftoken 和 sessionid，存在 .cookies.json 里，权限 0600。
- sessionid 是 HttpOnly，JS 读不到，浏览器登录也读不出来，必须我手动从浏览器开发者工具里复制给你。
- 你要先教我怎么取（浏览器打开雨课堂并登录 → 按 F12 → Application/存储 → Cookies → changjiang.yuketang.cn → 复制 csrftoken 和 sessionid），等我把两个值发给你，再存进 .cookies.json。收到值之后不要在聊天里复述它们。
- 每个请求必须带请求头 xtbz: ykt（放 query 参数里无效）。
- 会话有效性探针：GET /api/v3/user/basic-info，返回 code 为 0 是有效，非 0 就是会话失效。没有 refresh 机制，只能重新登录取新的 cookie。

## 接口链（按顺序调）
1. GET /api/v3/user/basic-info → 取当前用户 id（data.id）
2. GET /v2/api/web/courses/list?identity=2 → 课程列表，每门课有 classroom_id
3. GET /v2/api/web/classrooms/{classroom_id}?role=5 → 取 data.course_sign
4. GET /mooc-api/v1/lms/learn/course/chapter?cid={cid}&classroom_id={cid}&sign={sign}&uv_id={uid} → 章节树，每节在 section_leaf_list 里，有 id、name、leaf_type、start_time、score_deadline
5. GET /mooc-api/v1/lms/learn/leaf_info/{classroom_id}/{leaf_id}/?classroom_id={classroom_id} → 单节详情，真实截止时间是 score_deadline（毫秒时间戳，转东八区 YYYY-MM-DD HH:MM）

## 字段规则（都是实测踩过的坑，别猜）
- leaf_type：5=考试，6=作业，7=预习，8=课堂。只跟踪 5/6/7。
- 截止时间是 2027-01-31 这类占位值的不跟踪（只跟截止早于 2027-01-01 的）。
- is_assessed 是老师侧批改期是否结束，不是"我交没交"，绝不能当提交信号。
- API 里根本没有提交/完成状态字段：leaf_info 和章节树都读不到某道题交没交。不要声称能查到，也不要去试 exercise_list（试过几条路径都不通，404 或只回参数错误）。
- 任务唯一标识用"课程名::任务名"拼 key。

## 提醒规则
- 新任务出现 → 立即通知（课程、任务名、类型、截止时间）。
- 截止时间变了（比如老师延期）→ 通知新的截止时间。
- 截止前 24 小时、6 小时各提醒一次，每档只提醒一次，去重用 .reminded.json，标记格式"任务key@24h"/"任务key@6h"。
- 提醒的理论触发点（截止时间减 24 小时/6 小时）落在 22:00–07:00 之间时，提前到前一晚 21:30 发（半夜没人看）。
- 快照存 snapshot.json，每轮比对后更新。

## 首次运行
- 第一次运行只建立基线，不发任何通知（不然会把已有任务全当新任务报一遍）。从第二次起才开始报新任务和截止提醒。

## 脚本要求
- 写一个 poll.py，只依赖 requests。输出 JSON 到 stdout，格式：{"ok": true, "events": [...], "task_count": 数字, "baseline": true/false, "checked_at": "YYYY-MM-DD HH:MM"}。
- 事件类型：new_task、deadline_change（含 from/to）、deadline_soon（含 hours_left、threshold、mark）。
- 退出码：0 正常，2 请求异常或没配 cookie（没配时报 no_cookies 明确错误），3 会话失效（session_invalid）。
- leaf 详情用 6 并发拉，单接口超时 30 秒；classroom 和 chapter 请求之间各 sleep 0.3 秒；完整一轮约 50 秒。
- 429 或网络失败时当次跳过不报错，下一轮再试。
- 代理环境变量（http_proxy/https_proxy）有就用，没有也不报错。

## 定时与通知
- 用你所在平台支持的方式实现每 30 分钟跑一次轮询（定时任务、Routine、后台常驻、云电脑定时执行等，按你平台的能力来，不要假设我用的是某个特定产品）。如果你的平台本身跑不了定时任务，就先把 poll.py 和手动/半自动的跑法给我讲清楚（例如用 crontab、系统定时任务或云电脑常驻脚本每 30 分钟跑一次），再告诉我怎么接通知。
- 有事件时用你平台能通知我的方式告诉我（聊天消息、推送或其他你支持的通知方式都行），新任务/截止变更/截止提醒，各说清楚课程、任务名、截止时间；没事件就安静。
- 会话失效（退出码 3）时告诉我重新登录取 cookie。
- 如果我想接 Bark/Server酱/Telegram，再帮我另写一个通知脚本。

## 安全红线
- 只读，绝不答题、不提交、不点"开始考试"。
- .cookies.json 只放我自己的电脑上（0600），不要写进任何会分享的文件，不要提交到 git（配好 .gitignore）。
- 不要用浏览器替我登录雨课堂取 cookie（读不出来）。

## 搭建步骤（按顺序做，做完向我汇报）
1. 问我要 csrftoken 和 sessionid，并教我怎么取。
2. 写好 poll.py、.cookies.json（0600）、requirements.txt（requests）、.gitignore、README。
3. py_compile 检查通过，跑一次建立基线（确认只建基线、不通知）。
4. 按上面说的、你平台支持的方式建好每 30 分钟的轮询，手动跑一次验证能读到任务数。
5. 告诉我搭好了、任务总数多少、下次什么时候查。
