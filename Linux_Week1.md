## 创建路径（mkdir命令）
mkdir 路径

![](E:\img_github\TJ18V[`9%L[$1UQ_~H23C5J.png)

## 安装vim
因为新装的linux系统并不带有vim，所以安装vim

![](E:\img_github\YZBEYFLLO005@6IV5QF[9S4.png)

这里选择y

![](E:\img_github\NC$R3LHZZIWYM8PDP$S2R3W.png)

安装成功后

![](E:\img_github\CI8(0$2P}457A3]}UJKPL}E.png)

## 代码的编辑与编译、运行
### 编辑
输入vim 1-1.c进入vim编辑器

进入编辑框后，按insert按键进入编辑

现在编写第一行代码

![](E:\img_github\E~R5A$K~Y0VOJNW_B8E3M2E.png)

保存并且退出
先按esc键，然后输入:wq即可

{

:w 为保存编辑后的文件内容，但不退出vim编辑器。这个命令的作用是把内存缓冲区中的数据写到启动vim时指定的文件中。

:w! 强制写文件，即强制覆盖原有文件。如果原有文件的访问权限不允许写入文件（例如：原有的文件为只读文件，则可使用这个命令强制写入。但是，这种命令用法仅当用户是文件的属主时才使用，而超级用户则不受此限制）

:wq 保存文件内容后退出vim编辑器。这个命令的作用是把内存缓冲区中的数据写到启动vim时指定的文件中，然后退出vim编辑器。另外一汇总替代的方法是用ZZ命令。

:wq! 强制保存文件内容后退出vim编辑器。这个命令的作用是把内存缓冲区中的数据强制写到启动vim时指定的文件中，然后退出vim编辑器。

ZZ 使用ZZ命令时，如果文件已经做过编辑处理，则把内存缓冲区中的数据写到启动vim时指定的文件中，然后退出vim编辑器。否则知识退出vim而已。（注意：ZZ命令前无需添加“:”，也无需按Enter键）

:q

}
### 预编译，并输出在1-1.i中

![https://github.com/jamesyjj/linux_study.wiki.git](https://img2018.cnblogs.com/blog/1655600/201905/1655600-20190517133743939-1003447086.png)
