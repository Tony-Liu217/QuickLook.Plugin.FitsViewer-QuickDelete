# QuickLook.Plugin.FitsViewer-QuickDelete

This Windows fork of [QuickLook.Plugin.FitsViewer](https://github.com/siyu6974/QuickLook.Plugin.FitsViewer) lets you delete a rejected FITS frame from File Explorer while its QuickLook preview is open.

FITS image Plugin for QL-win, featuring 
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


## Install
A short video demo & instruction is available [here](https://youtu.be/oMexMV3Yx3E)
1. Download and run QuickLook for windows [here](https://github.com/QL-Win/QuickLook)
2. Use a `.qlplugin` built from this fork. Check [QuickDelete releases](https://github.com/Tony-Liu217/QuickLook.Plugin.FitsViewer-QuickDelete/releases) for a package or follow the [build instructions](#develop) below. The original upstream package does not include this change.
3. Find the file you just downloaded in the File Explorer, for example "QuickLook.Plugin.FitsViewer.qlplugin"
4. Select it and then hit the space key, click "click here to install this plugin"
5. Restart QuickLook (find the icon on the system tray, right-click Quit, and relaunch) / or just restart your PC
6. Enjoy, try hit the space key on a FITS file

You can also find the mac version [here](https://apps.apple.com/us/app/quickfits/id1551075981?mt=12)  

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

