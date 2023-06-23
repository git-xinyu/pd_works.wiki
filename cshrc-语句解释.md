> 目的：cshrc 文件是初学linux并进行环境配置的第一个文件，在日后也十分常用，在此结合个人模板，对cshrc常用的结构和语句进行介绍。

## 1. 环境变量的设置
环境变量有两种：全局变量和局部变量。
全局变量针对当前shell和生成的子shell均生效，对父shell不生效；
局部变量只针对当前shell生效。

cshell中，setenv 用于设置全局变量， set 用于设置局部变量。

```csh
setenv PATH "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
setenv PATH "$PATH:/usr/newpath"   # 在当前已有的基础上添加新的路径
setenv EDITOR "vim"
set greeting = "Hello World"
```

## 2. 加载其他配置文件
在多个用户环境下的项目，很多时候会需要加载他人的配置文件，也可以将自己的文件作为模板加载到新的cshrc中。
一般建议在设置完环境变量后，设置alias之前加载这些文件，这样可以确保自己常用的alias等配置不会被他人覆盖掉。

在加载文件时，建议使用 -e 进行判断，如果文件存在，才进行加载。
```csh
if (-e ~/other.cshrc) then
  source ~/other.cshrc
endif
```

## 3. 别名alias
cshrc中最常用也最个性化的配置，根据个人的使用习惯，给常用的指令设定别名/快捷键，从而在shell中可以快速调用。

介绍常用的几个：
```csh
alias . 'cd ..'           # 将.设置为跳转上级目录
alias cp 'cp -i'          # cp 和 rm 指令默认带上 -i 进行确认
alias rm 'rm -i'
alias l 'ls -lrthF'       # 配置ls 常态带上排序，显示文件格式等
alias cd 'cd \!* ; l -C'  # cd 改变目录时可同步列出当前目录下的文件
```

alias还可以实现函数function的功能，可以传递参数到内部指令中执行，注意使用\!:1 来代表。(bash中常用$1，在csh中有可能无法识别)
```csh
alias mkd 'mkdir'
```

## 5. shell的初始化配置
这里收集了常用的shell配置，使得在shell的操作能够更加便捷。
```csh

```