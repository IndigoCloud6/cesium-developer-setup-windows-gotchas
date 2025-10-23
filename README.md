# Windows 开发设置 - 注意事项 {#developer-setup-windows-gotchas}

为 Unreal 编译 Cesium 需要确保基于 vcpkg 的第三方依赖、cesium-native 代码以及 Cesium for Unreal 代码本身使用相同的（或兼容的）MSVC 编译器版本。这一点非常难实现！本指南希望能帮助您做到这一点。

在继续之前，需要了解一些重要事实：

1. “Visual Studio 2022” 不是一个编译器版本。它是一个 IDE 品牌名称，可能隐含多个编译器版本。
2. Visual Studio 2022 的更新通常会带来 MSVC 编译器的全新版本。对于 Visual Studio 2022，MSVC 编译器的版本号类似于 14.x。有时编译器版本被称为“工具链”版本。
3. Microsoft _允许_ 我们链接使用不同 MSVC 编译器版本构建的 .lib 文件。但是，用于 _链接_ 的编译器版本必须与构建任何 .lib（或其包含的任何对象文件）的 _最新_ 编译器相同或更新。
4. 您可以同时安装任意数量的工具链版本。转到“添加/删除程序”并修改“Visual Studio Professional 2022”。然后点击“单个组件”选项卡，向下滚动到“编译器、构建工具和运行时”。选中您想要安装的“MSVC v143 - VS2022 C++ x64/x86 构建工具”版本的复选框。

## Cesium for Unreal

Cesium for Unreal 插件代码包含并链接了大量的 Unreal Engine 代码。它是由 Unreal Build Tool 构建的，即使您是从 Visual Studio 中编译。

Epic 用于构建 Unreal Engine 发布版本的 MSVC 编译器版本可以在该版本的发布说明中找到。例如，[Unreal Engine 5.4 的发布说明](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5.4-release-notes?application_version=5.4)包含以下信息：

> * 构建农场编译针对的 IDE 版本
>   * Visual Studio: Visual Studio 2022 17.8 14.38.33130 工具链和 Windows 10 SDK (10.0.18362.0)

为了最大兼容性，Cesium for Unreal 的发布版本应该使用 _精确_ 这个版本 v14.38.33130 进行构建，这是我们在 CI 上所做的。

但是，在进行自己的开发编译时，您可以使用这个版本或任何兼容的更新版本。通常，更新编译器工作良好，但并非总是如此。v14.42 编译器（及更高版本）的更改意味着某些 Unreal Engine 5.4 头文件无法使用它进行编译。因此，在开发系统上，我们通常使用 v14.38 工具链，因为这个版本适用于所有当前支持的 Unreal Engine 版本：5.4、5.5 和 5.6。按照顶部部分的说明从“添加/删除程序”中安装它。

Unreal Build Tool 将使用您安装的最新编译器版本。因此，即使安装了 v14.38，Cesium for Unreal 很可能仍会尝试使用较新版本如 v14.44 进行编译，并失败。您可以卸载所有更新版本，但如果您需要更新编译器用于其他项目，这将是一个巨大的麻烦。

解决方案是明确告诉 Unreal Build Tool 使用 v14.38。为此，打开 `%%AppData%\Unreal Engine\UnrealBuildTool\BuildConfiguration.xml` 并添加以下内容：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
	<WindowsPlatform>
		<CompilerVersion>14.38.33130</CompilerVersion>
	</WindowsPlatform>
</Configuration>
```

> [!note]
> 环境变量 `%%AppData%` 解析为类似 `C:\Users\UserName\AppData\Roaming` 的路径。在 PowerShell 中，使用 `$env:AppData` 代替。

这样，所有由 Unreal Build Tool 调用的构建都应该使用选定的编译器版本。您应该在构建日志开头附近看到一条确认消息：

> 使用 Visual Studio 2022 14.38.33144 工具链 (C:\Program Files\Microsoft Visual Studio\2022\Enterprise\VC\Tools\MSVC\14.38.33130) 和 Windows 10.0.22621.0 SDK (C:\Program Files (x86)\Windows Kits\10)。

## vcpkg

如果您按照上述说明操作，并且 Unreal Build Tool 现在使用 v14.38 编译器构建 Cesium for Unreal，那么您很可能仍会遇到链接器错误，因为 cesium-native 和第三方依赖仍使用更新编译器版本构建。

vcpkg 有硬编码逻辑来选择您安装的最新编译器版本。它完全忽略了选择不同编译器版本的所有常见方法，例如设置默认文件（`"C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Auxiliary\Build\Microsoft.VCToolsVersion.default.props"`）、设置环境变量或运行 `vcvarsall` 脚本。

为 vcpkg 选择编译器的最简单方法是设置 `VCPKG_PLATFORM_TOOLSET_VERSION` 环境变量。尽管名称如此，但这不是 vcpkg 的内置功能，而是我们的 `x64-windows-unreal.cmake` 三元组文件显式查找的。为此，在 PowerShell 窗口中运行以下命令：

```powershell
$env:VCPKG_PLATFORM_TOOLSET_VERSION = "14.38"
```

或在 CMD 提示符中运行：

```bat
set VCPKG_PLATFORM_TOOLSET_VERSION=14.38
```

此环境变量必须在运行 CMake 配置 `cesium-native` 项目之前设置。

或者，您可以在 vcpkg 三元组文件中显式指定工具集版本。要使用 14.38 构建，请编辑 `cesium-unreal` 仓库中的 `extern/vcpkg-overlays/triplets/x64-windows-unreal.cmake` 文件，并在末尾添加此行：

```
set(VCPKG_PLATFORM_TOOLSET_VERSION "14.38")
```

> [!warning]
> 如果您直接编辑三元组文件，请小心不要提交此更改！使用环境变量更安全。

在进行此更改后，vcpkg 并不总是自动重建所有需要重建的内容。为了强制重建，请删除以下内容：

* 整个 `.ezvcpkg` 目录。它通常位于 `c:\.ezvcpkg` 或 `%userprofile%\.ezvcpkg`。如果不确定，请查看 ezvcpkg 在 cesium-native CMake 配置期间打印的 `local dir: d:/.ezvcpkg/dbe35ceb30c688bf72e952ab23778e009a578f18` 或类似内容。
* vcpkg [二进制缓存](https://learn.microsoft.com/en-us/vcpkg/users/binarycaching) 目录。它通常位于 `%LOCALAPPDATA%\vcpkg\archives`（或 PowerShell 中的 `$env:LOCALAPPDATA\vcpkg\archives`）。

## cesium-native

cesium-native 以正常 CMake 方式选择编译器。这意味着默认情况下，它将使用您最近安装的编译器版本（这 _不一定是_ 最新版本）。因此，如果您按照上述说明安装了 14.38，cesium-native 构建应该自动开始使用它。您可能需要删除您的 `build` 目录。

要指定特定编译器，您可以使用 `vcvarsall.bat`：

```
"C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Auxiliary\Build\vcvarsall.bat" x64 -vcvars_ver=14.38
```

请注意，您必须从 CMD 提示符执行此操作，_不是_ 从 PowerShell。但您可以在之后运行 PowerShell，通过调用 `pwsh` 或 `powershell`。

您也可以在 CMake 命令行上指定编译器版本：

```
cmake -B build -S . -T "version=14.38"
```

一个常见场景是，您按照本文件中的说明安装了 v14.38，并且您的 Cesium for Unreal 构建工作正常。然后，您尝试编译另一个 _其他_ CMake 基于的项目，该项目应该使用更新编译器，但它不再工作。该其他项目的构建意外使用了 v14.38 编译器。使用 14.38 作为默认值是有道理的，因为那是您最近安装的。但即使按照上述一个或两个建议操作，CMake 仍坚持使用 14.38。怎么回事？

解决方案是显式安装您尝试使用的构建工具版本。在“添加/删除程序” -> 修改“Visual Studio Professional 2022” -> “单个组件”选项卡中，您可能会看到“MSVC v143 - VS2022 C++ x64/x86 构建工具 (Latest)”的复选框已被选中。但实际最新的特定版本（截至本文写作时为 14.44）_未_ 被选中。如果您安装了那个版本，您现在可以使用上述任一技术在 CMake 构建中显式选择它。令人沮丧的是，这种事情是必需的。

## Visual Studio Code

您可能有不同项目需要使用不同编译器版本。如果您使用 Visual Studio Code，处理此问题的 easiest 方式是为不同版本设置自定义“kit”。

打开命令面板 (Ctrl-Shift-P) 并选择 `CMake: Edit User-Local CMake Kits`。复制现有 `amd64` kit 的 JSON 对象两次。它将有一个类似于 `Visual Studio Professional 2022 Release - amd64` 的名称。为两个副本命名您想要每个使用的编译器版本，例如 `14.38 - Visual Studio Professional 2022 Release - amd64`。然后，执行以下操作：

* 在 `preferredGenerator.toolset` 属性中添加 `version=14.38` 或类似内容。
* 为 `VCToolsVersion` 环境变量创建一个条目，其中包含完整的三个部分版本。您可以通过查看 `C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Tools\MSVC` 或类似路径来查找已安装工具集的三个部分版本。

它应该看起来像这样（尽管您的名称和 `visualStudio` 属性可能不同）：

```json
[
  {
    "name": "14.38 - Visual Studio Professional 2022 Release - amd64",
    "visualStudio": "7d903395",
    "visualStudioArchitecture": "x64",
    "isTrusted": true,
    "preferredGenerator": {
      "name": "Visual Studio 17 2022",
      "platform": "x64",
      "toolset": "host=x64,version=14.38"
    },
    "environmentVariables": {
      "VCToolsVersion": "14.38.33130",
      "VCPKG_PLATFORM_TOOLSET_VERSION": "14.38"
    }
  },
  {
    "name": "14.44 - Visual Studio Professional 2022 Release - amd64",
    "visualStudio": "7d903395",
    "visualStudioArchitecture": "x64",
    "isTrusted": true,
    "preferredGenerator": {
      "name": "Visual Studio 17 2022",
      "platform": "x64",
      "toolset": "host=x64,version=14.44"
    },
    "environmentVariables": {
      "VCToolsVersion": "14.44.35207",
      "VCPKG_PLATFORM_TOOLSET_VERSION": "14.44"
    }
  },
  ...
]
```

您现在可以通过从命令面板调用 `CMake: Select a kit` 来选择您的编译器。

如果这不起作用（您的构建使用了错误的编译器），请检查您是否已显式安装了两个编译器版本，如 [cesium-native](#cesium-native) 部分末尾所述。
