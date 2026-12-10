---
description: "Draft permissions for listing tenant-level eSIM status."
ms.topic: include
ms.localizationpriority: medium
---

<!-- Draft review: Personal Microsoft accounts are marked unsupported to match existing Intune documentation. The source specifies delegated work or school and application permissions but doesn't explicitly address personal accounts. Confirm before publication. -->

|Permission type|Least privileged permissions|Higher privileged permissions|
|:---|:---|:---|
|Delegated (work or school account)|DeviceManagementManagedDevices.Read.All|DeviceManagementManagedDevices.ReadWrite.All|
|Delegated (personal Microsoft account)|Not supported.|Not supported.|
|Application|DeviceManagementManagedDevices.Read.All|DeviceManagementManagedDevices.ReadWrite.All|
