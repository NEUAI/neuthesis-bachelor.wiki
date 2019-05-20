感谢您使用支持Wiki！此页面解答使用neuthesis-bachelor时的常见问题。

# 常见问题

1. 编译文档时出现`Fatal fontspec error: "cannot-use-pdftex"`应该如何解决？

    选择菜单栏的“选项”-“设置TeXStudio”，将“构建”页面中的“默认编译器”修改为“XeLaTeX”，点击“确认”，然后重新编译。

1. 在Mac系统下编译出现问题应该如何解决？

    将“Thesis.tex”文件中的文档类一行修改为：`\documentclass[printcopy,fontset=mac]{Style/neuthesis}`，然后重新编译。

# 获取支持

如果您的问题未在本页面列出，可以到[New Issue](https://github.com/NEUAI/neuthesis-bachelor/issues/new)页面提出，也可以通过发送邮件到[im@aizhengpeng.cn](mailto:im@aizhengpeng.cn)寻求支持，我们将及时回复。