This page is intended to list all new features that twinBASIC brings. They are categorized with the following sections.

* [Language Syntax](https://github.com/twinbasic/documentation/wiki/twinbasic-features#language-syntax)
* [Project Configuration](https://github.com/twinbasic/documentation/wiki/twinbasic-features#project-configuration)
* [Attributes](https://github.com/twinbasic/documentation/wiki/twinbasic-features#attributes)
* [Standard Library](https://github.com/twinbasic/documentation/wiki/twinbasic-features#standard-library)
* [GUI components](https://github.com/twinbasic/documentation/wiki/twinbasic-features#gui-components) (e.g. controls and forms)
* [Design Experience](https://github.com/twinbasic/documentation/wiki/twinbasic-features#design-experience)

# Language Syntax

* `LongPtr` data type (4 bytes on 32bit, 8 on 64bit)
* `LongLong` data type, available in both 32bit and 64bit (VBA `LongLong` is only available in 64bit Office)
* True `Decimal` data type instead of just inside a `Variant`.
* All the standard accessories for the new data types, e.g. `DefDec`/`DefLngLng`/`DefLongPtr`, `CDec`/`CLngLng`/`CLongPtr`, and `vbDecimal`/`vbLongLong`/`vbLongPtr` constants for type checking.
* Define interfaces and coclasses in language
* Implements allowed on inherited interfaces-- e.g. you can just implement `IShellFolder2`, and provide all the methods for `IShellFolder`, and tB will automatically respond to `IUnknown::QueryInterface` for `IShellFolder` *and* `IShellFolder2`.
* If you have an interface multiple others extend from, you can write multiple implementations, or specify one implementation for all. For example: 

```
IOleWindow_GetWindow() As LongPtr _
  Implements IOleWindow.GetWindow, IShellBrowser.GetWindow, IShellView2.GetWindow
```

* `Implements` allowed on interfaces with 'As Any' parameters-- you can substitute `LongPtr`.
* `Implements Via` to extend classes.
* `vbNullPtr` allows passing null pointers to UDT members of APIs/interfaces. In VBx you'd have to declare them `As Any` and then pass `ByVal 0` at call sites.
* Short-circuit conditional operators `OrElse` and `AndAlso`.
* Bitshift operators << and >>
* New assignment operators: += -= /= *= ^= &= <<= >>=
* Thread safety/multithreading support-- no native language syntax yet (planned), but you can call `CreateThread` directly with no hacks.
* `AddressOf` can be used on class/form/usercontrol members, including from outside the class by specifying the instance. Also, no need for `FARPROC`-type functions, you can use it like `Ptr = AddressOf Func`.
* Overloading, both with type of argument and number of arguments.
* Generics.
* `DeclareWide` to disable Unicode-ANSI conversion on API declares.
* `CDecl` support for API calls (though The trick has a patch for VB6 that adds this).
* `Continue For`, `Continue While`, `Continue Do`, `Exit While`.
* `Return` syntax for functions.
* `Err.LastHResult` and `Err.ReturnHResult` to get/set COM interface hresults.
* Parameterized class constructors.
* `Private`/`Public` modifiers for modules and classes
* Removal of limits on line continuations, procedure size, etc.
* `Handles` and `Implements` procedure syntax so you can use different names if you wish, for instance instead of `Form_Load` you can have `Sub AppStart() Handles Form.Load`.
* IsNot operator.
* `CurrentComponentName`, `CurrentProcedureName`, `CurrentProjectName`, `CurrentSourceFile` and `CurrentComponentCLSID` variables; easily make boilerplate code like error handlers.
* Inline initialization of variables. For example, `Dim x As Long = 1`.
* Can have module-level declares in between Subs/Functions instead of needing to all be above them. While often bad coding practice this is good for a very simple 1-line macros directly related to declares.

# Project Configuration

* Built in support for making kernel-mode drivers.
* Built in support for overriding entry point.
* Option to put all API declares in the import table rather than runtime calls like VB6 (VB6 puts TLB-declared APIs in the import table; tB replicates this too but further provides an option for in-project declares).
* Built in support to mark projects DEP-aware and `LARGEADDRESSAWARE`.
* Register ActiveX builds to `HKEY_LOCAL_MACHINE` or `HKEY_CURRENT_USER` option.
* Customize COM initialization call used by hidden entry point with the following options: `CoInitialize STA`, `CoInitializeEx MTA`, `OleInitialize STA`.
* Built-in ability to make a console project rather than a GUI project with default `Console` class for reading/writing console IO and provided debug console.

# Attributes

Attributes has two major functions; it can act as instructions to compiler to influence how code is generated or to annotate an element. In VBx, attributes are present but are not exposed via the code pane and uses cryptic syntax that is hard to use via the source file. tB will support the `Attribute` for backward compatibility but exposes attributes using bracket syntax above the element.

* Ability to define custom packing for UDTs with `[ PackingAlignment(n) ]` attribute.
* `[ Description("text") ]` attribute for APIs, UDTs , and Consts that are shown in popups when you hover over uses of them and in VBx object browser.
* Built in support for making standard DLLs with simple `[ DllExport ]` attribute.
* `[ RunAfterBuild ]` attribute-- you can specify a function that runs after your exe is built (there's `App.LastBuildPath` to know where it is if you're e.g. signing the exe).
* Per-procedure `[ IntegerOverflowChecks(False) ]`, `[ FloatingPointErrorChecks(False) ]` and `[ ArrayBoundsChecks(False) ]` attributes to disable those checks on performance-critical routines while leaving them generally in place.
* Constant function folding. You can specify a `[ ConstantFoldable ]` attribute for functions where when called with non-variable input, will be computed at compile time, rather than runtime. For example, a function to converted string literals to ANSI. The result would never change, so the resulting ANSI string is stored, rather than recomputing every run.
* `[ Unimplemented ]` attribute for methods allows showing a compiler warning about it being unimplemented wherever it's called. You can upgrade it to error too.
* `[ SetDllDirectory (True/False) ]` attribute to allow an explicitly loaded DLL to load it's own dependencies from it's load path. Also has the effect of allowing searching the app path for the DLLs in the base app's declare statements. It can be used per-declare or within a module.
* Support for block and inline comments with `/* */` syntax. For example, `Sub Foo(bar As Long /* out */)`
* `[ TypeHint() ]` attribute allows populating Intellisense with an enum for types other than `Long`.
* `[ CompileIf(condition)]` method attribute for more advanced control over conditional compilation.

# Standard Library

* Internal functions like `MsgBox` now support Unicode.

# GUI components 

* Support for modern image formats
* Transparency on forms
* All tB-implemented controls support Unicode
* tB-implemented controls all support x64 and are DPI dpi aware. Currently available: CommandButton, TextBox, ComboBox, CheckBox, OptionButton, Label, Frame, PictureBox, Line, Shape, VScrollBar, HScrollBar, Timer, DriveListBox, DirListBox, FileListBox, Image, TreeView, ProgressBar, DTPicker, MonthView, Slider, and UpDown. 
* The Microsoft-provided OCXs for others will work but the x64 version of `MSComCtl.ocx` doesn't come with Windows and isn't legally redistributable but if you have Office 64bit, it works in tB.
* `DpiScaleX`/`DpiScaleY` properties for `Form`.
* Form `.MinWidth`, `.MinHeight`, `.MaxWidth`, and `.MaxHeight` properties.
* Control anchors-- control x/y/cx/cy can made relative, so they're automatically moved/resized with the Form.
* `Form.Opacity` property for alpha blending.
* `Form.TopMost` property.
* `TextBox.NumbersOnly` property.
* `PictureDpiScaling` property for forms, usercontrols and pictureboxes.

# Design Experience

* Detects stale/dangling pointers for strings, replacing them with warning symbols
* Warnings for likely-incorrect hex literals `&H8000`-`&HFFFF` and `&H80000000`-`&HFFFFFFFF`. These almost always should be e.g. &H8000& to avoid being interpreted as a negative Integer.
* Compiler warnings for common bad practices or likely oversights, with ability to set them to ignore or turn them into an error both project-wide and per-procedure with `[ IgnoreWarnings(TB___)]`, `[ EnforceWarnings(TB____) ]`, and `[ EnforceErrors(TB____) ]` attributes.
* CodeLens allows running Subs in modules with no arguments right from the editor without starting the full program.
* IDE features long desired that VB6 lacks: Code folding (with ability to define Regions that can also be folded via `#Region` ... `#End Region`), sticky scroll, multiple modules/classes per file, Unicode support in editor/properties, info on hover, advanced info option for hover shows `Len`/`LenB`/alignment for UDTs and offsets for UDTs and interface methods, and the full inheritance chain for interfaces. Also History panel, parenthesis/bracket color matching, minimap, and Variables panel that dumps the values of ones in use by that procedure on break, controls with Visible=False are faded, Outline panel with control over what's outlined. Type library viewer shows the entire source in tB language syntax.
* Online package server for code packages that can contain any type of tB code-- modules, classes, etc. (They can be used offline too. Note: Ability to publish not yet added to IDE but still available via old VSCode plugin).
