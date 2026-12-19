# VideoSave Scoop bucket

This maintainer-run bucket provides [VideoSave 1.3.3](https://github.com/KaiserIIII/videosave/releases/tag/v1.3.3) for Windows x64. It checks the official portable archive SHA-256 and exposes the videosave launcher.

适用于 Windows x64。安装后在终端运行 `videosave` 即可启动。

    scoop bucket add videosave https://github.com/KaiserIIII/scoop-videosave
    scoop install videosave/videosave
    videosave

Use scoop uninstall videosave to remove the package. Video files saved outside the installation directory remain in their original locations.

The package manifest and official ZIP were verified. The Scoop install, upgrade, and uninstall lifecycle still needs a clean Windows test. This bucket is maintained by the VideoSave project. [Official project](https://kaiseriiii.github.io/videosave/)

The **Verify VideoSave distribution** workflow compares this manifest with the latest official release on each push and pull request. After a new upstream release, run it manually from **Actions** to check whether this package needs updating.
