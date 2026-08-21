<!-- Markdown注释可以使用HTML的注释符号，最为通用 -->
<!-- Markdown是一个大杂烩。除它自己的代码外，普通文本环境可以混用HTML语言，数学环境可以直接使用LaTeX -->

<div align="center">
  <img src="image/README-banner.jpg" 
  alt="Banner image of README" 
  width=100% 
  height=auto>
</div>

# LaTeX 学习笔记
<!-- 可以使用若干个#输出不同等级的标题 -->

----------------------
<!-- 分割线可以使用 ---/***/___ -->

## 一、摘要

本 LaTeX 笔记旨在记录学习过程中的要点和心得，并且以《西游记》等文本为操作主体来呈现各个功能。通过对文本的排版、格式设置、颜色应用等方面的练习，逐步掌握 LaTeX 的使用技巧和方法。

笔记主体是 `main.tex` 文件后半部分的注释笔记，按笔者学习章节分块。其余文件中必要部分也做了相应注释，可以结合学习。

<mark>**事先声明**</mark>：文章文本仅作为测试LaTeX排版功能所用的载体，具体文本内容（如公式、理论等）正确与否不作保证，请忽略或自行甄别。
<!-- 值得注意的是，粗体的“**”内侧不能紧挨着符号，否则会需要在**外面空一格才能正常识别粗体。 
另外，环境也可以由快捷键触发，如Ctrl+M触发数学环境，Ctrl+B触发粗体环境，Ctrl+I触发斜体环境，Alt+S触发删除线环境等。
最后，高亮标记"==...=="属于扩展语法，无扩展解析器不一定支持（如github），建议使用HTML语法代替 -->

> &#x2139;&#xfe0f; 当然了，鉴于Markdown与LaTeX的相似之处，建议学习完后者后顺便接续学习完前者。本README.md文档也会作为学习文本尽量多地使用各种Markdown功能。~~绝对不是偷懒不想再单独写一个文档了，绝对不是！~~
<!-- 表情符号输入格式为"&#x[Code]"（其中Code为Unicode编码去掉"U+"），需要以";"结尾输出。详情见:https://www.emojiall.com/zh-hans/all-emojis. 而"&#xfe0f;"表示将前面的字符强制显示为表情符号风格而不是文本风格，更加美观。 -->

----------------------

<!-- Markdown标题会自动生成锚点，但有个巨大的问题，就是标题当存在中文符号时锚点id会不稳定，导致链接无法跳转，需要在其附近手动安插一个锚点 -->
<a id="section-environment"></a>

## 二、环境依赖

使用本地编译器编译LaTeX需要安装[TeXLive](https://tug.org/texlive/ "TeXLive官网")或者[MiKTeX](https://miktex.org/ "MiKTeX官网")（这里以TeXLive为例），请提前自行安装完毕，并建议<u>**在安装过程中选中“Adjust searchpath”选项**</u>，否则需要手动将TeXLive添加到系统变量中。另外建议<u>**安装版本不低于TeXLive2026版**</u>，本项目所引用的宏包均在此版本自动下载范围内。
<!-- 在Markdown中诸如下划线、文本高亮、换行等均接受HTML -->

如若版本过低导致文档中所声明宏包本地版本过老或者未安装，请自行使用cmd命令行：
``` 
tlmgr update --target_package_name 
```
更新指定宏包，或者通过命令行：
```
tlmgr update --self --all
```
更新全部宏包。也可以前往[CTAN网站](https://ctan.org/ "The Comprehensive TeX Archive Network")自行搜索下载。

----------------------

## 三、目录结构

<!-- 在根目录下使用命令行"tree /f >tree.txt"即可输出目录树 -->
```
LaTeX-LearningNote
  │  .gitignore
  │  .latexmkrc
  │  abstract.tex
  │  appendix.tex
  │  contents.tex
  │  index.tex
  │  main.pdf
  │  main.tex
  │  package.tex
  │  part01_XYJ.tex
  │  part02_IBM.tex
  │  README.md
  │  reference.bib
  │  reference.tex
  │  setup.tex
  │  
  ├─image
  │      ellipse0.png
  │      ellipse1.png
  │      ellipse2.png
  │      ellipse3.png
  │      ellipse4.png
  │      ellipse5.png
  │      README-banner.jpg
  │      ustc-logo.jpg
  │      ustc-logo.pdf
  │      《李卓吾先生批评西游记》_1.jpg
  │      《李卓吾先生批评西游记》_2.jpg
  │      《西游记图册》第一回.jpg
  │      半径变化图.jpg
  │      扩散分布函数.png
  │      扩散前弹性力.png
  │      扩散后弹性力.png
  │      欧拉网格下的拉格朗日及其边界内力.png
  │      流体示意图.jpg
  │      贴体网格.jpeg
  │      非贴体网格.jpeg
  │      
  └─Settings for VS Code
          settings.json
```

----------------------

## 四、安装与使用说明

安装完毕TeXLive并将该项目拉取到本地后其实该项目就可以运行了。可以直接在项目根目录下通过命令行使用编译链 `XeLaTeX -> Biber -> XeLaTeX -> XeLaTeX` 进行编译（文件名后缀可省略）：
```
xelatex main.tex
biber main.aux
xelatex main.tex
xelatex main.tex
```
由于本项目已经通过 `.latexmkrc` 文件配置好了 `LaTeXmk` 的编译设置，因此也可以使用 `LaTeXmk` 进行编译：
```
latexmk -pdf main.tex
```
两者结果都是一样的，最终得到一份25页的PDF文档。可以通过上述过程提前检查自己本地电脑中的TeXLive以及项目文件的下载与安装是否有问题，然后再进行下一步。

### 编译器

对于LaTeX我们可以选择不同的编译平台进行编译，如[Overleaf](https://www.overleaf.com/)、[TeXstudio](https://texstudio.org/)、[VS Code](https://code.visualstudio.com/)等。

- **Overleaf**  
$\qquad$作为线上编译器，可以无视前面提到的[环境依赖](#section-environment "二、环境依赖")，本地无需安装任何软件。获取项目后在Overleaf编译界面将其上传即可，网站会自动识别并选择适合的编译链自动编译，极其省心，缺点是需要联网且可能受网速影响。
<!-- 列表中无法段落缩进，但幸运的是LaTeX的数学环境也接受空格等排版。因此可以使用LaTeX取巧 -->

- **TeXStudio**  
  $\qquad$目前最常见的LaTeX编译器，专门针对LaTeX编译而设计。相比于VS Code而言编译的速度更快，且无需自己配置设置，而是由编译器自动选择合适的编译链进行编译。使用方法为：在TeXStudio中打开 `main.tex` 文件，随后选择"构建并查看"即可。当然如果有需求也可以在菜单栏选择选项手动一步步编译。除此之外，许多功能都是经过特化专门为LaTeX服务的（如矩阵向导等），使用起来较为方便。  
  $\qquad$但相比于VS Code而言，TeXStudio的代码高亮种类并不丰富（尤其是公式部分）；并且补写功能也不够强大，仅限于TeX自己已有的函数与变量，而用户自己输入的前文字词则不会记忆并补写；另外TeXStudio的自定义灵活性也远不如VS Code。最后也是最重要的，在当今的AI时代，截止到本文档正在编写的时刻，最新版的TeXStudio依然没有搭载内置Agent，所用debug方式依然是传统的报错与调试，导致编写效率相对落后。

- **Visual Studio Code**  
  $\qquad$作为绝大部分编程语言都可以使用的通用代码阅读与编辑器，VS Code在代码的编写上十分方便，但配置相对麻烦。使用方式需按如下步骤进行：
    - [ ] 安装VS Code
    - [ ] 在扩展栏安装"LaTeX Workshop"插件
    - [ ] 将项目文件夹拉取到本地并在VS Code中打开
    - [ ] 配置 `settings.json` 设置文件[<sup>[2]</sup>](#zhihu) <!-- 若将"[]"中的内容改为"^Contents"则为脚注功能，脚注内容会自动使用分割线分块出现在文档最后 -->
      - 打开 `./Settings for VS Code/settings.json` 文件，将其中的内容复制到本地电脑所安装的VS Code的设置文件中（VS Code左侧边栏 `管理->设置->打开设置(json)` 即可打开设置文件），<mark>**注意修改注释中3处要求修改的本地文件的路径！**</mark>
    - [ ] 打开项目中任意 `.tex` 文件，在左侧边栏的 `TEX->命令->构建LaTeX项目` 中选择编译链 `LaTeXmk` 或者 `xelatex->biber->xelatex*2` 即可运行。

  使用VS Code编写程序非常方便快捷，尤其是在其搭载了Agent智能体之后debug变得轻而易举，编写效率大幅提升，事半功倍。并且插件丰富，可以同时处理LaTeX与其他类型文件（如Markdown文件）以及其他功能（如git工作流），全流程一条龙服务，无需跨软件工作。
- **综合对比**
  |评判维度|Overleaf|TeXStudio|VS Code|
  |:---:|:---:|:---:|:---:|
  |配置难易度|极易|易|较难|
  |页面美观度|较好|较好|极好|
  |编写舒适度|较好|较好|极好|

### 使用方法

前面的编译工作能顺利通过后即可开始学习代码。笔记主题为 `main.tex` 文件中的"笔记区"，已经按照功能种类进行了分隔。除了正文中被编译并显示到pdf中的实例代码演示外，被注释的笔记中大部分功能也配备了被注释掉的代码示例。若想查看其编译效果并上手改动实操，可以使用快捷键（在VS Code中切换注释状态的快捷键默认为 `Ctrl+/` ）解除对应示例的注释状态并运行。由于笔记区位于正文之后，因此可以前往PDF的最后一页查看示例的编译效果。



----------------------

## 参考文献

[1] [菜鸟教程 - Markdown](https://www.runoob.com/markdown/md-tutorial.html "Markdown教程 | 菜鸟教程")<br>

[2] <a href="https://zhuanlan.zhihu.com/p/166523064" id="zhihu" target="_blank" rel="noopener noreferrer" title="Visual Studio Code (vscode)配置LaTeX">知乎 - Visual Studio Code (vscode)配置LaTeX</a>
<!-- 使用参数 rel="noopener noreferrer"可以使链接相对更安全 -->

