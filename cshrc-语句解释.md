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
```

alias还可以实现函数function的功能，可以传递参数到内部指令中执行，注意使用\!:1 来代表。(bash中常用$1，在csh中有可能无法识别)，也可以使用通配符
```csh
alias mkd 'mkdir -p \!:1 ; cd \!:1'
alias cd 'cd \!* ; l -C'  # cd 改变目录时可同步列出当前目录下的文件
```

## 5. shell的初始化配置
这里收集了常用的shell配置，使得在shell的操作能够更加便捷。
```csh
set prompt="[`date '+%H:%M'`] @%m: %~ > "   # 自定义prompt的格式，显示当前时间，路径等，也可自定义颜色
set history=1000                # 设置历史命令记录的条数为 1000 条
set autolist                    # 开启自动补全功能，当输入命令或文件名时，按下 Tab 键自动补全。
set complete=enhance            # 设置自动补全功能的级别。enhance 级别可以自动补全路径和变量等。
set beep                        # 设置蜂鸣声的开启和关闭。如果开启，则在输入错误的命令或按下 Tab 键无法补全时会发出蜂鸣声。
set nobeep                      
set filec                       # 设置自动补全文件名时是否显示隐藏文件。set filec 开启自动补全文件名功能，set filedots 显示隐藏文件名。
set filedots                    
set mail=/var/mail/$USER        # 设置邮件存储的目录为 /var/mail/$USER，其中 $USER 表示当前登录用户的用户名。
set noclobber                   # 防止使用重定向符号 > 覆盖已有文件，需要使用 >| 强制覆盖。
set nonomatch                   # 关闭文件名通配符的错误提示，如果文件名通配符无法匹配任何文件，则保持原样输出。
set notify                      # 开启后台作业完成时的提示。如果有后台作业完成，则会在命令提示符后输出消息。
set savehist=(1000 merge)       # 设置历史命令记录的保存方式。1000 表示最多保存 1000 条历史命令，merge 表示将多个 shell 的历史命令记录合并到一个文件中。
set cdpath= (:~:/usr/local:/usr/local/src:/usr/local/include:/usr:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin)
# 设置 cd 命令查找目录的路径。如果输入的目录名不存在，则会在 cdpath 中的路径中查找。~ 表示当前用户的主目录。
```