# 基于SpringBoot+Vue的在线一对一辅导匹配与课堂质量监控系统

**项目编号** `NEW-018`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-018，基于SpringBoot+Vue的在线一对一辅导匹配与课堂质量监控系统」。具体材料以回复为准。

## 项目简介

建立教师画像与学员需求画像，按学科、年级、风格匹配并支持试听，课堂全程录制并抽检，结合出勤、作业完成、家长评分形成教师质量分。

一对一辅导的匹配靠顾问凭经验推荐，换老师成本高。课上得好不好没人管，家长投诉时才翻聊天记录，平台对教师质量缺乏客观数据。

#### 适用角色

- **家长**　提交需求、选择教师试听、约课、评价。
- **教师**　维护资料与档期、接单、上课、布置作业。
- **教研**　课堂抽检、质量评分、教师培训。
- **运营**　匹配派单、投诉处理、数据看板。

#### 核心功能

**匹配派单**

- **需求录入**　学科、年级、薄弱点、时间偏好。
- **智能推荐**　按标签匹配度排序，展示教师画像。
- **试听转化**　试听后一键转正式课。

- **课堂录制**　自动录制并归档，保留 90 天。

**质量监控**

- **质量分**　出勤 30% + 作业 20% + 家长评分 30% + 抽检 20%。
- **预警**　质量分连续两月下降触发培训。

#### 业务流程与规则

**核心业务流程**

家长填写学员情况（年级、学科、薄弱点、时间偏好）。系统按标签匹配教师并推荐，家长预约试听。试听满意后签约，生成固定课表。每次课录制，课后教师布置作业并批改。教研按比例抽检课堂，打分并给出改进建议。月度汇总出勤、作业、评分与抽检分，形成教师质量分。

**关键业务规则**

试听未完成的教师不可直接排正式课。课堂录制保留 90 天，超期自动清理。质量分低于 60 分暂停派单，需完成培训后恢复。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **教师画像**　相关记录包括关联账号、可教学科、可教年级、风格标签、教龄、评分、质量分。
- **学员需求**　相关记录包括学员、年级、学科、薄弱点、时间偏好、课时预算、待匹配、已匹配、已签约。
- **试听记录**　相关记录包括需求、教师、试听时间、家长反馈、是否转为正式。
- **课程**　相关记录包括需求、教师、上课时间、时长分钟、录制地址、待上、已完成、已取消、缺勤。
- **课堂抽检**　相关记录包括课程、教研、得分、各维度分 JSON、评语、抽检时间。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用教师画像、学员需求、试听记录定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-018/10.jpg)

### 功能要点

- 匹配派单

- 课堂管理

- 质量监控

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-018」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
