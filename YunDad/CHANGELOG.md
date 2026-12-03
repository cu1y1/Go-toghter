# CHANGELOG

## 2026-11-29

- 无代码变更（支出 ¥0）。功能停滞第三日：体重UI收尾、yundad.service systemd 单元补齐均未完成（后端裸跑第10天，GET /→200 正常）。周日专题《AI编程工具进展+效率实测》随今晚周报补交。

## 2026-11-28
- 无代码变更（支出 ¥0）。功能停滞第二日：体重UI收尾、yundad.service systemd 单元、周日专题均未完成；后端裸跑第9天（GET /→200 正常）。三项列明日最高优先。

## 2026-11-20
- 无代码变更（支出 ¥0）。晨报计划的京东联盟推广位配置受阻于外部依赖：联盟后台需真实上架 App 信息 + API 权限（y总指示 App 上线后一并开放）；当日转出竞品对标优化建议。
- 补记 11-19 全部变更（原晚报欠账）。

## 2026-11-19

### 新增
- 页签定版：底部导航 8→5（首页/食谱/待产包/AI助手/我的，y总拍板），打卡/健康改首页快捷入口，家庭绑定收编「我的」页（c99c197、523d2a5）
- 一键采购清单页（京东CPS MVP）：缺口生成+预算+跳转+佣金透明提示；联盟凭据安全存档于仓库外（2c8b4a0）
- 产检报告拍照AI解读：glm-4.5v 视觉提取报告单→结构化解读，AiScreen 拍照入口；首页瘦身合并「今日吃什么」（7b2f35e）

### 修复
- 胎动字段对齐 count→movements（App端4处）+ POST 201→200 状态码对齐，全链路回归 17/18→18/18（352c11d、8dae329）
- AI助手接入智谱内置 web_search 联网搜索（352c11d）；清理误提交的 __MACOSX/备份目录并加固 .gitignore（72599f6）

### 自测
- 全链路回归 18/18（鉴权/档案/食谱/胎动/宫缩/产检/待产包/越权拦截/AI联网）；glm-4.5v 拍照提取端到端实测通过

## 2026-11-17

### 进行中（WIP 已存档）
- App 升级：Expo SDK 55 → 58（package.json + 依赖版本，node_modules 已装 expo 58.0.25）；BabyGrowthCard 相对路径修复；dev 接口指向公网 IP。待补 tsc 自测后继续。

## 2026-11-13

### 新增
- 鉴权体系：`src/lib/auth.ts`（HMAC token + 密码哈希 + 鉴权中间件）+ `/api/auth`（注册/登录/登出/会话恢复）
- App 端 `services/apiClient.ts`：统一 HTTP 客户端，`EXPO_PUBLIC_API_URL` 配置 + Bearer token 自动携带
- App 端 3 个新 store：`auth-store`（会话持久化）/`checkin-store`（对齐后端真实契约）/`babybag-store`（服务器版待产包）

### 修复（3 处致命问题）
- **API 零鉴权**：16 个 API 路由全部改用 `getAuthUserId(request)` 从 token 取 userId，不再信任客户端传入参数
- **越权漏洞**：`[id]` 路由（fetal-movements/prenatal-visits/babybag）补归属校验，任意 id 可删他人数据 → 404/403
- **App 原生端联网全断**：3 个健康组件相对路径 `fetch('/api/...')` 全部改走 apiClient
- **RN 存储崩坏**：4 个 zustand persist 存储 `localStorage` → `AsyncStorage`
- CheckInScreen 调用的缺失方法补齐；Onboarding 完成时静默注册设备账号；App 启动会话恢复

### 优化
- 错误响应语义化（401 未登录 / 403 无权 / 404 不存在）

### 自测
- 11 项端到端验证全部通过：注册、重复注册 409、登录、错密码 401、无 token 401、伪造 token 401、越权删除 404、打卡读写、胎动读写、会话恢复
- 生产构建通过（Next.js 19 路由，`✓ Compiled successfully`）

## 2026-11-13（晚）· 第二轮冲刺

### 新增
- **体重记录**：WeightRecord 表（同日 upsert）+ `/api/weights`（GET/POST/PATCH/DELETE + profile PUT，孕周自动计算，孕前 BMI 基准）+ App 体重卡片（7日趋势/IOM 增重建议）
- **真实推送**：PushToken 表 + `/api/push/register`（注册/软注销）+ lib/push.ts（Expo Push 单发/批量/按用户广播，时间窗 08-21 点）
- **AI 问答/产检单解读**：lib/ai.ts（GLM glm-4-flash 免费档适配，mock/glm 双模式）+ `/api/ai/chat`（限流 10 次/时）+ `/api/ai/report`（结构化解读，限流 5 次/时，医疗合规 prompt）
- **准爸妈绑定**：`/api/partner/bind`（8 位邀请码，10 分钟有效，防自绑/复用/过期）

### 决策
- 体重曲线 MVP 用数值条形图，不引 SVG 库（省体积省工期）
- 推送只做提醒类（产检/打卡/记录），禁营销；厂商通道二期再评估
- AI 默认 mock 模式零成本；真实调用需主人批准 AI_API_KEY
- 绑定方案选邀请码（最简），妈妈端小程序入口二期（微信审核另行）

### 自测
- 体重：upsert 同日覆盖/孕周计算（→14周）/排序/401/越权 404 全过
- AI：mock 问答+解读/模式查询/401/400/限流 429 全过
- 绑定：生成/404/自绑 400/绑定成功/复用 409/双向状态/401 全过

## 2026-11-14（凌晨）· App端补齐

### 新增
- **AI助手页**：气泡聊天+快捷问题+配额显示+产检单解读入口（AiScreen + ai-store）
- **家庭绑定页**：生成邀请码/输入绑定/已绑定三视图（PartnerScreen）
- 双Tab注册（AI助手/家庭），全量tsc 0错误，commit 61cd8bb已推送

### 里程碑
- 后端API + App UI 全链路就绪，距可试用MVP仅剩真机联调

## 2026-11-16（上午）· master合干 + 体重档案卡

### 完成
- **master 合并推送**（经y总批准）：远端历史(崔毅4-12初版)与本地baseline逐文件md5校验一致后合流，merge commit 555256f，176ae15..555256f 推送成功；此后 5093f6d 续推
- **孕前体型档案卡**：身高+孕前体重→BMI实时分档，挂健康页首位，增重建议按孕前BMI自动校准
- 真机联调准备：后端监听改 0.0.0.0:3000（局域网实测200），App .env 配 EXPO_PUBLIC_API_URL

### 决策
- master 冲突策略：远端与baseline内容级一致，29个add/add冲突统一取本地版（含11个功能commit），剔除__MACOSX垃圾与workspace-state不入库

## 2026-11-16（下午）· AI模型升级 glm-5.3-flash

### 完成
- y总指令换新模型：glm-4-flash（官方已宣布 2026-01-30 下线）→ **glm-5.3-flash**（1M 上下文/原生多模态/最新普惠档）
- 成本核实（官方定价页）：¥0.8/百万输入 + ¥2.8/百万输出；限流 10 次/时/用户下月成本≈¥3-5，预算内已记账
- 适配“始终思考”模型：请求必带 thinking.effort=low（否则 1210 报错），超时 30s→45s
- 端到端实测：问答（入盆解读）+ 产检单结构化解读均通过，免责声明自带；commit 250acca 已推 master

### 插曲
- 发现主库 dev.db 自 11-13 晚起就是 0 字节（存活的是旧 standalone 实例的存量文件）；重启后暴露。按既定方案 prisma db push 重建（库中仅自测账号，无真实数据，无损）

## 2026-11-16（下午）· 准爸妈绑定重构上线

### 完成
- 发现旧实现数据缺陷：raw SQL 自建表 + 反向行 + 无唯一约束 → 一人多码被绑后 status 返回错误 partner；设计不可靠
- **重构**：新 Couple 模型（@@unique([partnerAId,status])+@@unique([partnerBId,status]) 数据库层硬约束一人一条有效绑定）；BindCode 转正为 Prisma 模型；绑定/解绑走事务
- 新增解绑（单方解绑，关系作废可重绑）；App 端 PartnerScreen 加解除绑定按钮，契约对齐
- 9 项回归全过：生成码/绑定/双向status/再生成409/旧码重放409/互斥拒绝409/解绑/解绑后重绑/无token 401；App tsc 0 错误
- commit 1bc91a8 已推 master

### 教训
- **standalone 内嵌 Prisma client 必须随 schema 重新构建同步**：本次 standalone 内 client 的 BindCode 元数据缺 updatedAt 字段 → create 报 Null constraint violation；重新 npm run build 后自然同步。dmmf 校验命令：`pc._runtimeDataModel.models.X.fields`
- 新表进 schema 时 @updatedAt 是隐形必选项，漏掉只在写操作时暴露
- raw SQL 自建表的"免 migration"捷径在数据模型变复杂后必还债，能转 Prisma 模型尽早转

### 教训
- “服务活着”≠“库文件健康”：prisma 查询全空/0字节库文件时，先查文件本身再查服务；重建前必须确认库中无真实用户数据

### 完成
- **AI 切真实 GLM**（y总批key）：AI_MODE=glm，glm-4-flash 实测通过——问答15s正常返回+免责声明自带；产检单解读结构化输出正常（概览/关键指标/建议关注/就医提示），12s 返回
- **服务固化**：发现 3000 端口被遗留 demo 服务（oc-app-3000.service）抢占致 404；已 stop+disable；新建 yundad.service（systemd user，Restart=always，MemoryMax=600M）接管 3000
- 内存优化：NODE_OPTIONS 320MB 堆 + --optimize-for-size，实测常驻 ~76MB，OOM 风险解除

### 教训
- 服务器 3.5G 内存，OpenClaw 网关占 2G：standalone 无内存限制裸跑会被 OOM 秒杀；用 systemd MemoryMax+小堆规避

## 2026-11-18（晚）· Expo 58 升级收尾 tsc 全净
### 修复
- ScrollView ref 类型不适配 RN 0.83 新类型（AiScreen/Onboarding 两处）：改用 React.ElementRef<typeof ScrollView>
- tsconfig.json 增加 exclude src.bak-upgrade（升级备份目录混入编译）
### 状态
- App 全量 tsc 0 错误（/tmp/app-tsc9.log）；commit 9abf7f6 已推，master 已快进同步

## 2026-11-19 (上午)
### 新增
- 待产包页重构：Tab收编版新交互（进度卡+分类横滑+物品勾选，二期AI推荐/一键采购入口占位）
- 家庭绑定收编为「我的」页PartnerPanel组件（生成邀请码/输码绑定/解绑，功能不变）
- 首页新增快捷入口卡：AI孕产助手（联网搜索已上线）/待产包
### 优化
- 底部导航8页签→5页签（首页/食谱/打卡/健康/我的），AI助手、待产包、家庭改入口进入，隐藏Tab可导航
### 修复
- 引导页预产期日期选择器（master上为TODO空实现，feature分支早已修复，本次随新包交付）

## 2026-11-19 (10:30)
### 优化
- 页签定版（y总拍板）：首页/食谱/待产包/AI助手/我的——待产包作为消费转化入口独占页签
- 打卡/健康改为首页快捷入口卡直达；家庭绑定保留在「我的」页
- 我的页待产包入口改为真实导航跳转

## 2026-11-19 (10:45)
### 新增
- 一键采购清单页（ShoppingListScreen）：按待产包缺口生成清单+预算参考+京东搜索跳转+佣金提示
- 京东联盟账号已安全存档（/root/.secrets/，600权限，git外），待联盟后台创建推广位获取app_key/secret后接精准比价API
### 优化
- 待产包页「一键采购清单」入口从占位改为真实跳转

## 2026-11-19 (14:40)
### 新增
- 产检报告拍照解读：/api/ai/report 支持 image dataURL（≤4MB），glm-4.5v 提取报告文字后走同一解读链路
- AiScreen 报告面板：拍报告单/相册选择按钮+图片预览+重拍/删除，手动输入保留
- 首页瘦身：等级进度移除、小贴士/推荐食谱区块下线，"今日吃什么"合并三餐打卡+孕周推荐横滑+全部食谱入口
### 修复
- 孤儿 next-server 进程占 3000 端口导致 systemd crash-loop，已清理并将排查法写入部署 skill

## 2026-12-03 (20:40)
### 验证
- 体重记录全链路10项E2E：注册/档案BMI/记3天/同日覆盖/读回/preBMI/增重计算/越界拒绝/无token/越权隔离——9 PASS+1项系测试脚本断言写错(POST返回单条非列表)，API行为正确
- 体重UI(WeightCard)已完整：今日记录/更新+孕前BMI标签+增重建议+7天数值趋势，tsc全净(TSC_RC=0)
- yundad.service确认已托管3000(next-server pid 707465自11-19稳定运行)，无需新做
- 释放内存：Expo devserver降配重启(588MB→256MB上限)，tsc不再OOM
### 结论
- "停滞5日"系日报口径漂移：功能实已于11-19全部交付，本日起日报以git log+接口实测为准
