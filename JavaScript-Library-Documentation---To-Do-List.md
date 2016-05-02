Things to document:
* Structure of `resourceAccessData`, including possible enum values. This is based on `ResourceAccessDataDTO`.
  * Note: Do not document the following properties, which are being deprecated:
    * `resourceAccessData.AccessAction`
    * `resourceAccessData.PaywallDisplayStyle`
* Structure of `userData`, which is based on `UserDTO`.
* Strcuture of `heightData`.
* Examples:
  * Custom embedded confirmation: overriding `embeddedConfirmation.open` and `embeddedConfirmation.close`
  * Custom embedded ad blocker warning confirmation (when `NoCostAdBlockerAction`=`ShowWarning`): overriding `embeddedAdBlockerDetection.openWarning` and `embeddedAdBlockerDetection.closeWarning`
  * Custom embedded ad blocker dialog (when `NoCostAdBlockerAction`=`RequireDisable` or a resource is ad-supported): overriding `embeddedAdBlockerDetection.openDialog` and `embeddedAdBlockerDetection.closeDialog`
