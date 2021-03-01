这一页将介绍 TeX 是什么，以及如何安装 TeX 发行版。

### 目录

- [TeX 是什么](https://github.com/Koyamin/ECNUThesis-Undergraduate/wiki/安装-TeX-发行版#tex-是什么)
- [TeX 发行版的获取与安装](https://github.com/Koyamin/ECNUThesis-Undergraduate/wiki/安装-TeX-发行版#tex-发行版的获取与安装)
  - [Windows](https://github.com/Koyamin/ECNUThesis-Undergraduate/wiki/安装-TeX-发行版#windows)
  - [macOS](https://github.com/Koyamin/ECNUThesis-Undergraduate/wiki/安装-TeX-发行版#macos)
  - [Linux](https://github.com/Koyamin/ECNUThesis-Undergraduate/wiki/安装-TeX-发行版#linux)

## TeX 是什么

TeX / LaTeX 并不是一个单独的程序。如今的 TeX 系统由复杂的软件包组成，里面包含各种排版引擎、编译脚本、格式转换工具、管理界面、配置文件、支持工具、字体及数以千计的宏包和文档。一个 TeX 发行版 (Distribution) 就是把所有这样的部件都集合起来、并打包发布的软件。

主流的 TeX 发行版以及所支持的操作系统如下表所示。

|   | Windows | macOS | Linux |
| :-: | :----: | :----: | :----: |
| TeX Live | √ |  | √ |
| MacTeX | | √ | |
| MikTeX | √ | √ | √ |
| CTeX套装 | √ | | |

- [TeX Live](https://www.tug.org/texlive/) 是由 TUG (TeX User Group，TeX 用户组) 发布的 TeX 发行版。TeX Live 可以在类 Unix / Linux 和 Windows 等不同的操作系统平台下安装使用，并且提供相当可靠的工作环境。
- [MacTeX](https://www.tug.org/mactex/) 是 TeX Live 在 macOS 下的一个独立的发行版，除 TeX Live 之外还包含一些 mac 专有的文档和程序。
- [MiKTeX](https://miktex.org/) 是由 Christian Schenk 开发的在 Windows 系统下的 TeX 发行版，目前也支持 Linux 和 macOS。MiKTeX 可在编译时根据需要自动安装宏包。
- [CTeX 套装](http://www.ctex.org/CTeX) 是由中国科学院的吴凌云制作并维护的一个面向中文用户的 Windows 系统下的发行版。这个发行版事实上是对另一个发行版 MiKTeX 的再包装。CTeX 套装自 2012 后再无更新，故不推荐使用该发行版。

若使用本模版，请安装最新版的 TeX Live (Windows / Linux) 或者最新版的 MacTeX (macOS)。

在任何情形下均不推荐安装 CTeX 套装。

## TeX 发行版的获取与安装

### Windows

TODO...

### macOS

macOS 下推荐使用 [MacTeX](https://tug.org/mactex/mactex-download.html) 发行版。

- 若使用原生的 MacTeX 安装程序进行安装，仅需打开 pkg 文件，随后按步骤引导使用即可。
- 若您已经安装了 [Homebrew](https://brew.sh)，请在终端中输入
  ```
  brew cask install mactex
  ```
  Homebrew 将自动完成安装。

### Linux

TODO...