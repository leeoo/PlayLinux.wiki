Q: 切换系统语言为简体中文后，终端内的英文字体显示成中文的“全角”样式了，非常难看，如何恢复正常英文的显示方式？  
A: 开始 > 首选项 > Manjaro Settings Manager > Language > Detailed Settings > Display Language > CType > English - United States(en_US.UTF-8)

Q: 怎么查看Octopi更新系统或软件时报“error:failed to commit transaction (conflicting files)”错误对应的具体信息？  
A: 在Octopi中commit后的Confirmation对话框中点击“Run in terminal”按钮，即可在弹出来的terminal中看到具体的错误信息。

Q: 怎么更新系统及软件数据库？  
A: terminal下输入以下命令
```Bash
pacman -Sy
```

Q: 怎么更新Arch Linux软件更新源？  
A: 
通过pacman-mirrors切换到中国地区的镜像源
```Bash
sudo pacman-mirrors -c China
```

或者参考以下  
http://ihacklog.com/post/fastest-archlinux-repo-in-china.html  
http://www.ourys.com/post/archlinux-mirrorlist.html
