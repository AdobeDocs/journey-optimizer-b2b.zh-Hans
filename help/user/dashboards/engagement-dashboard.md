---
title: 参与概述仪表板
description: 在参与概述仪表板中了解活动和过滤器如何确定客户、购买组和人员的参与和非参与计数。
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# 参与概述仪表板

使用[!DNL Adobe Journey Optimizer B2B Edition]中的参与度概述仪表板监控跨帐户、购买组和人员的参与度。 圆环图显示参与状态的摘要，折线图显示随时间发生的变化。

要访问&#x200B;_参与仪表板_，请在左侧导航中选择&#x200B;**[!UICONTROL 仪表板]**&#x200B;项目。 然后选择页面顶部的&#x200B;**[!UICONTROL 参与]**&#x200B;选项卡。

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![参与仪表板](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## 功能板填充规则 {#dashboard-population}

仪表板计算不同帐户、购买群组，以及活动与所选日期范围和属性筛选器相匹配的人员。 计数会排除已删除的记录，并需要相关的活动关系。

相符记录分类如下：

* **[!UICONTROL 参与]**：在选定报告期间至少具有一个符合条件的入站参与活动的记录。
* **[!UICONTROL 未参与]**：在该期间具有匹配活动但没有符合条件的入站参与活动的记录。

[!UICONTROL 未参与]计数不包括数据库中的每个非活动记录。 记录必须具有匹配选定日期范围的活动，以及要显示在任一类别中的过滤器。

这些分类与[参与度分数](../buying-groups/engagement-scores.md)不同，后者使用加权活动和角色计算数值分数。 仪表板使用报告期间的符合条件活动，而不是数字分数阈值。

与[Web参与仪表板](./web-engagement-dashboard.md)不同（该仪表板计算页面查看次数），该仪表板计算具有匹配活动的不同记录。 这两个仪表板衡量参与度的不同方面，因此其总数不能直接进行比较。

## 按客户/购买群体/人员列出的参与度 {#engagement-accounts-buying-groups-people}

圆形图将匹配的帐户、购买群组或人员划分为[!UICONTROL 已参与]和[!UICONTROL 未参与]类别。 中心图显示该图表的匹配记录的总数。

![按帐户和人员进行的参与](assets/engagement-accounts.png){width="500"}

## 随着时间的推移，客户/购买组/参与人员 {#engagement-over-time}

这些折线图显示一段时间内匹配帐户、购买组或人员的计数。 单独的行显示[!UICONTROL Engaged]和[!UICONTROL Not engaged]记录。 将鼠标悬停在一行上可查看给定日期的计数。

![在一段时间内按帐户和人员进行的参与](assets/engagement-accounts-over-time.png){width="500"}

## 筛选数据 {#filter-data}

您可以按日期范围和属性筛选显示的数据。

### 日期范围过滤器 {#date-range-filter}

使用右上角的&#x200B;_[!UICONTROL 日期范围筛选器]_&#x200B;根据日期范围筛选数据。

![按日期范围筛选显示的数据](./assets/engagement-date-filter.png){width="380"}

对于&#x200B;**[!UICONTROL 自定义]**&#x200B;范围，请单击&#x200B;_日历_ （![日历图标](../assets/do-not-localize/icon-calendar.svg) ）图标以指定开始日期和结束日期。 结束日期默认为当天。

![按属性筛选显示的数据](./assets/engagement-date-filter-custom.png){width="380"}

### 属性过滤器 {#attribute-filter}

单击左上角的&#x200B;_筛选器_ （![筛选器图标](../assets/do-not-localize/icon-filter.svg)）图标，以使用以下任一属性筛选显示的数据：

* 解决方案兴趣
* 参与类型
* 区域
* 行业
* 购买群组成员角色

![按属性筛选显示的数据](./assets/engagement-dashboard-filters.png){width="500"}

Select中每个属性的值数量与您要用于筛选数据的值数量相同，然后单击&#x200B;**[!UICONTROL 应用]**。

## 使用数据 {#engage-with-data}

要使用数据，请使用每个图表右上角的&#x200B;_更多_ ( **...** )菜单。

![参与仪表板数据 — 操作菜单](assets/engagement-action-menu.png){width="300"}

### 穿透钻取 {#drill-through}

对于圆形图，请选择&#x200B;**[!UICONTROL 穿透钻取]**&#x200B;以深入分析各个组参与数据。

应用于仪表板的全局过滤器（日期范围和属性）会转移。 单击左上角的&#x200B;_筛选器_ （![筛选器图标](../assets/do-not-localize/icon-filter.svg)）图标以[更改穿透钻取视图的属性筛选器](#filter-data)。 使用右上角的日期范围选择器以[更改穿透钻取视图的日期范围](#date-range-filter)。

![穿透钻取以访问图形数据](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| 帐户参与度 | 购买群组参与度 | 人员参与 |
| ---------------------- | --------------------------- | -------------------- |
| <li>帐户名称 <li>状态 <li>参与的人数（数字）<li>参与活动（数量） <li>上次参与（日期） | <li>购买群组 <li>帐户 <li>解决方案兴趣 <li>状态 <li>参与活动（数量） | <li>名称 <li>状态 <li>电子邮件（地址） <li>参与活动（数量） <li>上次参与（日期） |

您可以单击右上方的&#x200B;_更多_&#x200B;菜单图标( **...**)，然后选择&#x200B;**[!UICONTROL 查看更多]**&#x200B;以[查看扩展数据和见解](#view-more)。

### 查看更多信息 {#view-more}

选择&#x200B;**[!UICONTROL 查看更多]**&#x200B;以查看扩展数据和见解。

![按帐户和人员进行的参与](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

根据图表，存在以下项的扩展数据：

| 按客户/购买组/人员列出的参与度 | 帐户/购买组/参与人员 |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>已参与 <li>未参与 | <li>日期 <li>帐户/购买组/人员（数量） <li>已参与/未参与 |

要复制扩展数据，请单击右上方的&#x200B;**[!UICONTROL 下载CSV]**。
