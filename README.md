# Microsoft Intune App SDK for iOS (Stage 3) – Swift Integration Guide

This guide provides a practical, code-focused walkthrough to integrate the Microsoft Intune App SDK (Stage 3) into a Swift iOS application targeting iOS 15+. It consolidates the official documentation into an actionable sequence with production-ready Swift examples.

---
## 1. Overview
Integrate the Intune App SDK to enable Mobile Application Management (MAM) features like app protection policies, selective wipe, encryption, identity isolation, and conditional access. Stage 3 focuses on wiring the SDK into your build, configuring identity, and handling enrollment lifecycle.

---
## 2. Prerequisites
- macOS with Xcode 15.0+
- iOS Deployment Target: 15.0 or later
- Microsoft Entra (Azure AD) application registration (Client ID + Redirect URI)
- Download the SDK from: https://github.com/msintuneappsdk/ms-intune-app-sdk-ios
- Accept the License Terms (retain a copy)
- Decide: dynamic (`IntuneMAMSwift.xcframework`) vs static (`IntuneMAMStatic.xcframework`) framework

---
## 3. Add Intune Frameworks
1. Drag into Xcode (Project > Target > General > Frameworks, Libraries & Embedded Content):
   - `IntuneMAMSwift.xcframework` (or `IntuneMAMStatic.xcframework`)
   - `IntuneMAMSwiftStub.xcframework` (required)
2. App target: set both to **Embed & Sign**.
3. Extension targets: set to **Do Not Embed**.
4. (Optional) File Provider non-UI extension: use `libIntuneMAMSwiftFileProvider.xcframework` (lighter footprint).

### Required Apple Frameworks / Libraries
Add if not already present:
```
MessageUI.framework
Security.framework
CoreServices.framework
SystemConfiguration.framework
libsqlite3.tbd
libc++.tbd
ImageIO.framework
LocalAuthentication.framework
AudioToolbox.framework
QuartzCore.framework
WebKit.framework
MetricKit.framework
```

---
## 4. Build Settings
Set these in the app + extensions:
- Strip Swift Symbols (STRIP_SWIFT_SYMBOLS) = `No`
- Enable Bitcode (ENABLE_BITCODE) = `No`

---
## 5. Enable Keychain Sharing
1. In each target: Capabilities > Keychain Sharing = ON
2. Ensure provisioning profile includes a wildcard access group (e.g. `TEAMID.*`).
3. Add access groups:
   - `$(AppIdentifierPrefix)com.microsoft.intune.mam`
   - `$(AppIdentifierPrefix)com.microsoft.adalcache` (or your custom MSAL cache group)
   - Your app bundle ID first if none existed before.

### Sample `*.entitlements`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>keychain-access-groups</key>
	<array>
		<string>$(AppIdentifierPrefix)com.yourcompany.yourapp</string>
		<string>$(AppIdentifierPrefix)com.microsoft.intune.mam</string>
		<string>$(AppIdentifierPrefix)com.microsoft.adalcache</string>
	</array>
</dict>
</plist>
```

---
## 6. Info.plist Configuration
Create or extend the `IntuneMAMSettings` dictionary.

### Minimum Example `IntuneMAMSettings`
```xml
<key>IntuneMAMSettings</key>
<dict>
	<key>ADALClientId</key>
	<string>YOUR-CLIENT-ID-GUID</string>
	<key>ADALRedirectUri</key>
	<string>yourappscheme://auth</string>
	<!-- OR use ADALRedirectScheme instead -->
	<key>MultiIdentity</key>
	<true/>
	<key>AutoEnrollOnLaunch</key>
	<true/>
	<key>MAMPolicyRequired</key>
	<false/>
	<key>VerboseLoggingEnabled</key>
	<true/>
</dict>
```

### Optional Common Keys
| Key | Purpose |
|-----|---------|
| `ADALAuthority` | Use for single-tenant (e.g. https://login.microsoftonline.com/<tenantId>) |
| `ADALRedirectScheme` | If redirect is scheme-based (`scheme://bundleId`) |
| `ADALCacheKeychainGroupOverride` | Custom MSAL cache sharing |
| `SplashIconFile` | Custom Intune splash icon |
| `BackgroundColor` / `ForegroundColor` / `AccentColor` | UI branding |
| `SupportsDarkMode` | Honor system dark mode |
| `AppGroupIdentifiers` | Required if using App Groups |
| `ContainingAppBundleId` | Required in extensions |
| `MaxFileProtectionLevel` | Limit file protection level |

### URL Schemes (LSApplicationQueriesSchemes)
Add any schemes you call via `canOpenURL:` plus their `-intunemam` variants, plus required Intune / security partner schemes.

Example snippet:
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
	<string>msauth</string>
	<string>msauth-intunemam</string>
	<string>http-intunemam</string>
	<string>https-intunemam</string>
	<string>microsoft-edge-http-intunemam</string>
	<string>microsoft-edge-https-intunemam</string>
	<string>smart-ns</string>
	<string>intunemam-mtd</string>
</array>
```

### Face ID Usage
If enabling biometric app access policy:
```xml
<key>NSFaceIDUsageDescription</key>
<string>Used to unlock secure organizational data.</string>
```

### SwiftUI Scene (if applicable)
```xml
<key>UIApplicationSceneManifest</key>
<dict>
	<key>UISceneConfigurations</key>
	<dict>
		<key>UIWindowSceneSessionRoleApplication</key>
		<array>
			<dict>
				<key>UISceneConfigurationName</key>
				<string>Default Configuration</string>
				<key>UISceneDelegateClassName</key>
				<string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
			</dict>
		</array>
	</dict>
</dict>
```

---
## 7. Run IntuneMAMConfigurator Tool
Use after any Info.plist or entitlement changes (idempotent):
```
IntuneMAMConfigurator -i /path/to/Info.plist -e /path/to/App.entitlements
```
Add `-o` to write to a new file. Always re-run when updating the SDK.

---
## 8. Swift Integration Code
Below are structured, reusable components.

### 8.1 MSAL Authentication Wrapper (Example)
```swift
import Foundation
import MSAL

final class AuthService {
    static let shared = AuthService()
    private init() {}

    private let clientId = "YOUR-CLIENT-ID-GUID"
    private let redirectUri = URL(string: "yourappscheme://auth")!
    private let authorityUrl = URL(string: "https://login.microsoftonline.com/common")!

    private var application: MSALPublicClientApplication { // Handle errors in production
        let authority = try! MSALAuthority(url: authorityUrl)
        let config = MSALPublicClientApplicationConfig(clientId: clientId, redirectUri: redirectUri.absoluteString, authority: authority)
        return try! MSALPublicClientApplication(configuration: config)
    }

    func signIn(presentationAnchor: ASPresentationAnchor, completion: @escaping (Result<MSALResult, Error>) -> Void) {
        let params = MSALInteractiveTokenParameters(scopes: ["User.Read"], webviewParameters: MSALWebviewParameters(authPresentationViewController: UIViewController()))
        params.promptType = .selectAccount
        application.acquireToken(with: params) { result, error in
            if let error = error { completion(.failure(error)); return }
            guard let result = result else { completion(.failure(NSError(domain: "Auth", code: -1, userInfo: [NSLocalizedDescriptionKey: "No result"]))); return }
            completion(.success(result))
        }
    }
}
```

### 8.2 Intune Enrollment Service
```swift
import IntuneMAMSwift

final class IntuneEnrollmentService: NSObject {
    static let shared = IntuneEnrollmentService()
    private override init() { super.init() }

    func enroll(from msalResult: MSALResult) {
        // Use tenantProfile.identifier as accountId
        guard let accountId = msalResult.tenantProfile?.identifier else {
            print("[Intune] Missing tenantProfile.identifier")
            return
        }
        IntuneMAMEnrollmentManager.instance().registerAndEnrollAccountId(accountId)
    }

    func loginAndEnroll(upn: String?) {
        IntuneMAMEnrollmentManager.instance().loginAndEnrollAccount(upn)
    }

    func deregister(accountId: String, wipe: Bool) {
        IntuneMAMEnrollmentManager.instance().deRegisterAndUnenrollAccountId(accountId, withWipe: wipe)
    }
}
```

### 8.3 Enrollment Delegate
```swift
final class IntuneEnrollmentDelegate: NSObject, IntuneMAMEnrollmentDelegate {
    static let shared = IntuneEnrollmentDelegate()

    func enrollmentRequest(with status: IntuneMAMEnrollmentStatus!) {
        log(status, label: "Enroll")
    }

    func policyRequest(with status: IntuneMAMEnrollmentStatus!) {
        log(status, label: "Policy")
    }

    func unenrollRequest(with status: IntuneMAMEnrollmentStatus!) {
        log(status, label: "Unenroll")
    }

    private func log(_ status: IntuneMAMEnrollmentStatus!, label: String) {
        guard let status = status else { return }
        print("[Intune][\(label)] acctId=\(status.accountId ?? "nil") identity=\(status.identity ?? "nil") code=\(status.statusCode) error=\(status.errorString ?? "-")")
    }
}
```
Register the delegate early (e.g. in `AppDelegate.application(_:didFinishLaunchingWithOptions:)`).

### 8.4 Policy Restart Delegate
```swift
final class IntunePolicyDelegateImpl: NSObject, IntuneMAMPolicyDelegate {
    func restartApplication() -> Bool {
        // Return false to let SDK auto-handle (shows restart dialog & relaunch)
        // Return true if you implement a custom restart UX.
        return false
    }
}
```
Assign via:
```swift
IntuneMAMPolicyManager.instance().policyDelegate = IntunePolicyDelegateImpl()
IntuneMAMEnrollmentManager.instance().delegate = IntuneEnrollmentDelegate.shared
```

### 8.5 AppDelegate Setup
```swift
import UIKit
import IntuneMAMSwift

@main
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        IntuneMAMEnrollmentManager.instance().delegate = IntuneEnrollmentDelegate.shared
        IntuneMAMPolicyManager.instance().policyDelegate = IntunePolicyDelegateImpl()
        return true
    }
}
```

### 8.6 Sign-In + Enrollment Flow (UI Example)
```swift
class LoginViewModel: ObservableObject {
    @Published var status: String = ""

    func signInAndEnroll(anchor: ASPresentationAnchor) {
        AuthService.shared.signIn(presentationAnchor: anchor) { result in
            DispatchQueue.main.async {
                switch result {
                case .success(let msalResult):
                    self.status = "Signed in"
                    IntuneEnrollmentService.shared.enroll(from: msalResult)
                case .failure(let error):
                    self.status = "Auth failed: \(error.localizedDescription)"
                }
            }
        }
    }
}
```

### 8.7 Deregister on Logout
```swift
func logout(accountId: String) {
    IntuneEnrollmentService.shared.deregister(accountId: accountId, wipe: true) // wipe true -> selective wipe
    // Then clear MSAL caches & app session AFTER this call
}
```

### 8.8 Checking URL Policy (When LSApplicationQueriesSchemes Is Full)
```swift
func canOpenManagedURL(_ url: URL) -> Bool {
    guard let policy = IntuneMAMPolicyManager.instance().policy(forAccountId: "") else { return false }
    if policy.isURLAllowed(url, isKnownManagedAppScheme: true) {
        return UIApplication.shared.canOpenURL(url)
    }
    return false
}
```

### 8.9 Multi‑Identity Considerations
- Set `MultiIdentity = true` in `IntuneMAMSettings`.
- Track mapping: UPN -> objectId (use enrollment callbacks).
- Use `IntuneMAMPolicyManager.instance().setCurrentThreadAccountId(_:forScope:)` when performing identity-specific operations.

Example:
```swift
func performManagedOperation(accountId: String, block: () -> Void) {
    IntuneMAMPolicyManager.instance().setCurrentThreadAccountId(accountId, forScope: block)
}
```

---
## 9. Optional Automatic Enrollment at Launch
If you want blocking behavior:
```xml
<key>IntuneMAMSettings</key>
<dict>
	<key>AutoEnrollOnLaunch</key><true/>
	<key>MAMPolicyRequired</key><true/>
</dict>
```
Warning: Apps with `MAMPolicyRequired = true` cannot be submitted to the public App Store.

---
## 10. Logging & Diagnostics
- Enable verbose logging: `VerboseLoggingEnabled = true` in `IntuneMAMSettings`.
- Collect device logs (Console.app) filtered by `Intune`.
- Implement enrollment delegate to surface `status.errorString`.
- Add custom scrubbing: `ValuesToScrubFromLogging` array for sensitive values.

---
## 11. Testing Checklist (Exit Criteria)
1. Build succeeds with frameworks linked.
2. Launch app with an unmanaged (not targeted) user: normal behavior.
3. Sign in with targeted user: enrollment triggers; restart prompt appears.
4. After restart: PIN creation (if policy requires), managed state enforced.
5. Perform logout: `deRegisterAndUnenrollAccountId` called before token purge.
6. Re-login: policy still applied without issues.
7. (If multi-identity) Add second managed identity and validate isolation.
8. Validate FaceID prompt if enabled in policy.
9. Confirm canOpenURL logic for removed `-intunemam` schemes using policy API.
10. Trigger selective wipe (wipe = true) and verify managed data removed.

---
## 12. Troubleshooting
| Symptom | Cause | Fix |
|---------|-------|-----|
| App never prompts restart | Missing `UISceneConfigurations` in SwiftUI | Add scene manifest block |
| Enrollment status code indicates failure | Missing/incorrect redirect URI | Match MSAL config + Info.plist |
| Keychain errors | Access groups not prefixed with `$(AppIdentifierPrefix)` | Fix entitlements entries |
| Policies not applied | Delegate not registered early enough | Set delegates in `didFinishLaunching` |
| Crash on launch in extension | Embedded dynamic framework incorrectly | Use **Do Not Embed** for extensions |
| URL queries blocked | Missing `-intunemam` schemes | Add to LSApplicationQueriesSchemes or use policy API |

---
## 13. Clean Deregistration Flow Sequence
1. Call `deRegisterAndUnenrollAccountId(_:withWipe:)`
2. Wait for completion (synchronous blocking for token fetch)
3. Remove MSAL account / clear tokens
4. Clear app cached corporate data (if you passed wipe = false)
5. Navigate to logged-out UI

---
## 14. Security Considerations
- Avoid enabling `SafariViewControllerBlockedOverride` unless required—possible data leakage.
- Prefer dynamic framework if you have multiple extensions (reduces size).
- Use least-permissive `MaxFileProtectionLevel` consistent with functionality.

---
## 15. Updating the SDK
- Periodically pull latest release from GitHub.
- Replace xcframeworks.
- Re-run IntuneMAMConfigurator.
- Re-test enrollment + policy scenarios.

---
## 16. Next Stage
Proceed to Stage 4 (App participation features) after validating all test cases.

---
## 17. Reference APIs (Quick View)
```swift
IntuneMAMEnrollmentManager.instance().registerAndEnrollAccountId(_ accountId: String)
IntuneMAMEnrollmentManager.instance().loginAndEnrollAccount(_ upn: String?)
IntuneMAMEnrollmentManager.instance().deRegisterAndUnenrollAccountId(_ accountId: String, withWipe: Bool)
IntuneMAMEnrollmentManager.instance().enrolledAccountId() // Current managed account OID
IntuneMAMPolicyManager.instance().policy(forAccountId: String) -> IntuneMAMPolicy?
IntuneMAMPolicyManager.instance().setCurrentThreadAccountId(_ accountId: String, forScope: () -> Void)
```

---
## 18. Disclaimer
This document summarizes official Microsoft documentation (Stage 3 integration) and adds opinionated Swift structure. Always consult the official docs for authoritative updates.

---
**End of Guide**
