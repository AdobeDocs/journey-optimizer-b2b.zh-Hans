---
title: XDM字段管理
description: 使用XDM字段管理可控制Journey Optimizer B2B edition可用的数据。
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# XDM字段管理

体验数据模型(XDM)字段是向[!DNL Journey Optimizer B2B Edition]应用程序提供数据的架构元素。 将XDM字段用作历程节点、购买群组中的过滤器和限制条件，并用于内容功能，如电子邮件个性化和条件内容。

架构根据标准XDM用户档案定义字段。 标准XDM配置包括个人资料、商业帐户和体验事件。 关系架构还定义了一些字段，这些字段允许您以类似于传统关系数据库的方式对结构化数据进行建模。

Adobe Experience Platform (AEP)架构通常包含复杂层次结构中的许多字段。 遍历XDM架构树需要时间。 XDM字段管理通过仅显示与您的历程、购买组和个性化相关的字段而简化字段选择。  管理员启用这些字段以在Journey Optimizer B2B edition中使用，包括只读或可编辑的字段。

了解XDM并与数据工程师或B2B客户数据平台(CDP)数据建模利益相关者进行协作的管理员使用以下步骤为[!DNL Journey Optimizer B2B Edition]配置XDM字段。

## 访问XDM配置

1. 在左侧导航中，选择&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 配置]**。

1. 单击中间面板上的&#x200B;**[!UICONTROL XDM配置]**。

   * 使用&#x200B;**[!UICONTROL Standard]**&#x200B;和&#x200B;**[!UICONTROL Relational]**&#x200B;选项卡添加新字段并在Journey Optimizer B2B edition中提供。

   * 使用&#x200B;**[!UICONTROL 事件]**&#x200B;选项卡可[选择特定的AEP Experience Events及其关联字段](./configure-aep-events.md)以用于历程事件节点。

## 支持的字段类型和限制 {#field-types-limits}

[!DNL Journey Optimizer B2B Edition]将您选择的每个XDM字段映射到兼容的字段类型。 目标类型的限制可以比XDM架构更严格。 例如，XDM字符串字段没有默认长度限制，但[!DNL Journey Optimizer B2B Edition]将字符串值限制为255或2,000个字符。

下表列出了支持的XDM类型以及适用于其值的限制：

| XDM类型 | Journey Optimizer B2B Edition类型 | 限制 |
| --- | --- | --- |
| 字符串 | 字符串 | [默认XDM字段](./field-mapping.md)为255个字符。 其他托管字段为2,000个字符。 |
| 数字（双精度） | 浮点值 | 小数值可能会四舍五入。 |
| 整数、长、短、字节 | 整数 | -2,147,483,648至2,147,483,647 |
| 布尔值 | 布尔值 | `true` 或 `false` |
| 日期 | 日期 | 1000至9999年 |
| 日期时间 | 日期时间 | 1000至9999年 |

不支持对象、映射和数组类型。 枚举字段使用其基础类型的限制。 例如，字符串枚举字段使用字符串限制。

对于人员自定义字符串属性，将裁剪超过2,000个字符的值。 帐户和机会同步拒绝超限值，错误为610。

## 字段选择

>[!IMPORTANT]
>
>您可以通过选择新字段或取消选择不再需要的字段来随时更新字段选择。 使用此架构发布历程时，会锁定架构结构。 不支持删除或重命名架构、添加新字段或更改字段类型，这可能会导致历程失败。

使用以下指南进行字段选择：

* Select仅列出具有[支持的字段类型](#field-types-limits)的字段，并确保其值在每个类型的限制之内。
* 仅当历程中使用架构后，您才能添加新字段。
* 删除、重命名或更改字段类型可能会导致历程功能问题。 处理架构时请务必谨慎。
* 请勿重命名或删除架构，或修改关系架构中的键。

### 标准架构

在&#x200B;_[!UICONTROL 标准]_&#x200B;选项卡中，您可以编辑标准类的&#x200B;_托管字段_&#x200B;和&#x200B;_可更新字段_：

* 受管字段显示在历程、购买群组和个性化功能中。
* 可更新字段用作&#x200B;_更新帐户配置文件_&#x200B;和&#x200B;_更新人员配置文件_&#x200B;历程节点的约束。

![显示XDM配置的“标准类”选项卡](./assets/xdm-standard.png){width="600" zoomable="yes"}

该列表包括两个类：

* **[!UICONTROL XDM 轮廓]**
* **[!UICONTROL XDM业务帐户]**

显示的类信息包括：

* 托管字段数
* 可更新字段数
* 上次更新时间

要从合并架构中选择字段，请单击类名以打开“受管理的字段选择”对话框。 或者，单击&#x200B;_更多菜单_ (**...**) 图标，并在托管字段和可更新字段之间进行选择。

![单击“更多”菜单图标以在托管字段和可更新字段之间进行选择](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>字段必须首先是&#x200B;_托管_，然后才能是&#x200B;_可更新_。 您选择的&#x200B;_可更新字段_&#x200B;必须存在于用户提供的架构中。 您的架构不得包含必填字段，系统定义的字段除外。

#### 受管字段

选择&#x200B;**[!UICONTROL 托管字段]**&#x200B;时，_选择字段_&#x200B;对话框将列出所有可配置的字段。

1. 每个XDM架构最多Select 100个字段。

   使用&#x200B;_[!UICONTROL 搜索]_&#x200B;字段按名称筛选显示的列表。 使用&#x200B;**[!UICONTROL 仅显示选定字段]**&#x200B;滑块查看当前选择。

   ![显示可配置字段选项的标准XDM架构的托管字段选择对话框](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 保存]**&#x200B;以确认您的选择。

#### 可更新字段

要选择通过&#x200B;**[!UICONTROL 更新帐户配置文件]**&#x200B;或&#x200B;**[!UICONTROL 更新人员配置文件]**&#x200B;历程操作修改的字段，请设置可更新字段。

在配置可更新字段之前，它们必须驻留在自定义数据集中。 有关自定义数据集工作流的演练，请参阅[创建数据集并摄取数据](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"}，并使用&#x200B;**[!UICONTROL 从架构创建数据集]**&#x200B;选项。 此数据集用于隔离可更新字段。 所有可更新字段都必须在此数据集中。

>[!IMPORTANT]
>
>可更新字段的护栏：
>
>* 架构 — 架构必须使用B2B人员主身份(`b2b.personKey.sourceKey`)。 在XDM Individual Profile类中，架构中的任何必填字段都必须由系统定义，如`identityMap`或`personID`。
>* 数据集 — 请勿将已使用的数据集用于其他目的。 作为最佳做法，请专门创建用于存储可更新字段的专用数据集。 为每个XDM架构使用单独的数据集。

为个体轮廓创建数据集，并为企业帐户创建另一个数据集。 在配置过程中选择每个新数据集：

1. 对于&#x200B;**[!UICONTROL 数据集]**，请选择您创建的新数据源。

1. 从所选数据集中选择字段。

   ![用于从XDM架构配置中的数据集选择可更新字段的对话框](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 保存]**&#x200B;以应用更改。

### 关系架构

关系架构允许您创建自定义数据类。 通过访问多个数据集，您可以创建专门针对您的数据需求定制的类。 在历程决策和电子邮件个性化中使用[关系架构](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/xdm/schema/relational#)进行业务实体，如购买、许可和事件注册。 您最多可以选择20个架构，每个架构最多可以选择50个字段。

有多个功能支持使用配置的关系架构和字段：

* [内容个性化](../content/personalization.md#custom-datasets)
* [历程决策（拆分路径）](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [购买小组角色](../buying-groups/buying-groups-role-templates.md#add-the-template-roles)（仅限B2B人员）

>[!NOTE]
>
>此功能当前支持与帐户和人员相关的自定义对象用例，并计划在将来支持更多标准对象用例。

您可以使用架构编辑器创建关系架构（在左侧导航中转到&#x200B;**[!UICONTROL 数据管理]** > **[!UICONTROL 架构]**）。

>[!BEGINSHADEBOX]

**架构要求**

在[创建用于 [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data)的架构时，需要以下配置值：

* 行为：记录
* 分段：已启用
* 关系类型：多对一
* 引用架构：B2B帐户或B2B人员
* 必填字段：主键、外键和版本描述符
* 关联的数据集：已定义并映射到架构

>[!ENDSHADEBOX]

要选择在[!DNL Journey Optimizer B2B Edition]中使用的关系架构字段，请执行以下操作：

1. 选择&#x200B;**[!UICONTROL 关系]**&#x200B;选项卡以查看您的架构。

   架构编辑器中的![关系架构选项卡显示Adobe Journey Optimizer B2B edition的业务实体字段](assets/xdm-relational.png){width="600" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 选择关系XDM架构]**。

   >[!NOTE]
   >
   >在此测试版功能中，仅支持&#x200B;_帐户和人员多对一自定义对象_。

1. 选择关系架构并单击&#x200B;**[!UICONTROL 下一步]**。

   ![在对话框中选择关系架构](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. 输入命名空间或使用默认命名空间。 单击&#x200B;**[!UICONTROL 下一步]**。

   只能设置命名空间一次，并且无法撤消此操作。

   ![创建命名空间对话框中的默认命名空间](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. 查看关系架构字段。

   单击&#x200B;_信息_ ![信息图标](../assets/do-not-localize/icon-info-light.svg)图标以查看字段元数据。

1. 选择要为历程和个性化启用的字段。

   平台会自动选择以下必填字段：

   * 外键
   * 主键
   * 版本描述符

   使用&#x200B;_[!UICONTROL 搜索]_&#x200B;字段按名称筛选显示的列表。 使用&#x200B;**[!UICONTROL 仅显示选定字段]**&#x200B;滑块查看当前选择。

   ![在对话框中选择关系架构的字段](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 保存]**。
