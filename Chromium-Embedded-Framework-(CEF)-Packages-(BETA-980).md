# Chromium Embedded Framework (CEF) Packages

The twinBASIC Chromium Embedded Framework packages provide an embeddable Chromium-based browser control named `CefBrowser` for desktop applications.

The project aims to expose an object model similar to Microsoft’s WebView2, making it easy to create web-enabled applications in twinBASIC while remaining future-ready for additional platforms.

---

## Why use CEF instead of WebView2?

Using CEF provides several important advantages over WebView2:

- **Cross-platform ready**  
  CEF supports multiple operating systems and environments, whereas WebView2 is Windows-only.

- **Full control over the runtime stack**  
  Your application targets a specific Chromium build that is distributed alongside your software, ensuring consistent behavior across all deployments.

- **More powerful runtime integration**  
  CEF allows significantly deeper integration with the Chromium runtime. For example, it is possible to execute twinBASIC code directly inside JavaScript/renderer processes — something not possible with the locked-down WebView2 object model.

---

## Current Limitations

- Not all WebView2-compatible features have been implemented yet.
- Some equivalent events are not currently exposed.

The API surface will continue to expand over time.

---

# Supported CEF Versions

The following CEF packages are currently supported:

| Version | Supported Operating Systems | Notes |
|---|---|---|
| **v49** | Windows XP+ | Last Chromium version supporting Windows XP |
| **v109** | Windows 7+ | Last Chromium version supporting Windows 7 |
| **v145** | Windows 10+ | Recommended modern runtime |

> [!IMPORTANT]
> Older Chromium versions should generally not be used for unrestricted internet browsing due to potential security vulnerabilities.
>
> However, when used in tightly controlled environments where applications only access trusted/local/internal content, older versions are typically considered safe.

---

# Getting Started

The easiest way to begin is with the included sample project:

**Sample 1b. Chromium Embedded Framework Examples**

This sample mirrors:

**Sample 1a. WebView2 Examples**

and demonstrates equivalent browser functionality using the `CefBrowser` control.

---

## Choosing a Runtime Package

By default, the sample project uses:

**twinBASIC - Chromium Embedded Framework Package v145**

You may switch to:

- v49 (Windows XP support)
- v109 (Windows 7 support)

depending on your target environment.

---

# Downloading Runtime Files

Download the runtime ZIP file matching both:

- the CEF version you want to target
- your application bitness (Win32 or Win64)

## v49 Runtime Downloads

### Win32
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime49_win32.zip

### Win64
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime49_win64.zip

---

## v109 Runtime Downloads

### Win32
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime109_win32.zip

### Win64
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime109_win64.zip

---

## v145 Runtime Downloads

### Win32
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime145_win32.zip

### Win64
https://github.com/twinbasic/cef-runtimes/releases/download/v1.0.0/cefRuntime145_win64.zip

---

## Runtime Bitness

The runtime bitness **must match your application build target**.

Examples:

| Project Type | Runtime Required |
|---|---|
| Win32 | win32 runtime |
| Win64 | win64 runtime |

---

# Installing Runtime Files

1. Download the runtime ZIP file for your desired CEF version and architecture.
2. Extract the ZIP contents into:

```text
%LocalAppData%\twinBASIC_CEF_Runtime\
```

For example, the v145 Win64 runtime should exist at:

```text
%LocalAppData%\twinBASIC_CEF_Runtime\145_0_7632_160_Win64\
```

The folder must contain `libcef.dll` and the accompanying runtime files.

---

## Runtime Discovery

At runtime, the `CefBrowser` control automatically searches for the runtime files in the default location.

If the files cannot be found, a runtime error will occur showing the exact path being searched.

---

# Overriding the Runtime Location

To manually specify the runtime folder, set the `BrowserExecutableFolder` property during the `CefBrowser_Create` event:

```vb
Private Sub CefBrowser1_Create()

    CefBrowser1.EnvironmentOptions.BrowserExecutableFolder = _
        "D:\MyApp\CEF\145_0_7632_160_Win64"

End Sub
```

`BrowserExecutableFolder` must point to the directory containing `libcef.dll`.

---

# Notes

- CEF runtimes are distributed separately from the twinBASIC packages.
- Applications using CEF should ship the matching runtime alongside deployment packages.
- Different CEF versions may expose slightly different Chromium capabilities and web platform behavior.