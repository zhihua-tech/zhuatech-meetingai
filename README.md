# ZhuaTech MeetingAI · 知华 AI 会议协同平台

## 会议任务台账与执行历史

通过正式工作台下达、查询和反馈会议任务。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 会议行动项逾期与负责人容量：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。填写行动项责任人和逾期事项处置依据。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

2026-10-23 功能更新：**会议行动项去重与到期合并**。根据归一化任务及负责人合并行动项，保留来源编号、较早截止日和日期冲突提示，避免纪要重复生成同一待办；不自动修改已有待办。 [接口、操作与边界说明](docs/AI_PRACTICAL_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

面向企业会议全流程的智能协同系统，将议程、实时纪要、决议、行动项和会后追踪放进一套可核验工作流。

由 **上海如静知华信息科技有限公司（知华科技）** 发布维护。官网：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)。

![Java 21](https://img.shields.io/badge/Java-21-2f6f68) ![Vue 3](https://img.shields.io/badge/Vue-3-42b883) ![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1) ![License](https://img.shields.io/badge/license-Non--Commercial-c18445)


## 本次升级：会议行动项逾期与负责人容量

区分未分配、已分配逾期和正常待办，核对本周期负责人可用处理容量；不自动创建或更改待办。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 从一场会议到一组可交付行动

面向企业会议全流程的智能协同系统，将议程、实时纪要、决议、行动项和会后追踪放进一套可核验工作流。

平台以“议程—转写—纪要—决议—行动项”为主线，既提供运营管理端，也提供适合记录员和参会人的 H5 工作台。

## 功能全景

- 管理端：会议智能运营中心、任务台账、计划排期、规则模板、审核决策、资源监控和运营分析。
- H5 工作台：我的任务、资料查询、智能处理、人工反馈、证据查看和问题升级。
- AI 参考能力：`MeetingActionService` 提供“会议纪要与行动项分析”的确定性实现，可替换为企业自有模型。
- 工程能力：JWT 权限、JPA、Flyway、MySQL、演示数据、Docker Compose、响应式 Vue 3 前端。

## 页面预览

### 会议运营管理端

![会议运营管理端](docs/images/meetingai-admin.png)

### 会议记录员 H5

![会议记录员 H5](docs/images/meetingai-h5.png)

演示账号：管理端 `planner / Demo@2026`，H5 端 `operator / Demo@2026`。截图和演示数据均为虚构内容。

## 本地运行

```bash
cd frontend
npm install
npm run dev:demo
```

浏览器访问 `http://localhost:5173`。后端使用 Java 21、Spring Boot 与 MySQL 8，完整容器方式：

```bash
cp .env.example .env
docker compose up --build
```

Java 包名为 `cn.zhuatech.meetingai`，数据库名为 `zhuatech_meetingai`。API 摘要见 [docs/api.md](docs/api.md)。

## 使用许可与商业授权

本工程仅限个人学习、研究和非商业技术交流，**不得商用**。企业内部生产使用、SaaS、私有化部署、客户交付、收费培训、品牌替换或商业分发，须事先取得上海如静知华信息科技有限公司书面授权。详细条款见 [LICENSE](LICENSE)。

需要  AI 会议协同平台 私有化部署、模型接入、系统集成或深度定制，请访问[知华科技官网](https://www.zhuatech.cn/)，也可扫码咨询：

| 产品与方案咨询 | 深度开发定制 |
| --- | --- |
| ![微信咨询二维码一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO：AI会议助手、智能会议纪要、会议转写、行动项管理、Java会议系统源码、知华科技、上海如静知华信息科技有限公司。

## 会议决策完整度

新增 `POST /api/meetingai/insights/decision-completeness`，检查决策责任人、截止日期、未决议题、转写覆盖和批准记录，输出 `DISTRIBUTE`、`REVIEW` 或 `INCOMPLETE`。

## 企业级会议纪要发布

新增 `POST /api/enterprise/meetingai/minutes-publication`，覆盖告知、保密、转写、决策、行动项、脱敏、权限和异议，返回 `PUBLISH / REVIEW / BLOCKED`。详见 [纪要发布说明](docs/ENTERPRISE_MINUTES_PUBLICATION.md)。

## 行动项履约与升级

`POST /api/enterprise/meetingai/action-tracking` 校验行动项责任人、截止日期和完成证据，统计完成率与逾期数量，并对关键依赖阻塞或逾期事项输出 `ESCALATE`，避免会议纪要发布后无人跟进。

## 输入对照与版本化快照

在既有「会议行动项逾期与负责人容量」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
