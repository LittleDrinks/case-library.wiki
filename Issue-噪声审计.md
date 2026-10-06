# Issue 噪声审计

扫描日期：2026-10-07（Asia/Shanghai）。完整读取 258 条 Issue 正文及其 621 条评论：41 条开放、217 条关闭。REST 返回中的 96 条 PR 已排除，不计入 Issue 数量。开放票据另按目标、最新决议与剩余验收核对；关闭票据完整进行关键词扫描，未逐票重新执行历史验收。

本次不批量关闭、合并或重写历史票据。下表是人工分诊建议；源码与决议冲突需逐票更新当前规格，历史失败证据保留。

## 优先收敛的规格

| 票据 | 原因与处理 |
| --- | --- |
| [[content] 收敛知识与素材导入、交换和生命周期](https://github.com/LittleDrinks/case-library/issues/50) | 优先改写旧规格：知识／素材双状态机、固定文本抽取 adapter 与当前多文件素材包方向不一致；以 QA 决议和存储调查收敛。 |
| [[wayfinder] 确定受限资料的指定教师授权规则（later）](https://github.com/LittleDrinks/case-library/issues/157) | 优先对齐隐私规格：旧票允许管理员读取受限资料、全部条目可见，与账号决议中的私人边界冲突。 |
| [[editor] 批注锚点与版本对比迁移到 ProseMirror 原生机制](https://github.com/LittleDrinks/case-library/issues/85) | 拆已实现与剩余项：当前编辑器已有位置和事务映射；版本对比迁移不能因此算完成。移除失效文档指针。 |
| [增加独立登录页面](https://github.com/LittleDrinks/case-library/issues/254) | 收敛标题与剩余验收：固定提交已有独立登录页面；现正文已转向新账号流程，不能再按新增空页面开工。 |
| [[workbench] 稳定版本历史中的创建快照交互](https://github.com/LittleDrinks/case-library/issues/59) | 复现后决定是否关闭：旧父票已关闭，快照界面已有后续交付；尚不能从历史 PR 推断该交互缺陷消失。 |
| [AI 审核与提示词改进规格](https://github.com/LittleDrinks/case-library/issues/297) | 收敛 M2 规格：已交付、待验证和待改进分开；派工模型、终端安排、等待与重试偏好移出产品规格。 |
| [原型功能对照：已决策变化、当前交付与待确认项](https://github.com/LittleDrinks/case-library/issues/302) | 将历史 PPT／源码对照维护为 Wiki 参考；当前行为以各决议票为准，去掉会话归因，重新固定源码基线。 |
| [[wayfinder] 上线运营化路线：从 M1 toy 到可维护生产系统](https://github.com/LittleDrinks/case-library/issues/343) | 保留路线索引；个人跳板与现场连接方法移出公开产品地图，候选范围不等于开工授权。 |
| [确定部署手册与运维手册必须覆盖的生产操作](https://github.com/LittleDrinks/case-library/issues/348) | 保留生产操作手册范围；个人连接配置移至受控运维材料，公共票据写操作与完成条件。 |

## 全量关键词扫描

计数按“命中此类词汇的 Issue”去重；同一票可出现在多类，正文或任一评论命中均计入。关键词只是候选，不等同于已确认噪声。

| 候选类型 | 全部票据 | 开放票据 | 判定与处理 |
| --- | ---: | ---: | --- |
| 会话归因 | 44 | 9 | 把会话归因改写为产品规则；正常产品角色描述不属于噪声。 |
| 本机地址 | 17 | 1 | 公开讨论不保留仅本机可访问的地址；换成固定提交、发布或可分享证据。 |
| 绝对本机路径 | 12 | 0 | 改为相对源码路径、固定提交或受控材料指针；不公开个人／临时目录。 |
| 派工词汇 | 68 | 6 | 工作分派和个人终端配置移出规格；实际 provider、模型评测、search-worker 等实现名称保留必要信息。 |
| 裸编号 | 210 | 20 | 正文引用使用有意义的标题链接；历史票号是追溯线索，不删除历史关联。 |
| 未版本化资产 | 10 | 3 | 本机保存结果不可作为公开验收资产；补脱敏可分享证据。对“不引用未版本化资产”的规则命中属于误报。 |

上述统计对应修改前快照。本次已修正单机架构票正文的会话归因，并把整包管理员确认规则补入 QA 进度评论；没有将其他历史票据批量改写。

## 41 条开放票据分诊

| 票据 | 处理建议与当前边界 |
| --- | --- |
| [确定单机 MongoDB 与容器镜像发布的最小必要架构](https://github.com/LittleDrinks/case-library/issues/354) | 保留后续单机架构与镜像职责决策；已修正会话归因，未清理任何镜像／数据库。 |
| [内部学习资料脱敏与历史清理的前置方案](https://github.com/LittleDrinks/case-library/issues/353) | 保留脱敏与历史清理方案；仅核查和准备，实际删除／重写另行授权。 |
| [通过 QA 原型确认本地账号与素材包最小闭环](https://github.com/LittleDrinks/case-library/issues/352) | 保留本轮 QA 门槛；整包确认后启用 AI 已写入规则，文件变更后整包重新确认已定；账号可实施为草稿 PR，素材仅继续原型。 |
| [取得上海大学 SSO 正式接入文档与属性释放清单](https://github.com/LittleDrinks/case-library/issues/351) | 保留校方接入资料前置；代理无法代替校方释放属性的正式确认。 |
| [确定上海大学统一身份管理的接入协议与账号映射边界](https://github.com/LittleDrinks/case-library/issues/350) | 保留 SSO 协议／映射调查；不阻塞本地密码版。 |
| [确定视觉统一的最小可接受范围与时机](https://github.com/LittleDrinks/case-library/issues/349) | 保留视觉范围决策；局部体验先确认，不提前全站重构。 |
| [确定部署手册与运维手册必须覆盖的生产操作](https://github.com/LittleDrinks/case-library/issues/348) | 保留生产操作手册范围；个人连接配置移至受控运维材料，公共票据写操作与完成条件。 |
| [审计 CI/CD、update 脚本与 Docker Compose 的真实交付链](https://github.com/LittleDrinks/case-library/issues/347) | 保留真实交付链审计；配置／镜像职责应逐项核查，不凭数量下结论。 |
| [确定单机上线场景下容灾、备份与恢复的最低可用承诺](https://github.com/LittleDrinks/case-library/issues/346) | 保留恢复目标决策；依赖最小架构选择，当前不迁移或演练生产数据。 |
| [查清上传文件、资料资源与案例版本的真实存储模型](https://github.com/LittleDrinks/case-library/issues/345) | 保留存储调查；分开源码可证事实和未验证生产盘点，研究候选不能覆盖最新素材规则。 |
| [[wayfinder] 上线运营化路线：从 M1 toy 到可维护生产系统](https://github.com/LittleDrinks/case-library/issues/343) | 保留路线索引；个人跳板与现场连接方法移出公开产品地图，候选范围不等于开工授权。 |
| [[workbench][Later] 正文划词气泡与可选评论入口](https://github.com/LittleDrinks/case-library/issues/342) | 保留 Later 划词交互；去掉截图的会话来源，保留选区、评论与发送行为。 |
| [[documents] 支持自定义 Word 导出模板与字体版式](https://github.com/LittleDrinks/case-library/issues/341) | 保留 Later 自定义 Word 版式；关联改用标题链接。 |
| [厘清批注与正文编辑的状态、锚点和撤销规则](https://github.com/LittleDrinks/case-library/issues/325) | 保留批注行为决策；当前实现与待定新规则分开，不捆绑账号／素材包。 |
| [关系浏览：让教师迅速看懂想要的关系](https://github.com/LittleDrinks/case-library/issues/312) | 刷新源码边界：历史图谱描述需对照后续检索交付；关系浏览问题仍有效，先做具体选材任务原型。 |
| [来源失效的受影响案例列表与复核入口](https://github.com/LittleDrinks/case-library/issues/306) | 保留 M2 来源失效复核；事件、受影响版本和处理动作尚待确认。 |
| [Later：平台公告发布与管理](https://github.com/LittleDrinks/case-library/issues/305) | 保留 Later 公告管理；首页占位不能算功能已交付。 |
| [教师偏好与首页个性化推荐](https://github.com/LittleDrinks/case-library/issues/304) | 保留 M2 个性化推荐；主动偏好与账号权限分开。 |
| [投稿前可选自检，不阻塞投稿](https://github.com/LittleDrinks/case-library/issues/303) | 保留 M2 可选自检；明确不阻塞投稿，具体维度和入口仍待定。 |
| [原型功能对照：已决策变化、当前交付与待确认项](https://github.com/LittleDrinks/case-library/issues/302) | 将历史 PPT／源码对照维护为 Wiki 参考；当前行为以各决议票为准，去掉会话归因，重新固定源码基线。 |
| [对话导出与测评数据采集（方案待确认）](https://github.com/LittleDrinks/case-library/issues/301) | 保留 M2 自愿对话导出；数据采集期限与权限未定，不能 AFK 自动收集私人对话。 |
| [Later：公开网页搜索、正文读取与核验引用](https://github.com/LittleDrinks/case-library/issues/300) | 保留 Later 网页搜索与正文核验；实际供应商评估属于产品依赖，不能把模型／服务词汇一律删除。 |
| [AI 审核与提示词改进规格](https://github.com/LittleDrinks/case-library/issues/297) | 收敛 M2 规格：已交付、待验证和待改进分开；派工模型、终端安排、等待与重试偏好移出产品规格。 |
| [来源审核：LLM 语义对照与真实引用](https://github.com/LittleDrinks/case-library/issues/265) | 保留来源语义对照缺口；同一矩阵报告与无来源票重复出现可汇总，但不是功能重复。 |
| [无来源审核重构：具体分析与待核实线索](https://github.com/LittleDrinks/case-library/issues/264) | 保留真实审核失败；评论中的本机证据指针不可复现，后续补可分享的脱敏证据，不抹去 FAIL。 |
| [审核基础能力分层测评（方案待确认）](https://github.com/LittleDrinks/case-library/issues/256) | 保留 M2 基础能力测评；系统正确性与模型语义指标分开，当前未授权实施。 |
| [新建案例后选择模板](https://github.com/LittleDrinks/case-library/issues/255) | 保留 M2 内容模板选择；与 Word 导出版式模板分开。 |
| [增加独立登录页面](https://github.com/LittleDrinks/case-library/issues/254) | 收敛标题与剩余验收：固定提交已有独立登录页面；现正文已转向新账号流程，不能再按新增空页面开工。 |
| [审核助手在证据不足时仍编造政策文件名](https://github.com/LittleDrinks/case-library/issues/253) | 保留 M2 审核真实性问题；与两张实施票是父子关系，不因交叉链接判断重复。 |
| [AI 对话放大与还原动效](https://github.com/LittleDrinks/case-library/issues/248) | 保留 Later 动效；不进入当前最小闭环。 |
| [[extract] 在案例对话中提取 Word、图片与表格](https://github.com/LittleDrinks/case-library/issues/159) | 保留 Word 提取真实缺口；临时输入、图片／表格贯通独立验收，不捆绑共享资料包。 |
| [[wayfinder] 确定受限资料的指定教师授权规则（later）](https://github.com/LittleDrinks/case-library/issues/157) | 优先对齐隐私规格：旧票允许管理员读取受限资料、全部条目可见，与账号决议中的私人边界冲突。 |
| [[teaching] 生成并导出完整教学交付包](https://github.com/LittleDrinks/case-library/issues/105) | 保留 M2 教学交付包；不与 PDF 多文件素材包混为同一功能。 |
| [[collections][later] 建立专题集并提供主题案例入口](https://github.com/LittleDrinks/case-library/issues/100) | 保留 Later 合集／专题入口；素材不同版次组织可关联，需先明确成员类型。 |
| [[cases] 在“我的案例”管理收藏案例](https://github.com/LittleDrinks/case-library/issues/99) | 保留 Later 收藏需求；没有实现证据，不按年代清理。 |
| [[editor] 批注锚点与版本对比迁移到 ProseMirror 原生机制](https://github.com/LittleDrinks/case-library/issues/85) | 拆已实现与剩余项：当前编辑器已有位置和事务映射；版本对比迁移不能因此算完成。移除失效文档指针。 |
| [[workbench] 稳定版本历史中的创建快照交互](https://github.com/LittleDrinks/case-library/issues/59) | 复现后决定是否关闭：旧父票已关闭，快照界面已有后续交付；尚不能从历史 PR 推断该交互缺陷消失。 |
| [[content] 收敛知识与素材导入、交换和生命周期](https://github.com/LittleDrinks/case-library/issues/50) | 优先改写旧规格：知识／素材双状态机、固定文本抽取 adapter 与当前多文件素材包方向不一致；以 QA 决议和存储调查收敛。 |
| [[admin] 收敛账号、平台 AI 与供给统计后台](https://github.com/LittleDrinks/case-library/issues/42) | 保留后台总票；账号、AI 配置、供给统计分别实施，本轮候选仅账号。 |
| [[create] 完成一次可复用的案例创建与投稿入口](https://github.com/LittleDrinks/case-library/issues/38) | 保留创建与投稿总票；核对已实现标签／投稿规则，Word 提取与模板是独立剩余范围。 |
| [[release] 建立可验证、可回退的发布路径](https://github.com/LittleDrinks/case-library/issues/35) | 保留发布目标总票；按交付链审计与恢复决议拆剩余路径，不能整票捆绑账号更新。 |

## 关闭票据的处理原则

25 条关闭票据带 duplicate 标签；它们是已经完成的合并记录，不是仍待关闭的重复任务。历史本机运行记录、派工过程和旧版本描述可整理成可追溯摘要，但不能为了清洁而抹去失败、未执行和剩余风险。无关键词命中仅表示扫描未定位写作问题，不代表产品或实现复验通过。

## 全部票据扫描索引

索引覆盖所有 258 条 Issue。正文／评论的定位列便于再次核查；为避免再传播敏感上下文，这里不复制原始本机地址、绝对路径、凭据或内部资料。关闭票据的标记是整理候选，不是重新开启建议。

| 票据 | 状态 | 关键词候选与位置 |
| --- | --- | --- |
| [确定单机 MongoDB 与容器镜像发布的最小必要架构](https://github.com/LittleDrinks/case-library/issues/354) | 开放 | 会话归因（正文） |
| [内部学习资料脱敏与历史清理的前置方案](https://github.com/LittleDrinks/case-library/issues/353) | 开放 | 无关键词命中 |
| [通过 QA 原型确认本地账号与素材包最小闭环](https://github.com/LittleDrinks/case-library/issues/352) | 开放 | 会话归因（1 条评论）；未版本化资产（1 条评论） |
| [取得上海大学 SSO 正式接入文档与属性释放清单](https://github.com/LittleDrinks/case-library/issues/351) | 开放 | 无关键词命中 |
| [确定上海大学统一身份管理的接入协议与账号映射边界](https://github.com/LittleDrinks/case-library/issues/350) | 开放 | 无关键词命中 |
| [确定视觉统一的最小可接受范围与时机](https://github.com/LittleDrinks/case-library/issues/349) | 开放 | 无关键词命中 |
| [确定部署手册与运维手册必须覆盖的生产操作](https://github.com/LittleDrinks/case-library/issues/348) | 开放 | 派工词汇（正文） |
| [审计 CI/CD、update 脚本与 Docker Compose 的真实交付链](https://github.com/LittleDrinks/case-library/issues/347) | 开放 | 无关键词命中 |
| [确定单机上线场景下容灾、备份与恢复的最低可用承诺](https://github.com/LittleDrinks/case-library/issues/346) | 开放 | 裸编号（正文） |
| [查清上传文件、资料资源与案例版本的真实存储模型](https://github.com/LittleDrinks/case-library/issues/345) | 开放 | 会话归因（4 条评论）；派工词汇（2 条评论） |
| [确定上线运营所需的用户、角色与管理员边界](https://github.com/LittleDrinks/case-library/issues/344) | 关闭 | 会话归因（1 条评论）；裸编号（正文） |
| [[wayfinder] 上线运营化路线：从 M1 toy 到可维护生产系统](https://github.com/LittleDrinks/case-library/issues/343) | 开放 | 派工词汇（正文） |
| [[workbench][Later] 正文划词气泡与可选评论入口](https://github.com/LittleDrinks/case-library/issues/342) | 开放 | 会话归因（正文）；裸编号（正文） |
| [[documents] 支持自定义 Word 导出模板与字体版式](https://github.com/LittleDrinks/case-library/issues/341) | 开放 | 裸编号（正文） |
| [右侧辅助面板收起动效出现跳动](https://github.com/LittleDrinks/case-library/issues/339) | 关闭 | 会话归因（正文）；本机地址（1 条评论）；裸编号（2 条评论） |
| [刷新页面后 AI 回复消失，恢复连接持续等待](https://github.com/LittleDrinks/case-library/issues/338) | 关闭 | 本机地址（1 条评论）；派工词汇（1 条评论）；裸编号（4 条评论） |
| [AI 修改重试后运行失败，界面仅显示服务暂不可用](https://github.com/LittleDrinks/case-library/issues/337) | 关闭 | 本机地址（1 条评论）；裸编号（正文、2 条评论） |
| [修复流式工具与思考面板的抖动、收起和 Markdown 展示](https://github.com/LittleDrinks/case-library/issues/336) | 关闭 | 本机地址（1 条评论）；裸编号（2 条评论） |
| [修复编号列表编辑与粘贴后的保存失败](https://github.com/LittleDrinks/case-library/issues/332) | 关闭 | 裸编号（正文、1 条评论） |
| [恢复误删的 README 并更新使用说明](https://github.com/LittleDrinks/case-library/issues/330) | 关闭 | 裸编号（正文） |
| [将已确认的 AI 修改交互接入正式工作台](https://github.com/LittleDrinks/case-library/issues/327) | 关闭 | 派工词汇（1 条评论）；裸编号（12 条评论） |
| [清理检索页残留图谱入口与专用代码](https://github.com/LittleDrinks/case-library/issues/326) | 关闭 | 裸编号（1 条评论） |
| [厘清批注与正文编辑的状态、锚点和撤销规则](https://github.com/LittleDrinks/case-library/issues/325) | 开放 | 无关键词命中 |
| [CKEditor 深度拆解与工作台交互规格](https://github.com/LittleDrinks/case-library/issues/321) | 关闭 | 会话归因（正文）；绝对本机路径（1 条评论）；未版本化资产（正文、1 条评论） |
| [复现并修正 AI 修订范围与真实上下文不一致](https://github.com/LittleDrinks/case-library/issues/320) | 关闭 | 裸编号（正文、1 条评论） |
| [素材加入返回案例与来源链接的权限提示完整闭环](https://github.com/LittleDrinks/case-library/issues/319) | 关闭 | 会话归因（正文）；裸编号（4 条评论） |
| [长文编辑工具栏可达与标签面板外部点击关闭](https://github.com/LittleDrinks/case-library/issues/318) | 关闭 | 本机地址（1 条评论）；裸编号（正文、3 条评论） |
| [AI 对话正确展示当前耗时、选区与工具失败](https://github.com/LittleDrinks/case-library/issues/317) | 关闭 | 本机地址（1 条评论）；裸编号（正文、5 条评论） |
| [操作通知区分成功与失败并自动消退](https://github.com/LittleDrinks/case-library/issues/316) | 关闭 | 裸编号（1 条评论） |
| [正文引用标记支持直观的方向键与删除操作](https://github.com/LittleDrinks/case-library/issues/315) | 关闭 | 裸编号（1 条评论） |
| [Word 导出中同级编号与换行缩进一致](https://github.com/LittleDrinks/case-library/issues/314) | 关闭 | 裸编号（1 条评论）；未版本化资产（正文） |
| [复制正文保留段落、列表与富文本格式](https://github.com/LittleDrinks/case-library/issues/313) | 关闭 | 会话归因（1 条评论）；裸编号（4 条评论） |
| [关系浏览：让教师迅速看懂想要的关系](https://github.com/LittleDrinks/case-library/issues/312) | 开放 | 会话归因（正文、1 条评论） |
| [AI 修订：自然请求、正文定位与可恢复结果的交互边界](https://github.com/LittleDrinks/case-library/issues/311) | 关闭 | 本机地址（1 条评论） |
| [审核反馈：退回表单与完整意见阅读](https://github.com/LittleDrinks/case-library/issues/310) | 关闭 | 会话归因（正文、2 条评论）；裸编号（1 条评论） |
| [UI 重设计：工作台与审核交互的可点击原型](https://github.com/LittleDrinks/case-library/issues/309) | 关闭 | 会话归因（1 条评论）；本机地址（5 条评论）；绝对本机路径（1 条评论）；派工词汇（6 条评论）；裸编号（2 条评论）；未版本化资产（8 条评论） |
| [设计参考：教师编辑、审核协作与关系浏览可试用方案](https://github.com/LittleDrinks/case-library/issues/308) | 关闭 | 会话归因（正文、1 条评论）；绝对本机路径（正文）；未版本化资产（正文、1 条评论） |
| [验收整改与 UI 重设计决策地图](https://github.com/LittleDrinks/case-library/issues/307) | 关闭 | 裸编号（正文、1 条评论） |
| [来源失效的受影响案例列表与复核入口](https://github.com/LittleDrinks/case-library/issues/306) | 开放 | 裸编号（正文） |
| [Later：平台公告发布与管理](https://github.com/LittleDrinks/case-library/issues/305) | 开放 | 裸编号（正文） |
| [教师偏好与首页个性化推荐](https://github.com/LittleDrinks/case-library/issues/304) | 开放 | 裸编号（正文） |
| [投稿前可选自检，不阻塞投稿](https://github.com/LittleDrinks/case-library/issues/303) | 开放 | 会话归因（正文）；裸编号（正文） |
| [原型功能对照：已决策变化、当前交付与待确认项](https://github.com/LittleDrinks/case-library/issues/302) | 开放 | 会话归因（正文）；裸编号（正文） |
| [对话导出与测评数据采集（方案待确认）](https://github.com/LittleDrinks/case-library/issues/301) | 开放 | 裸编号（正文） |
| [Later：公开网页搜索、正文读取与核验引用](https://github.com/LittleDrinks/case-library/issues/300) | 开放 | 会话归因（正文）；裸编号（正文） |
| [AI 审核与提示词改进规格](https://github.com/LittleDrinks/case-library/issues/297) | 开放 | 会话归因（正文、1 条评论）；本机地址（3 条评论）；派工词汇（正文、3 条评论）；裸编号（正文、3 条评论） |
| [完成工作台人工验收修正：历史版本管理、批注交互与空段落锚点](https://github.com/LittleDrinks/case-library/issues/296) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、7 条评论） |
| [按确认原型交付草稿批注浮窗与持续选区高亮](https://github.com/LittleDrinks/case-library/issues/294) | 关闭 | 会话归因（1 条评论）；裸编号（正文、13 条评论） |
| [按确认原型交付小颗粒度历史版本与恢复闭环](https://github.com/LittleDrinks/case-library/issues/293) | 关闭 | 会话归因（正文、1 条评论）；裸编号（正文、5 条评论） |
| [选区完整删除与批注失效状态在真实工作台保持一致](https://github.com/LittleDrinks/case-library/issues/292) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、1 条评论） |
| [无效批注合并不覆盖并发新建议](https://github.com/LittleDrinks/case-library/issues/290) | 关闭 | 派工词汇（正文、3 条评论）；裸编号（正文、2 条评论） |
| [私人批注全部访问与状态变更入口保持作者隔离](https://github.com/LittleDrinks/case-library/issues/289) | 关闭 | 裸编号（正文、1 条评论） |
| [讨论重写与实际执行生成分离](https://github.com/LittleDrinks/case-library/issues/288) | 关闭 | 派工词汇（正文）；裸编号（正文、1 条评论） |
| [完整生成识别构词与否定作用域](https://github.com/LittleDrinks/case-library/issues/287) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、3 条评论） |
| [用户人工验收并决定启动文档与附件](https://github.com/LittleDrinks/case-library/issues/285) | 关闭 | 会话归因（1 条评论）；本机地址（1 条评论）；派工词汇（1 条评论）；裸编号（正文、3 条评论）；未版本化资产（正文、2 条评论） |
| [验证最小教师与人工审核发布闭环](https://github.com/LittleDrinks/case-library/issues/284) | 关闭 | 会话归因（1 条评论）；本机地址（正文、2 条评论）；派工词汇（正文、4 条评论）；裸编号（正文、8 条评论）；未版本化资产（2 条评论） |
| [交付两个原型在真实工作台的完整操作](https://github.com/LittleDrinks/case-library/issues/283) | 关闭 | 会话归因（2 条评论）；本机地址（1 条评论）；派工词汇（7 条评论）；裸编号（正文、13 条评论）；未版本化资产（1 条评论） |
| [来源未涉及主张时明确依据不足](https://github.com/LittleDrinks/case-library/issues/282) | 关闭 | 裸编号（正文、1 条评论） |
| [审核取消或权限失效后停止交付结果](https://github.com/LittleDrinks/case-library/issues/281) | 关闭 | 裸编号（正文、2 条评论） |
| [批注最新修订原子合并并关闭](https://github.com/LittleDrinks/case-library/issues/280) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [同一批注继续第二轮讨论并保留正确修订归属](https://github.com/LittleDrinks/case-library/issues/279) | 关闭 | 会话归因（1 条评论）；派工词汇（3 条评论）；裸编号（正文、5 条评论） |
| [实际来源相悖时给出可核对的冲突分析](https://github.com/LittleDrinks/case-library/issues/278) | 关闭 | 裸编号（正文、1 条评论） |
| [审核读取实际来源并展示可核对的支持依据](https://github.com/LittleDrinks/case-library/issues/277) | 关闭 | 裸编号（正文、1 条评论） |
| [无来源审核指定层与历史追问保持具体可信](https://github.com/LittleDrinks/case-library/issues/276) | 关闭 | 裸编号（正文、1 条评论） |
| [无来源完整审核保留具体意见且不输出编造事实](https://github.com/LittleDrinks/case-library/issues/275) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [直接关闭批注且保留正文与讨论](https://github.com/LittleDrinks/case-library/issues/274) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、1 条评论） |
| [批注首轮真实 AI 修订可持久查看](https://github.com/LittleDrinks/case-library/issues/273) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [跨换行批注创建、编辑与刷新定位一致](https://github.com/LittleDrinks/case-library/issues/272) | 关闭 | 裸编号（正文、2 条评论） |
| [完整生成请求正确触发版本并显示真实结果](https://github.com/LittleDrinks/case-library/issues/271) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [统一实施规格：教师案例闭环、版本批注与审核真实性](https://github.com/LittleDrinks/case-library/issues/270) | 关闭 | 会话归因（正文、1 条评论）；裸编号（2 条评论） |
| [公开阅读案例时显示标签名称](https://github.com/LittleDrinks/case-library/issues/269) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [LLM 理解生成与直写请求，删除中文规则识别](https://github.com/LittleDrinks/case-library/issues/267) | 关闭 | 会话归因（正文）；派工词汇（正文、2 条评论）；裸编号（正文、7 条评论） |
| [来源审核：LLM 语义对照与真实引用](https://github.com/LittleDrinks/case-library/issues/265) | 开放 | 派工词汇（正文、1 条评论）；裸编号（正文、8 条评论）；未版本化资产（1 条评论） |
| [无来源审核重构：具体分析与待核实线索](https://github.com/LittleDrinks/case-library/issues/264) | 开放 | 裸编号（正文、5 条评论）；未版本化资产（1 条评论） |
| [批注多轮 AI 修订、合并并关闭与直接关闭](https://github.com/LittleDrinks/case-library/issues/263) | 关闭 | 会话归因（正文）；派工词汇（1 条评论）；裸编号（正文、3 条评论） |
| [持久批注锚点随正文编辑维护](https://github.com/LittleDrinks/case-library/issues/262) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、4 条评论） |
| [AI 完整生成稿持久化为只读版本](https://github.com/LittleDrinks/case-library/issues/261) | 关闭 | 本机地址（1 条评论）；派工词汇（3 条评论）；裸编号（正文、6 条评论） |
| [当前教师稿与只读版本 Tab、确认覆盖](https://github.com/LittleDrinks/case-library/issues/260) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、3 条评论） |
| [测试基础设施：环境隔离、复杂度与可读性、变异测试和中文 Gherkin](https://github.com/LittleDrinks/case-library/issues/259) | 关闭 | 绝对本机路径（2 条评论）；派工词汇（正文、3 条评论）；裸编号（2 条评论） |
| [pre-alpha.7 发布说明与用户手册交付](https://github.com/LittleDrinks/case-library/issues/258) | 关闭 | 会话归因（1 条评论）；派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [教师交付与验收文档（Markdown + 实际截图）](https://github.com/LittleDrinks/case-library/issues/257) | 关闭 | 裸编号（正文） |
| [审核基础能力分层测评（方案待确认）](https://github.com/LittleDrinks/case-library/issues/256) | 开放 | 裸编号（正文） |
| [新建案例后选择模板](https://github.com/LittleDrinks/case-library/issues/255) | 开放 | 无关键词命中 |
| [增加独立登录页面](https://github.com/LittleDrinks/case-library/issues/254) | 开放 | 无关键词命中 |
| [审核助手在证据不足时仍编造政策文件名](https://github.com/LittleDrinks/case-library/issues/253) | 开放 | 派工词汇（3 条评论）；裸编号（正文、1 条评论） |
| [原型 B：浮动批注关联 AI 修订](https://github.com/LittleDrinks/case-library/issues/252) | 关闭 | 会话归因（1 条评论）；裸编号（正文、1 条评论） |
| [原型 A：版本 Tab 与生成稿编辑](https://github.com/LittleDrinks/case-library/issues/251) | 关闭 | 裸编号（正文、2 条评论） |
| [AI 对话放大与还原动效](https://github.com/LittleDrinks/case-library/issues/248) | 开放 | 无关键词命中 |
| [接入上游逐段审核规则为业务 Skill](https://github.com/LittleDrinks/case-library/issues/247) | 关闭 | 裸编号（2 条评论） |
| [原型：正文区域预览候选与定位批注的协作](https://github.com/LittleDrinks/case-library/issues/246) | 关闭 | 本机地址（正文）；裸编号（正文、1 条评论） |
| [修复 AI 待办列表显示与虚构候选预览链接](https://github.com/LittleDrinks/case-library/issues/245) | 关闭 | 无关键词命中 |
| [支持管理员审核模式的只读私人 AI 对话](https://github.com/LittleDrinks/case-library/issues/241) | 关闭 | 裸编号（正文） |
| [修复素材详情 Markdown 与下载入口](https://github.com/LittleDrinks/case-library/issues/239) | 关闭 | 无关键词命中 |
| [加宽加入我的案例弹窗](https://github.com/LittleDrinks/case-library/issues/238) | 关闭 | 无关键词命中 |
| [修复 Markdown 表格换行和横向滚动](https://github.com/LittleDrinks/case-library/issues/237) | 关闭 | 无关键词命中 |
| [[deploy] 将网页入口配置传入案例导出服务](https://github.com/LittleDrinks/case-library/issues/233) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 接通标签发现、结构化检索与分页](https://github.com/LittleDrinks/case-library/issues/232) | 关闭 | 裸编号（正文、2 条评论） |
| [[search] 公共检索页接入分组标签与 AND/OR](https://github.com/LittleDrinks/case-library/issues/231) | 关闭 | 裸编号（正文、1 条评论） |
| [修复正文写入后的画布刷新与撤销标识连接](https://github.com/LittleDrinks/case-library/issues/226) | 关闭 | 裸编号（正文） |
| [为正文写工具提供完整结构化参数，修复真实模型初稿生成失败](https://github.com/LittleDrinks/case-library/issues/224) | 关闭 | 裸编号（正文、1 条评论） |
| [修复初稿写入链路的函数长度与 CI 门禁](https://github.com/LittleDrinks/case-library/issues/222) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent-ui] 思考过程生成期间也默认折叠](https://github.com/LittleDrinks/case-library/issues/219) | 关闭 | 裸编号（1 条评论） |
| [[agent] 约束事实依据、任务理解与执行状态，避免无依据承诺](https://github.com/LittleDrinks/case-library/issues/215) | 关闭 | 裸编号（正文） |
| [[agent] 支持生成初稿写入正文，明确指令直接执行并可撤销](https://github.com/LittleDrinks/case-library/issues/214) | 关闭 | 裸编号（正文） |
| [[agent] 核对并接通真实模型的 Thinking 展示](https://github.com/LittleDrinks/case-library/issues/213) | 关闭 | 裸编号（正文、1 条评论） |
| [[workbench] 落地定稿侧栏与消息内 Skill 交互](https://github.com/LittleDrinks/case-library/issues/212) | 关闭 | 会话归因（2 条评论）；本机地址（3 条评论）；裸编号（正文、3 条评论） |
| [[sources] 从右侧资料条目插入正文引用](https://github.com/LittleDrinks/case-library/issues/211) | 关闭 | 会话归因（正文）；裸编号（正文、1 条评论） |
| [[workbench] 加入我的案例支持百级草稿检索并修正选择布局](https://github.com/LittleDrinks/case-library/issues/210) | 关闭 | 裸编号（正文、2 条评论） |
| [[search] AI 摘要引用编号直接链接到来源详情](https://github.com/LittleDrinks/case-library/issues/209) | 关闭 | 会话归因（正文）；裸编号（正文、2 条评论） |
| [[ui] 正确渲染检索摘要与工作台对话的 Markdown](https://github.com/LittleDrinks/case-library/issues/208) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 将已验证的正文选区位置传入修订上下文](https://github.com/LittleDrinks/case-library/issues/206) | 关闭 | 裸编号（正文） |
| [[agent-ui] 对话恢复的来源权限与工具耗时](https://github.com/LittleDrinks/case-library/issues/201) | 关闭 | 会话归因（1 条评论）；裸编号（正文、2 条评论） |
| [[reader] 下架与回答完成的原子提交](https://github.com/LittleDrinks/case-library/issues/200) | 关闭 | 绝对本机路径（1 条评论）；裸编号（正文） |
| [[sources] 修正素材内容入口与实时可用状态](https://github.com/LittleDrinks/case-library/issues/197) | 关闭 | 裸编号（正文、1 条评论） |
| [[artifact] 原生选区单段修订与完整结果提交](https://github.com/LittleDrinks/case-library/issues/192) | 关闭 | 裸编号（正文、2 条评论） |
| [[workflow] 发布后另开新稿与旧版引用](https://github.com/LittleDrinks/case-library/issues/174) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、3 条评论） |
| [[workflow] 投稿、带原因退回和通过即发布](https://github.com/LittleDrinks/case-library/issues/173) | 关闭 | 裸编号（正文、3 条评论） |
| [[sources] 正文引用标记与 DOCX 来源清单](https://github.com/LittleDrinks/case-library/issues/172) | 关闭 | 裸编号（正文、1 条评论） |
| [[sources] 统一资料条目与固定版本权限](https://github.com/LittleDrinks/case-library/issues/171) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、3 条评论） |
| [[reader] 阅读、编辑和审核共用工作台](https://github.com/LittleDrinks/case-library/issues/170) | 关闭 | 裸编号（正文、3 条评论） |
| [[reader] 公开版本上的私人对话 API](https://github.com/LittleDrinks/case-library/issues/169) | 关闭 | 绝对本机路径（1 条评论）；派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [[skills] Run 固定版本并按需读取资源](https://github.com/LittleDrinks/case-library/issues/168) | 关闭 | 会话归因（1 条评论）；裸编号（正文、3 条评论） |
| [[skills] 后台发布页面与教师 Skill 选择](https://github.com/LittleDrinks/case-library/issues/167) | 关闭 | 会话归因（正文）；派工词汇（3 条评论）；裸编号（正文、6 条评论） |
| [[skills] 上传存储、版本目录与管理员发布 API](https://github.com/LittleDrinks/case-library/issues/166) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [[skills] 解析 Skill ZIP 元数据与中文资源路径](https://github.com/LittleDrinks/case-library/issues/165) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [[search] 标签条件、分面计数和 Agent 查询](https://github.com/LittleDrinks/case-library/issues/164) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、4 条评论） |
| [[tags] 工作台选择标签与后台目录管理页面](https://github.com/LittleDrinks/case-library/issues/163) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、3 条评论） |
| [[tags] 管理员维护分组标签目录 API](https://github.com/LittleDrinks/case-library/issues/162) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、3 条评论） |
| [[cleanup] 停止追踪本地 Agent 设置和记忆文件](https://github.com/LittleDrinks/case-library/issues/161) | 关闭 | 裸编号（正文、1 条评论） |
| [[extract] 在案例对话中提取 Word、图片与表格](https://github.com/LittleDrinks/case-library/issues/159) | 开放 | 无关键词命中 |
| [[sources] 统一案例资料区、固定版本引用与 Word 来源清单](https://github.com/LittleDrinks/case-library/issues/158) | 关闭 | 绝对本机路径（1 条评论）；派工词汇（2 条评论）；裸编号（1 条评论） |
| [[wayfinder] 确定受限资料的指定教师授权规则（later）](https://github.com/LittleDrinks/case-library/issues/157) | 开放 | 无关键词命中 |
| [[wayfinder] 确定 Agent 检索工具的输入、结果与引用衔接](https://github.com/LittleDrinks/case-library/issues/156) | 关闭 | 无关键词命中 |
| [[wayfinder] 确定闭环验收与现有工作项的取舍](https://github.com/LittleDrinks/case-library/issues/155) | 关闭 | 会话归因（1 条评论）；裸编号（1 条评论） |
| [[wayfinder] 确定教学成果与审核发布的边界](https://github.com/LittleDrinks/case-library/issues/154) | 关闭 | 无关键词命中 |
| [[wayfinder] 确定 Skill 元数据识别、发布与加载规则](https://github.com/LittleDrinks/case-library/issues/153) | 关闭 | 无关键词命中 |
| [[wayfinder] 确定对话中提取文档的行为](https://github.com/LittleDrinks/case-library/issues/152) | 关闭 | 无关键词命中 |
| [[wayfinder] 确定读者工作台到个人草稿的衔接](https://github.com/LittleDrinks/case-library/issues/151) | 关闭 | 无关键词命中 |
| [[wayfinder] 确定选材、推荐与专题集的使用规则](https://github.com/LittleDrinks/case-library/issues/150) | 关闭 | 会话归因（3 条评论） |
| [[wayfinder] 教师案例使用与内容发布闭环](https://github.com/LittleDrinks/case-library/issues/149) | 关闭 | 会话归因（正文）；裸编号（1 条评论） |
| [[ci] 基础镜像 digest 钉版并纳入指纹，防 FROM 浮动 tag 拉到旧基座](https://github.com/LittleDrinks/case-library/issues/145) | 关闭 | 裸编号（正文） |
| [[ci] 提速三阶段：GHCR 预构建镜像跳过 PR 构建导出（E2E 6m→~4m）](https://github.com/LittleDrinks/case-library/issues/143) | 关闭 | 派工词汇（正文、1 条评论）；裸编号（正文、1 条评论） |
| [[e2e] search-materials 素材掌控台条目偶现不渲染（#136 后复发的时序窗口）](https://github.com/LittleDrinks/case-library/issues/141) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、10 条评论） |
| [[ci] 提速二阶段：backend e2e 拆并行 job + stop -t 1 / healthcheck interval / concurrency](https://github.com/LittleDrinks/case-library/issues/139) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、1 条评论） |
| [[ci] 低风险提速批次：pytest-xdist、镜像去重、mongo 与构建重叠、Playwright workers=2](https://github.com/LittleDrinks/case-library/issues/138) | 关闭 | 派工词汇（正文）；裸编号（1 条评论） |
| [[e2e] 手工批注移动端视图偶现元素缺失](https://github.com/LittleDrinks/case-library/issues/137) | 关闭 | 裸编号（正文、3 条评论） |
| [[e2e] 消除检索目录同步窗口导致的公共检索用例抖动](https://github.com/LittleDrinks/case-library/issues/135) | 关闭 | 派工词汇（1 条评论）；裸编号（正文、1 条评论） |
| [[ci] 复用 BuildKit 层缓存消除 CI 冷构建](https://github.com/LittleDrinks/case-library/issues/133) | 关闭 | 裸编号（正文、1 条评论） |
| [[ci] 修复 workflow 校验失败恢复门禁](https://github.com/LittleDrinks/case-library/issues/131) | 关闭 | 裸编号（正文） |
| [[provider] 证明真实 Mongo 失败与双 lease 续租](https://github.com/LittleDrinks/case-library/issues/126) | 关闭 | 派工词汇（正文、2 条评论）；裸编号（正文、1 条评论） |
| [[provider] 收敛生产 Chat smoke 到持久化终态](https://github.com/LittleDrinks/case-library/issues/125) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、1 条评论） |
| [[provider] 接入受限生产模型同路径](https://github.com/LittleDrinks/case-library/issues/122) | 关闭 | 派工词汇（正文、8 条评论）；裸编号（正文、7 条评论） |
| [[chat] 固化 Thread 真源与单活动 Run](https://github.com/LittleDrinks/case-library/issues/121) | 关闭 | 派工词汇（正文、4 条评论）；裸编号（正文、4 条评论） |
| [[agent] 跑通确定性单轮 Chat seam](https://github.com/LittleDrinks/case-library/issues/120) | 关闭 | 派工词汇（4 条评论）；裸编号（正文、4 条评论） |
| [[release] 通过真实模型教师闭环并交付演示环境](https://github.com/LittleDrinks/case-library/issues/119) | 关闭 | 会话归因（正文、1 条评论）；派工词汇（正文）；裸编号（6 条评论） |
| [[cutover] 删除旧 AI 闭环并固化合并门禁](https://github.com/LittleDrinks/case-library/issues/118) | 关闭 | 会话归因（1 条评论）；裸编号（正文、3 条评论） |
| [[chat] 定稿成熟消息时间线](https://github.com/LittleDrinks/case-library/issues/117) | 关闭 | 会话归因（1 条评论）；绝对本机路径（1 条评论）；派工词汇（1 条评论）；裸编号（正文、2 条评论） |
| [[threads] 创建和切换命名 Thread](https://github.com/LittleDrinks/case-library/issues/116) | 关闭 | 裸编号（正文、9 条评论） |
| [[runs] 完成停止、重试和断线恢复](https://github.com/LittleDrinks/case-library/issues/115) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [[agent] 跑通最小单段修订 tracer](https://github.com/LittleDrinks/case-library/issues/114) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、2 条评论） |
| [[decision] 固定首次可用 Agent 侧栏的产品边界](https://github.com/LittleDrinks/case-library/issues/113) | 关闭 | 无关键词命中 |
| [[research] 固定测试层级与返工阻断门禁](https://github.com/LittleDrinks/case-library/issues/112) | 关闭 | 无关键词命中 |
| [[prototype] 定义 Agent 侧栏的会话与编辑交互](https://github.com/LittleDrinks/case-library/issues/111) | 关闭 | 无关键词命中 |
| [[decision] 固定 Agent 对话的公共协议与持久化状态](https://github.com/LittleDrinks/case-library/issues/110) | 关闭 | 无关键词命中 |
| [[research] 选择成熟 Agent 对话实现的复用边界](https://github.com/LittleDrinks/case-library/issues/109) | 关闭 | 无关键词命中 |
| [[task] 审计当前 Agent tracer 与新目标的保留边界](https://github.com/LittleDrinks/case-library/issues/108) | 关闭 | 无关键词命中 |
| [[task] 重置旧 Milestone 与 Agent Issue](https://github.com/LittleDrinks/case-library/issues/107) | 关闭 | 无关键词命中 |
| [[wayfinder] 首次可用的 Agent 编辑侧栏](https://github.com/LittleDrinks/case-library/issues/106) | 关闭 | 无关键词命中 |
| [[teaching] 生成并导出完整教学交付包](https://github.com/LittleDrinks/case-library/issues/105) | 开放 | 裸编号（正文） |
| [[skills] 建立通用 Skill 发布与调用通道，接入教师 v2.1 包](https://github.com/LittleDrinks/case-library/issues/104) | 关闭 | 会话归因（正文）；本机地址（1 条评论）；绝对本机路径（2 条评论）；派工词汇（3 条评论）；裸编号（3 条评论） |
| [[admin] 增加案例类型与学科分布看板](https://github.com/LittleDrinks/case-library/issues/103) | 关闭 | 裸编号（正文、1 条评论） |
| [[submission] 在“我的案例”提供投稿与模板下载入口](https://github.com/LittleDrinks/case-library/issues/102) | 关闭 | 裸编号（正文、1 条评论） |
| [[search] 收敛案例检索与目录同步](https://github.com/LittleDrinks/case-library/issues/101) | 关闭 | 绝对本机路径（2 条评论）；派工词汇（3 条评论）；裸编号（3 条评论） |
| [[collections][later] 建立专题集并提供主题案例入口](https://github.com/LittleDrinks/case-library/issues/100) | 开放 | 裸编号（1 条评论） |
| [[cases] 在“我的案例”管理收藏案例](https://github.com/LittleDrinks/case-library/issues/99) | 开放 | 无关键词命中 |
| [[home] 修复“中心组学习资源”无法点击进入](https://github.com/LittleDrinks/case-library/issues/98) | 关闭 | 裸编号（正文、1 条评论） |
| [[submission] 在“我的案例”展示完整投稿状态](https://github.com/LittleDrinks/case-library/issues/97) | 关闭 | 裸编号（正文、1 条评论） |
| [[cases] 建立学科与课程思政元素元数据](https://github.com/LittleDrinks/case-library/issues/96) | 关闭 | 裸编号（正文、1 条评论） |
| [[admin] 引入 Element Plus 作为管理界面基座](https://github.com/LittleDrinks/case-library/issues/89) | 关闭 | 裸编号（1 条评论） |
| [[teaching] 成套教学材料生成与分层导出](https://github.com/LittleDrinks/case-library/issues/88) | 关闭 | 裸编号（正文、1 条评论） |
| [[knowledge] 建立知识库入库管线](https://github.com/LittleDrinks/case-library/issues/87) | 关闭 | 裸编号（正文、1 条评论） |
| [[search] 启用 Meilisearch 混合检索与可信度排序](https://github.com/LittleDrinks/case-library/issues/86) | 关闭 | 裸编号（1 条评论） |
| [[editor] 批注锚点与版本对比迁移到 ProseMirror 原生机制](https://github.com/LittleDrinks/case-library/issues/85) | 开放 | 裸编号（正文） |
| [[platform] 泛化检索租约为通用异步任务执行器](https://github.com/LittleDrinks/case-library/issues/84) | 关闭 | 派工词汇（正文）；裸编号（1 条评论） |
| [[documents] 固定版式导出迁移到 docxtpl 模板](https://github.com/LittleDrinks/case-library/issues/83) | 关闭 | 裸编号（1 条评论） |
| [[materials] 用 MarkItDown 统一导入文件的文本抽取](https://github.com/LittleDrinks/case-library/issues/82) | 关闭 | 裸编号（1 条评论） |
| [[agent] 接入 SearXNG 作为联网检索提供方](https://github.com/LittleDrinks/case-library/issues/81) | 关闭 | 裸编号（正文） |
| [[agent] 在输入框显式启用本次联网检索](https://github.com/LittleDrinks/case-library/issues/80) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 在工作台输入框选择并移除挂载素材引用](https://github.com/LittleDrinks/case-library/issues/79) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 由案例挂载关系解析引用素材上下文](https://github.com/LittleDrinks/case-library/issues/78) | 关闭 | 裸编号（正文、1 条评论） |
| [[workbench] 保持正文选区并完成手动批注交互](https://github.com/LittleDrinks/case-library/issues/77) | 关闭 | 裸编号（正文、1 条评论） |
| [[workbench] 持久化手动批注并校验文本锚点](https://github.com/LittleDrinks/case-library/issues/76) | 关闭 | 裸编号（正文） |
| [[materials] 从素材掌控台进入详情并恢复浏览状态](https://github.com/LittleDrinks/case-library/issues/75) | 关闭 | 裸编号（正文） |
| [[materials] 建立无泄漏的素材详情读取接口](https://github.com/LittleDrinks/case-library/issues/74) | 关闭 | 裸编号（正文） |
| [[materials] 将素材目录查询固定为每页 20 条](https://github.com/LittleDrinks/case-library/issues/73) | 关闭 | 裸编号（正文） |
| [[deploy] 实现可回退的受控发布与数据保留流程](https://github.com/LittleDrinks/case-library/issues/72) | 关闭 | 裸编号（正文、1 条评论） |
| [[deploy] 提供生产拓扑与受控配置校验](https://github.com/LittleDrinks/case-library/issues/71) | 关闭 | 派工词汇（正文）；裸编号（正文、1 条评论） |
| [[workbench] 呈现局部编辑候选并应用确认动作](https://github.com/LittleDrinks/case-library/issues/70) | 关闭 | 裸编号（正文） |
| [[workbench] 建立工作版本保存、冲突与快照协调接口](https://github.com/LittleDrinks/case-library/issues/69) | 关闭 | 裸编号（正文） |
| [[workbench] 确认 AI 局部编辑的桌面与移动原型](https://github.com/LittleDrinks/case-library/issues/68) | 关闭 | 裸编号（正文） |
| [[agent] 执行显式联网检索并将授权 URL 保存为平台素材](https://github.com/LittleDrinks/case-library/issues/67) | 关闭 | 裸编号（正文、2 条评论） |
| [[agent] 按案例权限执行平台资料检索](https://github.com/LittleDrinks/case-library/issues/66) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 定义 ToolResult、授权检查与会话审计边界](https://github.com/LittleDrinks/case-library/issues/65) | 关闭 | 裸编号（正文、2 条评论） |
| [[workbench] 让 AssistantRail 只呈现写作会话状态](https://github.com/LittleDrinks/case-library/issues/64) | 关闭 | 裸编号（正文） |
| [[workbench] 收敛写作会话的状态、取消与候选阻塞接口](https://github.com/LittleDrinks/case-library/issues/63) | 关闭 | 裸编号（正文） |
| [[agent] 将结构化候选转换为单一 SSE result 事件](https://github.com/LittleDrinks/case-library/issues/62) | 关闭 | 裸编号（正文、1 条评论） |
| [[agent] 在服务端校验工作版本快照与请求字段](https://github.com/LittleDrinks/case-library/issues/61) | 关闭 | 裸编号（正文、1 条评论） |
| [[ci] 从当前主线导出可复用的 Docker 依赖层构建](https://github.com/LittleDrinks/case-library/issues/60) | 关闭 | 裸编号（正文、1 条评论） |
| [[workbench] 稳定版本历史中的创建快照交互](https://github.com/LittleDrinks/case-library/issues/59) | 开放 | 裸编号（正文） |
| [[ci] 输出 verify 分段结果并提供定向复跑入口](https://github.com/LittleDrinks/case-library/issues/58) | 关闭 | 无关键词命中 |
| [[content] 收敛知识与素材导入、交换和生命周期](https://github.com/LittleDrinks/case-library/issues/50) | 开放 | 无关键词命中 |
| [[agent] 工作台 AI 输入框接入联网检索](https://github.com/LittleDrinks/case-library/issues/49) | 关闭 | 裸编号（正文、2 条评论） |
| [[agent] 支持通过 @ 引用当前案例挂载素材](https://github.com/LittleDrinks/case-library/issues/48) | 关闭 | 裸编号（正文、2 条评论） |
| [[workbench] 修复划词上下文与手动批注](https://github.com/LittleDrinks/case-library/issues/47) | 关闭 | 裸编号（正文、1 条评论） |
| [[ci] 缓存 Docker 依赖层并消除重复下载](https://github.com/LittleDrinks/case-library/issues/46) | 关闭 | 裸编号（2 条评论） |
| [[materials] 跑通素材列表、详情与首页入口](https://github.com/LittleDrinks/case-library/issues/45) | 关闭 | 派工词汇（2 条评论）；裸编号（3 条评论） |
| [[brand] 统一前端产品名称为“强国有我”思政案例库](https://github.com/LittleDrinks/case-library/issues/44) | 关闭 | 裸编号（1 条评论） |
| [[admin] 管理平台 AI 连接与模型](https://github.com/LittleDrinks/case-library/issues/43) | 关闭 | 裸编号（1 条评论） |
| [[admin] 收敛账号、平台 AI 与供给统计后台](https://github.com/LittleDrinks/case-library/issues/42) | 开放 | 无关键词命中 |
| [[data] 建立统一数据交换模块](https://github.com/LittleDrinks/case-library/issues/41) | 关闭 | 裸编号（1 条评论） |
| [[admin] 数据管理与数据来源可见性](https://github.com/LittleDrinks/case-library/issues/40) | 关闭 | 裸编号（1 条评论） |
| [[总览] 教师案例闭环：范围、进度与交付顺序](https://github.com/LittleDrinks/case-library/issues/39) | 关闭 | 会话归因（正文）；派工词汇（3 条评论）；裸编号（正文、5 条评论） |
| [[create] 完成一次可复用的案例创建与投稿入口](https://github.com/LittleDrinks/case-library/issues/38) | 开放 | 无关键词命中 |
| [[artifact] 固化单段修订安全闭环](https://github.com/LittleDrinks/case-library/issues/37) | 关闭 | 派工词汇（2 条评论）；裸编号（正文、6 条评论） |
| [[workbench] 统一只读工作台、私人讨论与加入我的案例](https://github.com/LittleDrinks/case-library/issues/36) | 关闭 | 裸编号（2 条评论） |
| [[release] 建立可验证、可回退的发布路径](https://github.com/LittleDrinks/case-library/issues/35) | 开放 | 裸编号（1 条评论） |
| [[发布] GHCR 镜像与一键更新](https://github.com/LittleDrinks/case-library/issues/34) | 关闭 | 无关键词命中 |
| [[tooling] Upgrade Codex Security and preserve failed-scan evidence](https://github.com/LittleDrinks/case-library/issues/33) | 关闭 | 派工词汇（正文） |
| [[content] Prepare the governed production resource catalog](https://github.com/LittleDrinks/case-library/issues/32) | 关闭 | 无关键词命中 |
| [[ops] Build and verify a production deployment topology](https://github.com/LittleDrinks/case-library/issues/31) | 关闭 | 派工词汇（正文）；裸编号（1 条评论） |
| [[search] 统一有效检索自动摘要与空查询浏览](https://github.com/LittleDrinks/case-library/issues/30) | 关闭 | 派工词汇（5 条评论）；裸编号（1 条评论） |
| [[quality] Make the function-length gate pass](https://github.com/LittleDrinks/case-library/issues/29) | 关闭 | 裸编号（2 条评论） |
| [[release] 为 v2 启用分支保护与 CI 诊断产物](https://github.com/LittleDrinks/case-library/issues/28) | 关闭 | 裸编号（1 条评论） |
| [[knowledge] 重设计知识层与课程内容导入](https://github.com/LittleDrinks/case-library/issues/27) | 关闭 | 裸编号（正文、2 条评论） |
| [[decision] 统一所有持久化来源为平台素材](https://github.com/LittleDrinks/case-library/issues/26) | 关闭 | 裸编号（正文、1 条评论） |
| [[documents] Add de-identification confirmation for external export](https://github.com/LittleDrinks/case-library/issues/25) | 关闭 | 裸编号（正文、1 条评论） |
| [[cases] Model and maintain the complete teaching kit](https://github.com/LittleDrinks/case-library/issues/24) | 关闭 | 裸编号（2 条评论） |
| [[create] Add course, stage, purpose, and layered templates](https://github.com/LittleDrinks/case-library/issues/23) | 关闭 | 裸编号（正文、1 条评论） |
| [[context] 使用资料区多份来源检索、读源并修订](https://github.com/LittleDrinks/case-library/issues/22) | 关闭 | 会话归因（1 条评论）；派工词汇（1 条评论）；裸编号（3 条评论） |
| [[docs] Rewrite design references to contain current facts only](https://github.com/LittleDrinks/case-library/issues/21) | 关闭 | 裸编号（1 条评论） |
| [[ai] Evaluate a mature client for OpenAI-compatible streaming](https://github.com/LittleDrinks/case-library/issues/20) | 关闭 | 裸编号（2 条评论） |
| [[architecture] Deepen the search catalog synchronization module](https://github.com/LittleDrinks/case-library/issues/19) | 关闭 | 裸编号（1 条评论） |
| [[architecture] Deepen the search catalog projection module](https://github.com/LittleDrinks/case-library/issues/18) | 关闭 | 裸编号（1 条评论） |
| [[submission] 统一投稿审核与发布版本更新](https://github.com/LittleDrinks/case-library/issues/17) | 关闭 | 绝对本机路径（1 条评论）；派工词汇（3 条评论）；裸编号（2 条评论） |
| [[agent] 建立唯一 Chat 与 Run seam](https://github.com/LittleDrinks/case-library/issues/16) | 关闭 | 派工词汇（正文、2 条评论）；裸编号（正文、3 条评论） |
| [[architecture] Deepen the work-version coordination module](https://github.com/LittleDrinks/case-library/issues/15) | 关闭 | 裸编号（1 条评论） |
| [重写工作台 Agent 提示词与上下文协议](https://github.com/LittleDrinks/case-library/issues/14) | 关闭 | 裸编号（正文、2 条评论） |
| [[aidevops] Add AI-assisted DevOps skills and pipeline automation](https://github.com/LittleDrinks/case-library/issues/13) | 关闭 | 会话归因（正文）；裸编号（2 条评论） |
| [[ops] Add temporary Docker Mongo backup and restore runbook](https://github.com/LittleDrinks/case-library/issues/11) | 关闭 | 裸编号（2 条评论） |
| [[create] Update case content placeholder to latest template](https://github.com/LittleDrinks/case-library/issues/10) | 关闭 | 裸编号（2 条评论） |
| [[perf] Define and run 100-user peak load test](https://github.com/LittleDrinks/case-library/issues/9) | 关闭 | 裸编号（2 条评论） |
| [[ai] Support multi-model review runs with managed model list](https://github.com/LittleDrinks/case-library/issues/8) | 关闭 | 无关键词命中 |
| [[search] Add semantic/vector retrieval backend for case discovery](https://github.com/LittleDrinks/case-library/issues/7) | 关闭 | 裸编号（正文） |
| [[agent] Add agent-friendly case retrieval API](https://github.com/LittleDrinks/case-library/issues/6) | 关闭 | 裸编号（正文） |
| [[auth] Expired token should clear visible user state](https://github.com/LittleDrinks/case-library/issues/5) | 关闭 | 无关键词命中 |
| [[create] New case entry restores previous edit draft](https://github.com/LittleDrinks/case-library/issues/4) | 关闭 | 本机地址（1 条评论）；绝对本机路径（1 条评论）；裸编号（2 条评论） |
| [学段不能多选](https://github.com/LittleDrinks/case-library/issues/2) | 关闭 | 裸编号（1 条评论） |
| [[documents] Export DOCX with AI/admin comments and official Chinese fonts](https://github.com/LittleDrinks/case-library/issues/1) | 关闭 | 裸编号（3 条评论） |
