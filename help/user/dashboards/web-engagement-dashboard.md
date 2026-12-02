---
title: Web参与仪表板
description: 通过页面查看分析、区域洞察和行业细分分析Web访客行为，为您的内容策略提供信息。
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 9%
---
# Web参与仪表板

使用[!DNL Adobe Journey Optimizer B2B Edition]中的Web参与仪表板了解访客如何与您的网页交互。 审核页面查看次数、已知和未知访客的查看次数份额以及按帐户地区和行业划分的活动。

要访问&#x200B;_Web参与仪表板_，请在左侧导航中选择&#x200B;**[!UICONTROL 仪表板]**&#x200B;项。 然后选择页面顶部的&#x200B;**[!UICONTROL Web参与]**&#x200B;选项卡。

![Web参与仪表板](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## 仪表板群体 {#dashboard-population}

仪表板计算页面查看次数，包括同一访客的重复查看次数。 页面查看总数是活动计数，而不是独特访客计数。 已知和未知访客百分比表示每个组的页面查看份额。

帐户区域和行业图表需要有效的帐户关联。 它们可能不包括在[热门页面查看次数](#top-page-views)中显示的每个视图。

与[参与度概述仪表板](./engagement-dashboard.md)不同（该仪表板计算不同的帐户、购买组和具有匹配活动的人员），该仪表板测量Web活动量。 这两个仪表板衡量参与度的不同方面，因此其总数不能直接进行比较。

## 筛选数据 {#filter-data}

单击左上角的&#x200B;_筛选器_ （![筛选器图标](../assets/do-not-localize/icon-filter.svg)）图标，以使用以下任意属性筛选显示的数据：

* **[!UICONTROL 帐户区域]** — 按与帐户关联的一个或多个选定地理区域筛选数据。
* **[!UICONTROL 帐户行业]** — 按与帐户关联的一个或多个选定行业分类筛选数据。
* **[!UICONTROL 日期范围]** — 按选定的日期范围筛选数据。 默认范围是当前日期。

![按属性筛选显示的数据](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select中每个属性的值数量与您要用于筛选数据的值数量相同，然后单击&#x200B;**[!UICONTROL 应用]**。

## [!UICONTROL 热门页面浏览量] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="最多页面浏览量"
>abstract="您网站上浏览次数最多的页面，有助于识别哪些内容带来了最多流量。"

此表显示前10个最常查看的网页，可帮助您识别哪些内容最受访客欢迎。 数据包括：

| 列 | 描述 |
| ------ | ----------- |
| 页面名称 | 网页的名称或标题。 |
| 查看次数总计 | 页面被查看的总次数，包括同一访客的重复查看次数。 |
| 已知访客(%) | 已知（已识别）访客获得的页面查看次数的百分比。 |
| 未知访客(%) | 归因未知（匿名）访客的页面查看次数的百分比。 |

![热门页面查看次数表](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL 按帐户区域划分的页面浏览量] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="按帐户区域划分的页面浏览量"
>abstract="按积极关联帐户的地理区域划分的页面查看计数。"

此可视化图表按帐户区域显示具有有效帐户关联的视图的页面视图计数。 使用它可以比较各个区域的Web活动。 将鼠标悬停在图表中的条形图上可查看以下详细信息：

* 帐户区域的名称
* 页面查看次数

![按帐户区域划分的页面浏览量](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL 按帐户行业划分的页面浏览量] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="按帐户行业划分的页面浏览量"
>abstract="按积极关联帐户的行业分类列出的页面查看计数。"

此可视化图表按帐户行业显示具有有效帐户关联的视图的页面查看计数。 使用它来比较各行业的Web活动。 将鼠标悬停在图表中的条形图上可查看以下详细信息：

* 帐户行业名称
* 页面查看次数

![按帐户行业划分的页面浏览量](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## 使用数据 {#engage-with-data}

要参与处理数据，请使用&#x200B;_更多_ (**...**) 每个图表右上角的菜单，然后选择&#x200B;**[!UICONTROL 查看更多]**&#x200B;以查看扩展数据和见解。

显示的弹出窗口包括一个图表和一个显示数据细分的表格。

要下载数据，请单击数据表右上角的&#x200B;**[!UICONTROL 下载CSV]**。

![热门页面查看表查看更多弹出窗口 — 单击下载CSV](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
