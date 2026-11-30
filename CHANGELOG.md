# 更新日志

软件当前版本为 0.7.8b。这里只概述版本变化，操作以[帮助](帮助.md)为准，详细报告与证据见[历史档案](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/README.md)。

## 0.7.8b — 2026-11-30

- 整理文档入口和测试目录，新增浏览器全量测试命令 `npm run test:browser:all`。
- 修正撤权用例的棋子数据和旧存档版本提示的测试断言。

## 0.7.8 — 2026-11-24

- 修正棋子更新和移动回执反复复制先攻数组、导致 DM 端先攻血量与备注消失的问题。

## 0.7.7 — 2026-11-02

- 移除独立血量盘，改为先攻条目 DM 专用展开区：血量、其他数据，草稿编辑与保存。
- 私有字段服务端过滤，普通编辑保留私有内容；schema 6 拒绝旧档。
- 修复依赖漏洞：body-parser 2.4.0、Vite 6.4.5。

## 0.7.6 — 2026-11-02

- 棋子清单批量隐藏/显形，桌面右键隐藏与删除/归还，保留隐藏后的选择。
- 棋面文字允许为空。
- 顶部音乐开关保持播放器挂载，待处理推送显示提示。
- 血量盘支持四个文本字段、共享编辑及 DM 展示隐藏。隐藏数据仍同步，普通玩家不能修改隐藏数据或删除隐藏条目。
- 房间 schema 5，不兼容旧档，不提供迁移。

## 0.7.5

修复错误日志丢失诊断原因：保留经处理的错误类型、说明和有效错误码。复用原有 10 秒维护循环，每约 15 分钟尝试一次定时资源回收；临时图片引用有效期改为 30 分钟。启动及按需回收、心跳、会话、存档和 schema 4 保持不变，无新增依赖或配置。

[实际验证](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/VALIDATION-0.7.5.md)。

## 0.7.4

将个人自由角色卡接入原“角色卡管理”按钮，支持默认示意卡、文本占位提示、整数竖式、计数标签、拖拽反馈及 JSON/TXT 文件操作。桌面/手机弹窗适配，关闭保留本次编辑；角色卡不广播、不进入房间备份。通用 CMD 版本同步为 0.7.4。房间 schema 仍为 4。

[实际验证](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/VALIDATION-0.7.4.md)。

## 0.7.3

修复普通/公共棋子连续放置重叠，以及玩家批量归还被过期 ID 阻断。存档格式仍为 schema 4。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.7.3.md)。

## 0.7.2

增加 A–Z 公共棋子盒、普通棋子隐藏、短文字、定位、上传进度与最终移动回执；调整在线和断线恢复机制。存档升级到 schema 4，拒绝旧档且不迁移。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.7.2.md)。

## 0.7.1

保守精简实现与测试辅助代码；补充设置帮助和通用 Windows 启动脚本。私人脚本独立于公开包。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.7.1.md)。

## 0.7.0

增加独立恢复页、公共投骰理由和登录页版本号；固定通用 Windows 启动入口。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.7.0.md)。

## 0.6.9

修复开发模式音频代理、临时断线保留桌面和恢复流程，并将 tsx 列为生产运行依赖。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.9.md)。

## 0.6.8

加入临时 ID、会话保持、DM 独立席位及在线玩家管理。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.8.md)。

## 0.6.7

加入棋子快速克隆、本地 Shift 多选与一次确认的批量删除。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.7.md)。

## 0.6.6

加入 DM Delete 删除快捷键并补充项目制作署名。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.6.md)。

## 0.6.5

加入多地图、背景缩放、资源预算、掀桌和房间 MP3 音乐。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.5.md)。

## 0.6.1

统一运行日志格式并补充关键事件记录；整理测试断言和辅助代码。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.1.md)。

## 0.6.0

集中配置限额、明确服务端授权、收窄面板更新范围；删除失效地址配置及未启用批量界面。后续 060fix 补齐 Core 独立浏览器构建产物。

[详细记录](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/UPGRADE-0.6.0.md)。

## 更早版本

已有交接和验证记录保存在[历史档案](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/README.md)，不从缺少的材料补写完整版本史。

## 文档整理（2026-10-24）

重写 README，整合帮助和当前专题，归档升级、任务与验证材料，修正文档链接。此次不改程序功能，版本号保持 0.7.3。文档检查记录见[整理验证](https://github.com/hxzjzrcq/SMALLTABLE/blob/c2e521d849930691fdeb147dba165cc216ab4b0d/docs/history/DOCUMENTATION-2026-10-24.md)。
