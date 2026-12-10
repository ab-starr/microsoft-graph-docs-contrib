---
title: "List deviceESimStatuses"
description: "List the reported eSIM profiles and status for Microsoft Intune managed devices in a tenant."
author: "ab-starr"
ms.localizationpriority: medium
ms.subservice: "intune"
doc_type: apiPageType
ms.date: 12/09/2026
---

# List deviceESimStatuses

Namespace: microsoft.graph

> **Important:** Microsoft supports Intune /beta APIs, but they are subject to more frequent change. Microsoft recommends using version v1.0 when possible. Check an API's availability in version v1.0 using the Version selector.

> **Note:** The Microsoft Graph API for Intune requires an [active Intune license](https://go.microsoft.com/fwlink/?linkid=839381) for the tenant.


List the reported embedded SIM (eSIM) profiles and status for managed devices in a tenant. Each [deviceESimStatus](../resources/intune-esim-deviceesimstatus.md) object represents one device and includes its **eSimProfiles** collection.

This API is read-only. Getting an individual object by ID, creating, updating, and deleting objects aren't supported.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions only if your app requires it. For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

The `DeviceManagementManagedDevices.ReadWrite.All` permission grants the same read-only access as `DeviceManagementManagedDevices.Read.All` for this API. It doesn't enable write operations.

All calls to this API, including requests for subsequent pages, require the Intune role-based access control (RBAC) permission `managedDevices/Read` (`Microsoft.Intune/ManagedDevices/Read`). This requirement is in addition to the Microsoft Graph permission scopes.

## HTTP request

<!-- { "blockType": "ignored" } -->
```http
GET /deviceManagement/deviceESimStatuses
```

## Optional query parameters

This method supports the `$top` query parameter to control the number of devices returned per page. The default page size is 50 devices, and the maximum is 1,000. Values greater than 1,000 are capped at 1,000.

When more results are available, the response includes **@odata.nextLink**. Use the complete URL from **@odata.nextLink** to retrieve the next page. Treat the `$skiptoken` value in that URL as an opaque string, and replay it unchanged.

The `$filter`, `$select`, `$orderby`, and `$expand` query parameters aren't supported. The **eSimProfiles** property is always included.

## Request headers

|Header|Value|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Accept|application/json.|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [deviceESimStatus](../resources/intune-esim-deviceesimstatus.md) objects in the response body.

When no devices have eSIM data, the API returns `200 OK` with an empty **value** array and **@odata.count** set to `0`. This response differs from the `404 NotFound` error returned when no tenant eSIM status data is found during retrieval.

The **lastSyncDateTime** property indicates when the eSIM data was last written or updated in the service, not necessarily when the device last contacted Intune.

### Errors

|HTTP status code|Error code|Description|
|:---|:---|:---|
|400 Bad Request|FeatureNotEnabled|eSIM status reporting isn't enabled for this account.|
|403 Forbidden|Forbidden|The caller doesn't have the required permission scope.|
|404 Not Found|NotFound|No eSIM status data was found for this tenant during data retrieval.|
|405 Method Not Allowed|MethodNotAllowed|The requested method isn't supported. Only GET is supported.|
|429 Too Many Requests|TooManyRequests|The request was throttled. Retry after the delay specified by the service.|

## Example

### Request

The following request retrieves one device per page.

<!-- {
  "blockType": "request",
  "name": "list_deviceesimstatuses"
} -->
```http
GET https://graph.microsoft.com/beta/deviceManagement/deviceESimStatuses?$top=1
```

### Response

The following response contains a Windows device with one profile. A device can have multiple profiles in **eSimProfiles**. The identifiers, activation token, server names, and continuation token are synthetic example values.

<!-- {
  "blockType": "response",
  "name": "list_deviceesimstatuses_response",
  "truncated": false,
  "@odata.type": "microsoft.graph.deviceESimStatus",
  "isCollection": true
} -->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#deviceManagement/deviceESimStatuses",
  "@odata.nextLink": "https://graph.microsoft.com/beta/deviceManagement/deviceESimStatuses?$top=1&$skiptoken=example-continuation-token",
  "value": [
    {
      "@odata.type": "#microsoft.graph.deviceESimStatus",
      "eSimProfiles": [
        {
          "@odata.type": "#microsoft.graph.eSimProfile",
          "autoEnable": true,
          "carrierSettingsVersion": null,
          "configuredBy": "admin",
          "discoveryState": "completed",
          "downloadErrorDetail": "none",
          "downloadServerName": "smdp.example.com",
          "eid": "89001234567890123456789012345678",
          "entityId": "example-profile-1",
          "errorDetail": "none",
          "iccid": "8901234567890123456",
          "imei": null,
          "isActive": true,
          "isDiscoveryServer": true,
          "isEnabled": true,
          "label": null,
          "labelId": null,
          "matchingId": "example-activation-token",
          "maximumAttempts": 3,
          "meid": null,
          "phoneNumber": null,
          "serverName": "smdp.example.com",
          "slot": null,
          "state": "installed",
          "subscriberCarrierNetwork": null,
          "windowsESimId": "example-windows-profile-1"
        }
      ],
      "id": "d1a2b3c4-5678-9abc-def0-1234567890ab",
      "lastSyncDateTime": "2026-04-20T10:30:00Z"
    }
  ]
}
```
