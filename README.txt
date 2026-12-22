VAWK
Visual Ansi Widget Kit
静态风味 TUI 框架

[介绍]
English: README_en.txt
中文: README.txt

[平台]
C++23 | 许可证: GPL-3.0 | 平台: Linux | 状态: WIP

[文档]
  DeepWiki: https://deepwiki.com/lc-3124/VAWK

--------------------------------------------------------------------------------
简介

面向 Linux 终端、零外部依赖的 C++23 TUI 框架。自下而上分为三层：

  - vaterm  终端交互
  - vatui   TUI 行为封装
  - vawk    事件与组件装配系统

框架倾向基于用低开销、静态的方式来索引对象与处理事件。

状态：开发中。

--------------------------------------------------------------------------------
截图

  screenshot/20261013_144526.png
  screenshot/20261013_144534.png

--------------------------------------------------------------------------------
项目结构

  VAWK/
  ├── include/        公共头文件
  ├── src/            与 include 镜像的实现
  ├── demo/           每个子目录一个独立演示项目
  ├── test/           用例
  ├── lib/ build/     构建产物
  ├── contrib/        Makefile CONVENTIONS.md LICENSE README.md logo.jpg

--------------------------------------------------------------------------------
构建

  make          库 、 全部 demo 、 头文件检查
  make lib      lib/libvawk.a 与 libvawk.so
  make demo     全部演示
  make test     测试
  make check    头文件语法检查
  make clean

--------------------------------------------------------------------------------
许可证

  GPL-3.0 License，详见 LICENSE 文件。
