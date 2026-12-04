---
title: 使电子邮件选择退出与[!DNL Marketo Engage]保持一致
description: 了解如何保持电子邮件取消订阅在[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]和生产[!DNL Marketo Engage]实例之间保持一致。
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# 将电子邮件选择退出与[!DNL Marketo Engage]对齐 {#align-opt-outs}

如果您还使用生产[!DNL Marketo Engage]实例，则可以保持电子邮件选择退出（取消订阅）在[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]和[!DNL Marketo Engage]之间保持一致。 然后，在一个系统中取消订阅的人会在所有系统中被抑制。 生产[!DNL Marketo Engage]实例是可选的，因此此页面仅在您使用生产实例的情况下适用。 有关[!DNL Journey Optimizer B2B Edition]在发送时如何评估同意的信息，请参阅[同意首选项](./channels-consent-preferences.md)。

## 涉及的系统 {#align-systems}

| 系统 | 选择退出对齐中的角色 |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | [!DNL Journey Optimizer B2B Edition]的个人资料存储区和真实来源。 它包含所有源均更新的同意属性。 |
| [!DNL Journey Optimizer B2B Edition] | 通过电子邮件取消订阅事件发送电子邮件并捕获取消订阅。 |
| 为[!DNL Journey Optimizer B2B Edition]设置了[!DNL Marketo Engage]实例 | 一个后台实例，支持[!DNL Journey Optimizer B2B Edition]的电子邮件投放和工作流。 它不是面向客户的，并且您不直接使用它。 |
| 生产[!DNL Marketo Engage]实例 | 您的主[!DNL Marketo Engage]实例。 它可以运行从[!DNL Journey Optimizer B2B Edition]触发的操作，但不与[!DNL Journey Optimizer B2B Edition]共享数据。 只有当将其设置为源连接时，其数据才会达到[!DNL Experience Platform]。 |

下图显示了选择退出在这些系统之间移动的方式，以及本页后面介绍的每个对齐选项。

![三个选项可在历程电子邮件、[!DNL Marketo Engage]和[!DNL Experience Platform]之间协调电子邮件同意。](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## 如何存储同意 {#align-consent-storage}

所有源均更新[!DNL Experience Platform]配置文件中的单个同意属性（选择加入或选择退出）。 [!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]都写入同一属性。 另外，当人员通过电子邮件选择退出时，在[!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]中都会生成取消订阅事件。

| 系统 | 字段 | 值 |
| --- | --- | --- |
| [!DNL Experience Platform] （[!DNL Journey Optimizer B2B Edition]的真实来源） | `consents.marketing.email.val` | `n` （选择退出），或没有值 |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

[!DNL Marketo Engage]源连接将`unsubscribed`映射到`consents.marketing.email.val`。 `TRUE`变为`n`。 `FALSE`没有生成值，[!DNL Journey Optimizer B2B Edition]会将该值视为已选择加入。

>[!CAUTION]
>
>这些字段使用不同的值格式和含义。 例如，在[!DNL Marketo Engage]中，`unsubscribed = TRUE`表示人员选择退出，而在[!DNL Experience Platform]中，`val = n`表示人员选择退出。 仔细映射值。
>
>由于[!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]写入相同的同意属性，因此单独对该属性进行同步会导致上次更新覆盖较早的更新并创建反馈循环。 以下选项可通过从取消订阅事件或单个来源同步来避免这种情况。

## 同步计划 {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition]和[!DNL Experience Platform]在后台以非对称计划同步同意：

* [!DNL Journey Optimizer B2B Edition]到[!DNL Experience Platform]：大约每4小时一次
* [!DNL Experience Platform]到[!DNL Journey Optimizer B2B Edition]：大约每24小时

大约每15分钟就有[!DNL Marketo Engage]个通过源连接进入[!DNL Experience Platform]的数据流。

>[!NOTE]
>
>此页面上的延迟是测试期间观察到的大致值。 它们不是服务级别承诺。

## 对齐选项 {#align-options}

以下选项涵盖同步的两个方向。 选项1和2将选择退出从[!DNL Journey Optimizer B2B Edition]发送到[!DNL Marketo Engage]。 选项3将选择退出从[!DNL Marketo Engage]发送到[!DNL Journey Optimizer B2B Edition]，并且还支持选择加入。

| | 选项1：历程操作 | 选项2：Audience activation | 选项3：[!DNL Marketo Engage]取消订阅页面 |
| --- | --- | --- | --- |
| 方向 | [!DNL Journey Optimizer B2B Edition]至[!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition]至[!DNL Marketo Engage] | [!DNL Marketo Engage]至[!DNL Journey Optimizer B2B Edition] |
| 捕获取消订阅的位置 | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| 近似延迟 | 大约30分钟 | 大约24-48小时 | 大约24小时 |

### 选项1：历程操作 {#align-option-journey}

[!DNL Journey Optimizer B2B Edition]个人历程侦听取消订阅事件并直接调用[!DNL Marketo Engage]营销活动。 此选项速度最快，并且提供近乎实时的抑制。 更改通过现有[!DNL Marketo Engage]源连接返回到[!DNL Experience Platform]。

![个人历程请求[!DNL Marketo Engage]营销活动以记录电子邮件取消订阅和同步同意。](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**数据流：**

1. 人员通过[!DNL Journey Optimizer B2B Edition]电子邮件取消订阅。 这将生成`directMarketing.emailUnsubscribed`事件，其范围以`mailingKey.sourceType`为单位。
1. 人员历程侦听该事件并运行&#x200B;**请求营销活动**&#x200B;操作。
1. 生产[!DNL Marketo Engage]实例中的触发器营销活动运行&#x200B;**更改数据值**&#x200B;流程步骤，该步骤将`unsubscribed`设置为`TRUE`。
1. 更新通过[!DNL Marketo Engage]源连接返回到[!DNL Experience Platform]。

取消订阅也从[!DNL Journey Optimizer B2B Edition]直接通过后台同步到达[!DNL Experience Platform]（大约4个小时）。

**延迟：**&#x200B;约30分钟。 这包括[!DNL Journey Optimizer B2B Edition]到[!DNL Marketo Engage]（近乎实时）、[!DNL Marketo Engage]智能营销活动以及[!DNL Marketo Engage]到[!DNL Experience Platform]（大约15分钟）。

**您设置的内容：**

* 在[!DNL Journey Optimizer B2B Edition]中：与生产[!DNL Marketo Engage]实例的集成、`emailUnsubscribed` （包括`mailingKey.sourceType`）的XDM事件配置以及具有&#x200B;**请求营销活动**&#x200B;操作的人员历程。
* 在[!DNL Marketo Engage]中：在&#x200B;**请求营销活动**&#x200B;上具有触发器营销活动，运行&#x200B;**更改数据值**&#x200B;的操作程序。

**福利：**

* 三个选项中速度最快的。
* 范围由`sourceType`确定，因此只传播源自[!DNL Journey Optimizer B2B Edition]的取消订阅。

**注意事项：**&#x200B;您必须生成和维护历程操作和接收智能营销活动。

### 选项2：Audience activation {#align-option-audience}

[!DNL Experience Platform]通过取消订阅事件构建受众并将其激活到[!DNL Marketo Engage]。 该逻辑位于[!DNL Experience Platform]中。 需要基于时间的标准才能支持选择加入。

![[!DNL Experience Platform]将取消订阅受众激活到[!DNL Marketo Engage]，营销活动记录选择退出。](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**数据流：**

1. 人员通过[!DNL Journey Optimizer B2B Edition]电子邮件取消订阅，并将取消订阅事件发送到[!DNL Experience Platform]。
1. 在[!DNL Experience Platform]中，使用基于时间的选择加入条件，在取消订阅事件上构建受众。
1. 受众已通过[!DNL Marketo Engage]目标激活到[!DNL Marketo Engage]。
1. [!DNL Marketo Engage]智能营销活动读取受众成员资格并将`unsubscribed`设置为`TRUE`。

**延迟：**&#x200B;约24-48小时。 这包括[!DNL Journey Optimizer B2B Edition]到[!DNL Experience Platform]（大约4个小时）、[!DNL Experience Platform]批次分段（每24个小时）、激活（大约2个小时）、[!DNL Marketo Engage]智能营销活动以及[!DNL Marketo Engage]到[!DNL Experience Platform]（大约15分钟）。

**您设置的内容：**

* 在[!DNL Experience Platform]中：基于取消订阅事件（非共享同意属性）的受众、基于时间的选择加入条件以及激活的[!DNL Marketo Engage]目标。
* 在[!DNL Marketo Engage]中：读取受众成员资格并运行&#x200B;**更改数据值**&#x200B;的智能营销活动。

**福利：**

* 基于事件而不是共享属性构建，这可避免反馈循环。
* 基于时间的标准会在用户选择重新加入时将其从取消订阅受众中删除。

**注意事项：**

* 比其他选项慢，因为它取决于批量分段计划。
* 更多系统要对齐（[!DNL Journey Optimizer B2B Edition]到[!DNL Experience Platform]、[!DNL Experience Platform]到[!DNL Marketo Engage]和[!DNL Marketo Engage]到[!DNL Experience Platform]）。

### 选项3：[!DNL Marketo Engage]取消订阅页面 {#align-option-marketo-page}

请在生产实例中使用[!DNL Marketo Engage]取消订阅页面，而不是使用[!DNL Journey Optimizer B2B Edition]取消订阅页面。 当人员取消订阅时，[!DNL Marketo Engage]将该人员的`unsubscribed`字段设置为`TRUE`。 [!DNL Marketo Engage]源连接将人员记录同步到[!DNL Experience Platform]，并将字段映射到同意属性。 后台同步随后将更改传递给[!DNL Journey Optimizer B2B Edition]。

![[!DNL Marketo Engage]取消订阅更新[!DNL Experience Platform]个人资料以禁止发送历程电子邮件。](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**数据流：**

1. 人员通过[!DNL Marketo Engage]取消订阅页面（或通过Web表单或CRM更新）取消订阅。 [!DNL Marketo Engage]在人员记录中将`unsubscribed`设置为`TRUE`。
1. [!DNL Marketo Engage]源连接将人员记录同步到[!DNL Experience Platform]并将`unsubscribed`映射到`consents.marketing.email.val`（设置为`n`）。
1. 后台同步将更新的同意属性从[!DNL Experience Platform]传递到[!DNL Journey Optimizer B2B Edition]。
1. 在[!DNL Journey Optimizer B2B Edition]中禁止显示该人员。

**延迟：**&#x200B;约24小时。 这包括[!DNL Marketo Engage]到[!DNL Experience Platform]（大约15分钟）和[!DNL Experience Platform]到[!DNL Journey Optimizer B2B Edition]（大约24小时）。

**您设置的内容：**&#x200B;现有[!DNL Marketo Engage]取消订阅选项（电子邮件、Web表单或CRM）以及[!DNL Experience Platform]中的现有[!DNL Marketo Engage]源连接。

**福利：**

* 可重复使用现有的源连接，因此无需进行任何新设置。
* 为取消订阅和选择加入提供一条路径。

**注意事项：**

* [!DNL Marketo Engage]取消订阅页面上发生的取消订阅未包含在[!DNL Journey Optimizer B2B Edition]电子邮件报表中。
* 由于来自[!DNL Experience Platform]的后台同步，[!DNL Journey Optimizer B2B Edition]中的强制实施需要大约24小时。

## 选择加入推荐 {#align-opt-in}

在[!DNL Marketo Engage]路由上保留选择加入。 重新同意源自[!DNL Marketo Engage]，并流经与选项3相同的源连接路径，而不是通过[!DNL Journey Optimizer B2B Edition]中内置的单独首选项中心。

![[!DNL Marketo Engage]选择加入更新[!DNL Experience Platform]用户档案以恢复历程电子邮件的资格。](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. 人员通过[!DNL Marketo Engage] Web表单选择重新加入，或者销售代表更新CRM中的记录。
1. [!DNL Marketo Engage]源连接将人员记录同步到[!DNL Experience Platform]。 将`unsubscribed`设置为`FALSE`后，同意属性将被清除，并且人员将被视为已选择加入。
1. 此人有资格再次接收来自[!DNL Journey Optimizer B2B Edition]的电子邮件。

此路由会重用现有设置，保留重新同意的单一来源，并避免写入多个系统中的共享同意属性，因为这会产生覆盖和反馈循环风险。 如果使用选项2，则还应使用受众的基于时间的标准，以便选择退出的人员退出取消订阅受众。
