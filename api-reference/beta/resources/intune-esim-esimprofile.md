---
title: "eSimProfile resource type"
description: "Represents an eSIM profile reported for a Microsoft Intune managed device, including profile state and platform-specific details."
author: "ab-starr"
ms.localizationpriority: medium
ms.subservice: "intune"
doc_type: resourcePageType
ms.date: 12/09/2026
---

# eSimProfile resource type

Namespace: microsoft.graph

> **Important:** Microsoft supports Intune /beta APIs, but they are subject to more frequent change. Microsoft recommends using version v1.0 when possible. Check an API's availability in version v1.0 using the Version selector.

> **Note:** The Microsoft Graph API for Intune requires an [active Intune license](https://go.microsoft.com/fwlink/?linkid=839381) for the tenant.


Represents an embedded SIM (eSIM) profile reported for a Microsoft Intune managed device.

This complex type is returned in the **eSimProfiles** property of [deviceESimStatus](../resources/intune-esim-deviceesimstatus.md). It isn't independently addressable.

All calls that return these profiles require the Intune role-based access control (RBAC) permission `managedDevices/Read` (`Microsoft.Intune/ManagedDevices/Read`), in addition to the Microsoft Graph permission scopes described in the [list operation](../api/intune-esim-deviceesimstatus-list.md#permissions).

## Properties

All properties are optional and read-only. Availability depends on the device platform. String and Int32 properties return `null` when not reported. Boolean properties are non-nullable and default to `false`.

<!-- Draft review: Confirm unreported state and errorDetail behavior before publication. The source property rows specify null, but its platform note specifies unknown/none sentinel values. No default is asserted here for these two properties. -->

|Property|Type|Description|
|:---|:---|:---|
|autoEnable|Boolean|Indicates whether a discovered profile is automatically enabled after installation. Windows only.|
|carrierSettingsVersion|String|The version of the carrier settings. Available on Apple devices running iOS 12 or later.|
|configuredBy|String|Indicates whether a user or an administrator configured the profile.|
|discoveryState|eSimDiscoveryState|The state of the discovery operation for the download server. Windows only. Returns `unknown` when not reported. The possible values are: `unknown`, `requested`, `executing`, `completed`, `failed`, `unknownFutureValue`. The `unknownFutureValue` member is an evolvable enumeration sentinel value. Don't use.|
|downloadErrorDetail|eSimProfileErrorDetail|The reported error for the profile download and installation procedure on the download server. Windows only. Returns `none` when not reported. The possible values are: `none`, `cardGeneralFailure`, `confirmationCodeIncorrect`, `confirmationCodeMissing`, `confirmationCodeMaxRetriesExceeded`, `forbiddenByPolicy`, `invalidMatchingId`, `noEligibleProfileForThisDevice`, `notEnoughSpaceOnCard`, `operationAborted`, `profileEidMismatch`, `profileNotAvailableForNewBinding`, `profileNotReleasedByOperator`, `remoteServerGeneralFailure`, `remoteServerUnreachable`, `timeoutWaitingForUserConsent`, `operationProhibitedByProfileClass`, `provisioningProfileNotPresent`, `noCorrespondingRequest`, `timeoutWaitingForResponse`, `iccidAlreadyExists`, `profileProcessingError`, `remoteServerNotTrusted`, `profileDownloadMaxRetriesExceeded`, `winhttpNameNotResolved`, `winhttpOperationCancelled`, `statusUnspecified`, `inProgress`, `pendingUserAction`, `errorSetupInProgress`, `errorUserDenied`, `internalError`, `errorIccIdNotFound`, `errorMultipleActiveEsimsNoAvailableSlot`, `unknownFutureValue`. The `unknownFutureValue` member is an evolvable enumeration sentinel value. Don't use.|
|downloadServerName|String|The name of the Subscription Manager Data Preparation+ (SM-DP+) server or discovery server used to download profiles. Windows only.|
|eid|String|The embedded universal integrated circuit card (eUICC) identifier (EID) of the device.|
|entityId|String|The composite inventory identifier for this profile instance.|
|errorDetail|eSimProfileErrorDetail|The reported error for the profile download and installation procedure. The possible values are: `none`, `cardGeneralFailure`, `confirmationCodeIncorrect`, `confirmationCodeMissing`, `confirmationCodeMaxRetriesExceeded`, `forbiddenByPolicy`, `invalidMatchingId`, `noEligibleProfileForThisDevice`, `notEnoughSpaceOnCard`, `operationAborted`, `profileEidMismatch`, `profileNotAvailableForNewBinding`, `profileNotReleasedByOperator`, `remoteServerGeneralFailure`, `remoteServerUnreachable`, `timeoutWaitingForUserConsent`, `operationProhibitedByProfileClass`, `provisioningProfileNotPresent`, `noCorrespondingRequest`, `timeoutWaitingForResponse`, `iccidAlreadyExists`, `profileProcessingError`, `remoteServerNotTrusted`, `profileDownloadMaxRetriesExceeded`, `winhttpNameNotResolved`, `winhttpOperationCancelled`, `statusUnspecified`, `inProgress`, `pendingUserAction`, `errorSetupInProgress`, `errorUserDenied`, `internalError`, `errorIccIdNotFound`, `errorMultipleActiveEsimsNoAvailableSlot`, `unknownFutureValue`. The members from `none` through `winhttpOperationCancelled` correspond to Windows local profile assistant (LPA) error codes. The members from `statusUnspecified` through `errorMultipleActiveEsimsNoAvailableSlot` correspond to Android operation status codes. The `statusUnspecified` value isn't used. The `unknownFutureValue` member is an evolvable enumeration sentinel value. Don't use.|
|iccid|String|The integrated circuit card identifier (ICCID) of the profile, as an 18- to 20-digit numeric string.|
|imei|String|The International Mobile Equipment Identity (IMEI) number of the device. Available on Apple devices running iOS 12 or later.|
|isActive|Boolean|Indicates whether the eUICC is physically present and active on the device. This property doesn't indicate whether the profile is enabled; use **isEnabled** for that status.|
|isDiscoveryServer|Boolean|Indicates whether the server is a discovery server rather than a bulk-download server. Windows only.|
|isEnabled|Boolean|Indicates whether the profile is enabled.|
|label|String|The label of the subscription. Available on Apple devices running iOS 12 or later.|
|labelId|String|The unique identifier of the subscription. Available on Apple devices running iOS 12 or later.|
|matchingId|String|The activation code token used to download the profile.|
|maximumAttempts|Int32|The maximum number of profile download attempts. Windows only.|
|meid|String|The Mobile Equipment Identifier (MEID) number of the device. Available on Apple devices running iOS 12 or later.|
|phoneNumber|String|The phone number, including the country code and without punctuation. Available on Apple devices running iOS 12 or later.|
|serverName|String|The fully qualified domain name of the SM-DP+ server.|
|slot|String|The description of the SIM slot for the subscription. Available on Apple devices running iOS 12 or later.|
|state|eSimProfileState|The reported state of the profile. The possible values are: `unknown`, `installing`, `installed`, `deleting`, `error`, `unknownFutureValue`. The `unknown` value indicates that the state isn't set. The `installed` value indicates that the profile is installed and ready. The `unknownFutureValue` member is an evolvable enumeration sentinel value. Don't use.|
|subscriberCarrierNetwork|String|The name of the home carrier network. Available on Apple devices running iOS 16 or later.|
|windowsESimId|String|The Windows eSIM identifier used as part of the composite inventory identifier.|

## Relationships

None.

## JSON representation

The following JSON representation shows the complex type.

<!-- {
  "blockType": "resource",
  "optionalProperties": [
    "autoEnable",
    "carrierSettingsVersion",
    "configuredBy",
    "discoveryState",
    "downloadErrorDetail",
    "downloadServerName",
    "eid",
    "entityId",
    "errorDetail",
    "iccid",
    "imei",
    "isActive",
    "isDiscoveryServer",
    "isEnabled",
    "label",
    "labelId",
    "matchingId",
    "maximumAttempts",
    "meid",
    "phoneNumber",
    "serverName",
    "slot",
    "state",
    "subscriberCarrierNetwork",
    "windowsESimId"
  ],
  "@odata.type": "microsoft.graph.eSimProfile"
} -->
```json
{
  "@odata.type": "#microsoft.graph.eSimProfile",
  "autoEnable": "Boolean",
  "carrierSettingsVersion": "String",
  "configuredBy": "String",
  "discoveryState": "String",
  "downloadErrorDetail": "String",
  "downloadServerName": "String",
  "eid": "String",
  "entityId": "String",
  "errorDetail": "String",
  "iccid": "String",
  "imei": "String",
  "isActive": "Boolean",
  "isDiscoveryServer": "Boolean",
  "isEnabled": "Boolean",
  "label": "String",
  "labelId": "String",
  "matchingId": "String",
  "maximumAttempts": "Int32",
  "meid": "String",
  "phoneNumber": "String",
  "serverName": "String",
  "slot": "String",
  "state": "String",
  "subscriberCarrierNetwork": "String",
  "windowsESimId": "String"
}
```
