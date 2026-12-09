# QuickLook.Plugin.FitsViewer-QuickDelete

This Windows fork of [QuickLook.Plugin.FitsViewer](https://github.com/siyu6974/QuickLook.Plugin.FitsViewer) lets you delete a rejected FITS frame from File Explorer while its QuickLook preview is open.

## 安装到 QuickLook · Windows installation

**[下载 QuickDelete 1.3.1 插件包（.qlplugin）](https://github.com/Tony-Liu217/QuickLook.Plugin.FitsViewer-QuickDelete/releases/download/1.3.1/QuickLook.Plugin.FitsViewer.1.3.1.qlplugin)** · [所有版本与校验值](https://github.com/Tony-Liu217/QuickLook.Plugin.FitsViewer-QuickDelete/releases)

1. **启动 QuickLook**。从 [QuickLook 官方下载页](https://github.com/QL-Win/QuickLook/releases/latest) 获取 Windows 版，安装并运行。确认任务栏通知区域中有 QuickLook 图标。
2. **下载插件**。点击上方链接，保存 `QuickLook.Plugin.FitsViewer.1.3.1.qlplugin`。保留原扩展名，无需解压。GitHub 的 `Source code (zip)` 仅包含源码。
3. **按空格键安装**。在文件资源管理器中单击选中下载的 `.qlplugin` 文件，按一次 **空格键**，再点击 QuickLook 预览窗口中的 **安装（Install）**。
4. **重启 QuickLook**。右键单击任务栏通知区域中的 QuickLook 图标，选择 **退出（Quit）**，然后从开始菜单重新启动 QuickLook。
5. **验证安装**。在资源管理器中选中一张 `.fits`、`.fit` 或 `.fts` 图像，按空格键。能看到图像并能从右上角的信息按钮查看 FITS 文件头，就说明插件已加载。首次测试删除时请使用文件副本。

如果按空格键没有出现安装窗口，请检查 QuickLook 是否正在运行、文件名是否以 `.qlplugin` 结尾，以及焦点是否在资源管理器的文件列表中。已安装原版 FitsViewer 的用户也可按上述步骤升级，完成后请重启 QuickLook。

### Install or upgrade in English

1. Install and launch [QuickLook for Windows](https://github.com/QL-Win/QuickLook/releases/latest). Look for its icon in the system tray.
2. [Download the QuickDelete 1.3.1 plugin](https://github.com/Tony-Liu217/QuickLook.Plugin.FitsViewer-QuickDelete/releases/download/1.3.1/QuickLook.Plugin.FitsViewer.1.3.1.qlplugin). Keep the `.qlplugin` file intact. The source ZIP is for developers.
3. In File Explorer, single-click the `.qlplugin` file, press **Space**, then click **Install** in the QuickLook preview.
4. Right-click the QuickLook tray icon, choose **Quit**, then start QuickLook again from the Start menu.
5. Select a FITS image and press **Space**. Check that the image appears and the info button opens its FITS header. Use a copy for your first deletion test.

[QuickLook plugin installation guide](https://github.com/QL-Win/QuickLook/wiki/Available-Plugins#how-to-install-or-upgrade-a-plugin) · [Original installation video](https://youtu.be/oMexMV3Yx3E)

## Features

- auto debayer if needed
- auto stretch, producing similar image as PI
- FITS header available via the little info icon on the top-right corner

## Quick Delete · 预览时一键删除

1. In File Explorer, select **one** `.fits`, `.fit`, or `.fts` file and press **Space**.
2. Wait for the image to appear. Keep focus on the Explorer file list and check that the selected filename matches the preview.
3. To discard the frame, press **Delete** without closing the preview. Confirm if Windows prompts you.

The plugin releases the file as soon as it has read the header and pixels. File Explorer handles **Delete** and acts on **all selected items**. Whether the file goes to the Recycle Bin depends on the drive and Windows settings.

### 中文使用说明

1. 在 Windows 文件资源管理器中**只选中一张** `.fits`、`.fit` 或 `.fts` 图像，按**空格键**预览。
2. 等图像显示后，让焦点停留在资源管理器的文件列表中，核对选中的文件名和预览标题。
3. 如果发现星点拖线、云层遮挡或卫星轨迹，无需先关闭预览，直接按 **Delete** 即可删除。若 Windows 弹出确认框，请核对后再确认。

插件读完图像和文件头后就会释放文件占用。**Delete 会作用于资源管理器中所有选中的项目**，是否进入回收站取决于所在磁盘和 Windows 设置。

## Demo
![Demo](demo.gif)


## Typical usecases
* in the field: experiment exposure/gain combination 
* post: primary sub rejection for things like satelite trails and bad tracking


The original author also offers [QuickFits for macOS](https://apps.apple.com/us/app/quickfits/id1551075981?mt=12). This QuickDelete plugin is for Windows.

## Known issues
The plugin will crash if
- the file path contains non ASCII characters (wstring on Windows is a pain)
- the FITS file does not contain an image, e.g. scientific table form data or spectogram. Hubble image can be opened though

I spent days trying to have these fixed or at least fail gracefully but due to limitations of the plugin, I was unable to do so. PR welcomed if you have any ideas.


## Develop
The plugin contains serveral layers like an onion 

Plugin DLL (C#) - viewer_core (C++) - CCFits/cfitsio (C++/C)

The viewer_core is a C++ DLL that 
1. Calls CCfits (which depends on cfitio, of course) to read FITS files
2. Debayers the image using super pixel algorithem
3. Applys auto-stretching

The Standalone viewer WPF project is mainly for debug purpose, its files are *copy-pasted* from/to the main plugin project.

To build a plugin that works with both x86 and x64 arch, be sure to use `batch build` under the `Build` tab in VS. Then run `pack-zip.ps1` under `Script`. 

*Note*

Before the first build, if not already done, run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` within admin-level powershell.

Before releasing, make sure to tag the release as `pack-zip.ps1` uses the Git tag to create a reversion number.

## Debug

The inner view_core as a DLL can't print anything to the terminal so I made a logging utility that logs to `~\Documents\QuickFITS.log`. To use it, merge the `ENABLE_LOGGING` branch. 

## License

The source of this project is released under LGPL License.

It uses third party libraries and code released under their repective licenses, namely

- CCfits: [link](https://github.com/esrf-bliss/CCfits/blob/master/License.txt)
- cfitsio: [link](https://github.com/healpy/cfitsio/blob/master/License.txt)
- QuickLook: GPL3.0

