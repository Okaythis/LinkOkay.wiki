# Precondition
Okay application must be installed on device.

# Linking
To link service throw Okay first of all you need receive linking code from tenant-server. Information can be found [here](https://github.com/Okaythis/okay-example/wiki/Mobile-Client-Settings).

If you have linking code run next code from your app:

```swift 4 
let linkingCode = //Implement your linking code
guard let bundleName = Bundle.main.infoDictionary?["CFBundleName"] as? String else {
    return
}
if let url = URL(string: "okayLink://\(bundleName)/\(linkingCode)") {
    UIApplication.shared.open(url, options: [:])
}
```

This code will redirect you in Okay application.
To allow Okay app to return into your app implement following code to `info.plist`:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>Okay link</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>okayLink$(PRODUCT_NAME)</string>
        </array>
    </dict>
</array>
```

To know if linking was successful add following code in `AppDelegate`:
```swift 4
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    if url.scheme?.contains("okayLink") ?? false {
        let message = url.host == "true" ? "Success" : "Unsuccess"
        let alert = UIAlertController(title: "Linking", message: message, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "Ok", style: .default))
        UIApplication.shared.keyWindow?.rootViewController?.present(alert, animated: true)
    }
    return true
}
```

In repo you can find [test project](https://github.com/Okaythis/LinkOkay) with implemented linking.