# Things to document #

## JSON Objects ##
* Structure of `resourceAccessData`, including possible enum values. This is based on `ResourceAccessDataDTO`.
  * Note: Do not document the following properties, which are being deprecated:
    * `resourceAccessData.AccessAction`
    * `resourceAccessData.PaywallDisplayStyle`
* Structure of `userData`, which is based on `UserDTO`.
* Strcuture of `heightData`.

## Examples ##
* Custom embedded elements
  * Custom embedded confirmation: overriding `embeddedConfirmation.open` and `embeddedConfirmation.close`
  * Custom embedded ad blocker warning confirmation (when `NoCostAdBlockerAction`=`ShowWarning`): overriding `embeddedAdBlockerDetection.openWarning` and `embeddedAdBlockerDetection.closeWarning`
  * Custom embedded ad blocker dialog (when `NoCostAdBlockerAction`=`RequireDisable` or a resource is ad-supported): overriding `embeddedAdBlockerDetection.openDialog` and `embeddedAdBlockerDetection.closeDialog`
* Setting resourceKey based on a URL parameter, like a unique ID
* Setting the resourceKey and resourceURL based on the URL, but removing some parameters (like paging or search parameters)
* Loading page content via AJAX in onAccessGranted (like in the `DynamicServerSideAccessControl` example on the test merchant app)
* Resizing a custom modal implementation (based on the current example, but also overriding `modalFrame.updateHeight`)
* Providing custom text in `getAccessMessage` (including an expiration date, for instance)
