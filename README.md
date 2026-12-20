# 教师教研活动与成果管理系统

**项目编号** `027`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 027，教师教研活动与成果管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向中小学或高校基层教学组织，管理教研组、学期计划、集体备课、听评课、专题研讨、课例改进、资料共享、成果申报和学时统计。

#### 适用角色

- **教师**　报名活动、提交备课材料、评课、反思和成果。
- **教研组长**　编制计划、发布活动、分工、审核材料和统计组内完成情况。
- **教务管理员**　审批计划、维护学时规则、审核成果和查看全校报表。
- **专家/评委**　评审优秀课例、教研论文、资源包等成果。

#### 核心功能

- **组织与学期**　管理学科、年级、教研组、成员、组长、学期和学时任务。
- **学期计划**　教研组制定目标、活动类型、次数、时间安排和预期成果，教务审批。
- **活动发布**　集体备课、公开课、听评课、专题研讨、课题分享等类型。
- **报名与分工**　指定主持、主讲、记录、评课人和参与者，检查教师时间冲突。
- **活动执行**　页面验证码签到，上传议程、记录、照片和参与情况。
- **听评课**　按教学目标、内容、方法、互动、效果评分，填写优点和改进建议。
- **资源库**　将已审核的教案、课件、试题、反思按学科、年级、主题分类检索。
- **成果申报**　教师提交课例、论文、课题、获奖或资源包，经组长和教务审核。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

关联区域展示教师教研活动与教研成果的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **活动申报页**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **材料归档中心**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **成果关系图**　单独呈现“教研活动与成果关联图谱”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **活动**　草稿→已发布→报名中→进行中→待归档→已归档。
- 必要的活动记录、照片和反思未齐全时不得归档和生成学时。
- 学时确认后修改需建立调整记录，不直接改原始台账。

- **主流程**　活动申报→院系审核→活动开展→材料归档→成果登记→认定。

#### 系统设计

**技术要求**

教案、课件、评课表、活动照片和成果文件使用上传组件，支持版本记录。学时由活动签到、成果审核和规则统一计算。

#### 可演示的业务场景

**统计与验收**

统计活动类型、学科、参与率、学时达成、评课分布、资源数、成果等级和教研组完成率。验收覆盖学期计划、角色分工、时间冲突、签到、评课、课例版本、成果审核和学时申诉。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/027/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 027」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
