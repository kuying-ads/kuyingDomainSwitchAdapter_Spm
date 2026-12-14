# Kuying Smartdigimkt CN Domain Switch Adapter

An optional iOS domain switch adapter distributed through Swift Package Manager.
The adapter package depends on the `SmartdigimktCNSDK` product from
`SmartdigimktCNSDK_SPM`, supporting SDK versions from `6.5.95`
through `999.0.0` (inclusive).

## Requirements

- iOS 10.0 or later
- Xcode 16.0 or later

## Installation

### Xcode

1. Choose **File > Add Package Dependencies...**.
2. Enter:

   ```text
   https://github.com/kuying-ads/kuyingDomainSwitchAdapter_Spm.git
   ```

3. Select the exact version `6.5.95`.
4. Add the `SmartdigimktCNDomainSwitchAdapter` product to the app target.

The package resolves `SmartdigimktCNSDK_SPM` within `"6.5.95"..."999.0.0"`
and uses its `SmartdigimktCNSDK` product as the adapter dependency.

### Package.swift

```swift
dependencies: [
    .package(
        url: "https://github.com/kuying-ads/kuyingDomainSwitchAdapter_Spm.git",
        exact: "6.5.95"
    )
]
```

Add the `SmartdigimktCNDomainSwitchAdapter` product to the application target.