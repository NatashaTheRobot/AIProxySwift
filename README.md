# About

Use this library to adopt AI APIs in your app. Swift clients for the following providers are
included.

Your initialization code determines whether requests go straight to the provider or are
protected through the [AIProxy](https://www.aiproxy.com) backend.

We only recommend making requests straight to the provider during prototyping and for BYOK
use-cases.

Requests that are protected through AIProxy have five levels of security applied to keep your API
key secure and your AI bill predictable:

- Certificate pinning
- DeviceCheck verification
- Split key encryption
- Per user rate limits
- Per IP rate limits

# Table of Contents

- [About](#about)
- [Table of Contents](#table-of-contents)
- [Getting Started](#getting-started)
- [Supported Providers](#supported-providers)
- [Installation](#installation)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Community contributions](#community-contributions)
- [Contribution style guidelines](#contribution-style-guidelines)

# Getting Started

To get started, configure the library, then copy and paste one of the examples into your project.

**Configure the library**

Call `AIProxy.configure` during app launch. In a SwiftUI app, you can add an `init` to your `MyApp.swift` file:

```swift
import AIProxy

@main
struct MyApp: App {
    init() {
        AIProxy.configure(
            logLevel: .debug,
            printRequestBodies: false,  // Flip to true for library development
            printResponseBodies: false, // Flip to true for library development
            resolveDNSOverTLS: true,
            useStableID: false,         // Please see the docstring if you'd like to enable this
        )
    }
    // ...
}
```

**Run your first request**

This example shows how to get a non-streaming chat completion from OpenAI:

```swift
import AIProxy

/* Uncomment for BYOK use cases */
// let openAIService = AIProxy.openAIDirectService(
//     unprotectedAPIKey: "your-openai-key"
// )

/* Uncomment for all other production use cases */
// let openAIService = AIProxy.openAIService(
//     partialKey: "partial-key-from-your-developer-dashboard",
//     serviceURL: "service-url-from-your-developer-dashboard"
// )

do {
    let response = try await openAIService.chatCompletionRequest(body: .init(
        model: "gpt-4o",
        messages: [.user(content: .text("hello world"))]
    ))
    print(response.choices.first?.message.content ?? "")
} catch AIProxyError.unsuccessfulRequest(let statusCode, let responseBody) {
    print("Received \(statusCode) status code with response body: \(responseBody)")
} catch {
    print("Could not create OpenAI chat completion: \(error.localizedDescription)")
}
```

# Supported Providers

This library supports the following providers:

- OpenAI
- Gemini
- Anthropic
- Stability AI
- DeepL
- Together AI
- Replicate
- ElevenLabs
- Fal
- Groq
- Perplexity
- Mistral
- EachAI
- OpenRouter
- DeepSeek
- Fireworks AI
- Brave

For a full list of examples, see [EXAMPLES.md](EXAMPLES.md).

# Installation


## How to add this package as a dependency to your Xcode project

1. From within your Xcode project, select `File > Add Package Dependencies`

   <img src="https://github.com/lzell/AIProxySwift/assets/35940/d44698a0-34e6-434b-b501-390254a14439" alt="Add package dependencies" width="420">

2. Punch `github.com/lzell/aiproxyswift` into the package URL bar, and select the 'main' branch
   as the dependency rule. Alternatively, you can choose specific releases if you'd like to have finer control of when your dependency gets updated.

   <img src="https://github.com/lzell/AIProxySwift/assets/35940/fd76b588-5e19-4d4d-9748-8db3fd64df8e" alt="Set package rule" width="720">

3. Call `AIProxy.configure` during app launch. In a SwiftUI app, you can add an `init` to your `MyApp.swift` file: 

    ```swift
    import AIProxy

    @main
    struct MyApp: App {
        init() {
            AIProxy.configure(
                logLevel: .debug,
                printRequestBodies: false,  // Flip to true for library development
                printResponseBodies: false, // Flip to true for library development
                resolveDNSOverTLS: true,
                useStableID: false,         // Please see the docstring if you'd like to enable this
            )
        }
        // ...
    }
    ```

   In a UIKit app, add `configure` to applicationDidFinishLaunching:

    ```swift
    import AIProxy

    @UIApplicationMain
    class AppDelegate: UIResponder, UIApplicationDelegate {

        var window: UIWindow?

        func application(_ application: UIApplication,
                         didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
            AIProxy.configure(
                logLevel: .debug,
                printRequestBodies: false,  // Flip to true for library development
                printResponseBodies: false, // Flip to true for library development
                resolveDNSOverTLS: true,
                useStableID: true
            )
            // ...
            return true
        }
        // ...
    }
    ```

### How to configure the package for use with AIProxy

See the [AIProxy integration video](https://www.aiproxy.com/docs/integration-guide.html).
Note that this is not required if you are shipping an app where the customers provide their own
API keys (known as BYOK for "bring your own key").

If you are shipping an app using a personal or company API key, we highly recommend setting up
AIProxy as an alternative to building, monitoring, and maintaining your own backend.


## How to update the package

- If you set the dependency rule to `main` in step 2 above, then you can ensure the package is
  up to date by right clicking on the package and selecting 'Update Package'

  <img src="https://github.com/lzell/AIProxySwift/assets/35940/aeee0ab2-362b-4995-b9ca-ff4e1dd04f47" alt="Update package version" width="720">


- If you selected a version-based rule, inspect the rule in the 'Package Dependencies' section
  of your project settings:

  <img src="https://github.com/lzell/AIProxySwift/assets/35940/ca788c4c-ac38-4d9d-bb4f-928a9487f6eb" alt="Update package rule" width="720">

  Once the rule is set to include the release version that you'd like to bring in, Xcode should
  update the package automatically. If it does not, right click on the package in the project
  tree and select 'Update Package'.


## How to contribute to the package

Your additions to AIProxySwift are welcome! I like to develop the library while working in an
app that depends on it:

1. Fork the repo
2. Clone your fork
3. Open your app in Xcode
4. Remove AIProxySwift from your app (since this is likely referencing a remote lib)
5. Go to `File > Add Package Dependencies`, and in the bottom left of that popup there is a button "Add local"
6. Tap "Add local" and then select the folder where you cloned AIProxySwift on your disk.

If you do that, then you can modify the source to AIProxySwift right from within your Xcode project for your app.
Once you're happy with your changes, open a PR here.
