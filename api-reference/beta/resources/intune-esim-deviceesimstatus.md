---
title: "deviceESimStatus resource type"
description: "Represents the reported eSIM profiles and status for a Microsoft Intune managed device."
author: "ab-starr"
ms.localizationpriority: medium
ms.subservice: "intune"
doc_type: resourcePageType
ms.date: 12/09/2026
---

# deviceESimStatus resource type

Namespace: microsoft.graph

> **Important:** Microsoft supports Intune /beta APIs, but they are subject to more frequent change. Microsoft recommends using version v1.0 when possible. Check an API's availability in version v1.0 using the Version selector.

> **Note:** The Microsoft Graph API for Intune requires an [active Intune license](https://go.microsoft.com/fwlink/?linkid=839381) for the tenant.


Represents the reported embedded SIM (eSIM) profiles and status for a Microsoft Intune managed device.

Use the list operation to retrieve eSIM status across devices in a tenant. Each object represents one device and can contain multiple profiles. This API is read-only and supports only listing the collection. Getting an individual object by ID, creating, updating, and deleting objects aren't supported.

All calls to retrieve this resource require the Intune role-based access control (RBAC) permission `managedDevices/Read` (`Microsoft.Intune/ManagedDevices/Read`), in addition to the Microsoft Graph permission scopes described in the [list operation](../api/intune-esim-deviceesimstatus-list.md#permissions).

## Methods

|Method|Return type|Description|
|:---|:---|:---|
|[List](../api/intune-esim-deviceesimstatus-list.md)|[deviceESimStatus](../resources/intune-esim-deviceesimstatus.md) collection|List the reported eSIM profiles and status for managed devices in a tenant.|

## Properties

|Property|Type|Description|
|:---|:---|:---|
|eSimProfiles|[eSimProfile](../resources/intune-esim-esimprofile.md) collection|The eSIM profiles reported for the device. This complex property is always included in list responses; it isn't a navigation relationship. Required. Read-only.|
|id|String|The unique identifier of the managed device in Intune. Key. Required. Read-only.|
|lastSyncDateTime|DateTimeOffset|The date and time, in UTC, when the reported eSIM data was last written or updated in the service. This timestamp doesn't necessarily indicate the device's last contact with Intune. Optional. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type. For the properties of each profile, see [eSimProfile](../resources/intune-esim-esimprofile.md).

<!-- {
  "blockType": "resource",
  "keyProperty": "id",
  "optionalProperties": [
    "lastSyncDateTime"
  ],
  "@odata.type": "microsoft.graph.deviceESimStatus"
} -->
```json
{
  "@odata.type": "#microsoft.graph.deviceESimStatus",
  "eSimProfiles": [
    {
      "@odata.type": "#microsoft.graph.eSimProfile"
    }
  ],
  "id": "String (identifier)",
  "lastSyncDateTime": "String (timestamp)"
}
```
