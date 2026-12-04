---
user-guide-title: Journey Optimizer B2B Edition 文档
user-guide-description: 了解 Adobe Journey Optimizer B2B Edition 以及如何使用它通过内置的生成式 AI 和行业领先的自动化来编排帐户及购买群组历程。
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Journey Optimizer B2B Edition 用户指南 {#user}

+ [Adobe Journey Optimizer B2B Edition 文档](guide-overview.md)
+ [发行说明](./release-notes/release-notes.md)
+ 快速入门 {#get-started}
  + [Journey Optimizer B2B Edition 概述](about-journey-optimizer-b2b-edition.md)
  + 环境设置 {#admin-setup}
    + [设置核对清单](./setup-ultimate.md)
    + [命名空间和架构](./data/namespaces-schemas.md)
    + [XDM字段选择](./admin/xdm-field-management.md)
    + [体验事件和字段](./admin/configure-aep-events.md)
    + [品牌化域](./start/branding-domains.md)
    + [电子邮件跟踪和投放](./start/email-protocols.md)
    + [电子邮件设置](./start/email-setup.md)
    + [Marketo Engage历程操作](./admin/marketo-actions-connect.md)
    + [用户管理](./admin/user-management.md)
  + [用户载入](./start/get-started.md)
  + [登录和主页](home-page.md)
+ 数据 {#data}
  + [数据可用性和同步计时](./data/data-availability-timing.md)
  + [导出的数据集](./data/aep-exported-datasets.md)
  + [数据集查询](./data/aep-query-examples.md)
+ AI功能 {#ai-capabilities}
  + [概述](./ai-coworker/ai-overview.md)
  + [启用访问](./ai-coworker/enable-ai-access.md)
  + [问题指导](./ai-coworker/question-guidance.md)
  + [意图分数](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [概述](./agents/coworker-overview.md)
    + [B2B帐户和人员的受众技能](./agents/audience-skills-b2b.md)
    + [B2B的历程技能](./agents/journey-skills.md)
+ 智能仪表板 {#dashboards}
  + [分析仪表板](./dashboards/intelligent-dashboard.md)
  + [参与仪表板](./dashboards/engagement-dashboard.md)
  + [Web参与仪表板](./dashboards/web-engagement-dashboard.md)
  + [电子邮件性能报表](./dashboards/email-performance-dashboard.md)
  + [购买组仪表板](./dashboards/buying-groups-dashboard.md)
  + [历程功能板](./dashboards/journeys-dashboard.md)
+ 历程管理 {#journeys}
  + [帐户和人员历程](./journeys/journeys-overview.md)
  + [创建和发布历程](./journeys/create-publish-journey.md)
  + {hide-from-toc}[历程流量控制](./journeys/journey-traffic-control.md)
  + [历程重新进入](./journeys/journey-re-entry.md)
  + {hide-from-toc}[历程节点](./journeys/journey-nodes.md)
  + 历程节点 {#journey-nodes}
    + [帐户受众](./journeys/account-audience-nodes.md)
    + [人员受众](./journeys/person-audience-nodes.md)
    + [执行操作](./journeys/action-nodes.md)
    + [侦听事件](./journeys/listen-for-event-nodes.md)
    + [拆分和合并路径](./journeys/split-merge-paths-nodes.md)
    + [变体拆分路径](./journeys/variant-split-paths-nodes.md)
    + [下一个最佳路径](./journeys/next-best-path-node.md)
    + [等待](./journeys/wait-nodes.md)
    + [外部节点](./journeys/external-nodes.md)
  + [历程详细信息](./journeys/journey-details.md)
+ 历程内容 {#journey-content}
  + 渠道营销管理 {#channel-marketing}
    + [同意概述](./content/channels-consent-preferences.md)
    + [电子邮件选择退出对齐](./content/opt-out-alignment.md)
  + [短信渠道](./content/sms-authoring.md)
  + [WhatsApp 渠道](./content/whatsapp-authoring.md)
  + 电子邮件渠道 {#email-channel}
    + [添加电子邮件](./content/add-email.md)
    + [发送时间优化](./content/email-send-time-optimization.md)
    + [电子邮件创作](./content/email-authoring.md)
    + [生成电子邮件内容](./content/generate-content-emails.md)
    + [GenStudio 工作流](./content/genstudio-email-workflow.md)
    + [用于电子邮件设计的深色模式](./content/email-dark-mode.md)
    + [受监管的模板](./content/email-authoring-governance.md)
    + [电子邮件重复数据删除](./content/email-deduplication.md)
    + [电子邮件跟踪](./content/email-tracking-manage.md)
  + Web 渠道 {#web-channel}
    + [概述](./content/web-experiences.md)
    + [Web体验设计](./content/web-experience-design.md)
    + [单页应用程序](./content/web-single-page-applications.md)
  + [自定义个性化令牌](./content/personalization-my-tokens.md)
+ Audiences {#audiences}
  + [Experience Platform受众](./audiences/account-audience-overview.md)
  + [定位外部受众](./audiences/target-external-audience.md)
  + [LinkedIn帐户匹配的受众](./data/linkedin-account-matched-audiences.md)
  + [默认XDM字段](./admin/field-mapping.md)
  + [测试用户档案](./audiences/test-profiles.md)
+ 帐户 {#accounts}
  + 购买群组 {#buying-groups}
    + [概述](./buying-groups/buying-groups-overview.md)
    + [解决方案兴趣](./buying-groups/solution-interests.md)
    + [角色模板](./buying-groups/buying-groups-role-templates.md)
    + [默认和自定义角色](./buying-groups/default-custom-roles.md)
    + [角色洞察](./buying-groups/buying-group-role-insights.md)
    + 购买群组评分 {#scoring}
      + [参与度评分](./buying-groups/engagement-scores.md)
      + [完整性评分](./buying-groups/completeness-scores.md)
    + [购买群组阶段](./buying-groups/buying-group-stages.md)
    + [创建购买群组](./buying-groups/buying-groups-create.md)
    + [导出帐户](./audiences/account-list-export.md)
    + [In-CRM Insights](./buying-groups/incrm-insights.md)
  + 帐户列表 {#account-lists}
    + [概述](./accounts/account-lists.md)
    + [在历程中使用](./accounts/account-lists-journeys.md)
  + 人员列表 {#people-lists}
    + [概述](./audiences/people-lists.md)
    + [静态人员列表](./audiences/people-lists-static.md)
    + [动态人员列表](./audiences/people-lists-dynamic.md)
    + [在历程中使用](./audiences/people-lists-journeys.md)
  + 销售体验 {#sales-experience}
    + [帐户详细信息](./accounts/account-details.md)
    + [购买群组详细信息](./buying-groups/buying-group-details.md)
    + [个人详细信息](./accounts/person-details.md)
    + [CRM 链接](./accounts/crm-linking.md)
+ 内容管理 {#content-management}
  + 电子邮件 {#emails}
    + [处理电子邮件内容](./content/emails-list.md)
    + 预览和验证 {#preview}
      + [模拟内容](./content/email-simulate-content.md)
      + [测试电子邮件渲染](./content/email-test-rendering.md)
      + [垃圾邮件报告](./content/email-spam-report.md)
    + [电子邮件协作](./content/email-collaboration-tools.md)
  + 资产 {#assets}
    + [概述](./content/assets-overview.md)
    + [C2PA 元数据](./content/c2pa-metadata.md)
    + 内部资产 {#internal-dam}
      + [使用内部资产](./content/internal-image-assets.md)
      + [使用 Adobe Express 编辑图像](./content/image-edit-adobe-express.md)
    + [Experience Manager 图像资产](./content/aem-assets.md)
  + 模板 {#templates}
    + [内容监管](./content/template-content-governance.md)
    + 电子邮件模板 {#email-templates}
      + [概述](./content/email-templates.md)
      + [电子邮件模板创作](./content/email-template-authoring.md)
      + [高级HTML编辑](./content/email-template-advanced-html.md)
      + [将图像转换为模板](./content/email-template-image-convert.md)
    + 登陆页面模板 (Beta) {#landing-page-templates}
      + [概述](./content/landing-page-templates.md)
      + [登陆页面模板设计](./content/landing-page-template-design.md)
  + 片段 {#visual-fragments}
    + [概述](./content/fragments.md)
    + [片段创作](./content/fragment-authoring.md)
  + 表单 {#forms}
    + [概述](./content/forms.md)
    + [表单设计](./content/form-design.md)
  + 登陆页面 {#landing-pages}
    + [概述](./content/landing-pages.md)
    + [创建并发布](./content/landing-pages-create-publish.md)
    + [登陆页面设计](./content/landing-page-design.md)
    + [生成登陆页面内容](./content/generate-content-landing-pages.md)
  + 内容设计工具 {#content-design}
    + [内容模块](./content/content-modules.md)
    + [结构组件](./content/structure-components.md)
    + [内容组件](./content/content-components.md)
    + [自定义 CSS](./content/design-custom-css.md)
  + 品牌（Beta 版） {#brands}
    + [概述](./content/brands-overview.md)
    + [管理和创建](./content/brands-manage-create.md)
    + [创作AI模型](./content/generative-ai-models.md)
  + [品牌主题](./content/brand-themes.md)
  + [用于内容的生成式 AI](./content/generative-ai-content.md)
  + [内容评估](./content/content-evaluation.md)
  + [条件内容](./content/conditional-content.md)
  + [内容辅助功能](./content/accessible-content.md)
  + 个性化 {#personalization}
    + [概述](./content/personalization.md)
    + [个性化语法](./content/personalization-syntax.md)
    + [辅助函数列表](./content/personalization-helper-functions.md)
    + [脚本生成器(Beta)](./content/script-builder.md)
+ 管理 {#admin}
  + [治理](./admin/governance.md)
  + [隐私管理](./admin/privacy-management.md)
  + [人物角色映射](./admin/persona-mapping.md)
  + 配置 {#configurations}
    + [AEM Assets 存储库](./admin/configure-aem-repositories.md)
    + [意图数据](./admin/intent-data.md)
    + [参与度评分权重](./admin/engagement-score-weighting.md)
    + [外部操作](./admin/configure-external-actions.md)
    + {hide-from-toc}[为事件集合配置数据流](./data/aep-event-collection.md)
  + 渠道 {#channels}
    + [电子邮件配置](./admin/configure-channels-emails.md)
    + [短信配置](./admin/configure-channels-sms.md)
    + [WhatsApp配置](./admin/configure-channels-whatsapp.md)
    + [Web渠道配置](./admin/configure-channels-web.md)
    + [登陆页面配置](./admin/configure-channels-landing-pages.md)
    + [Forms配置](./admin/configure-channels-forms.md)
