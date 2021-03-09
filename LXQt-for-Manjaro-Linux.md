### 设置软件更新源
```Bash
sudo pacman-mirrors -c China -g
```
参见 http://tieba.baidu.com/p/4804949204  
注：设置软件更新源后需要运行以下命令以避免不能正常安装软件包
```Bash
sudo pacman -Syy
```

### 中文“口口口”乱码问题

* 方案一（推荐）  
See https://wiki.archlinux.org/index.php/Fonts#.28Mainly.29_Chinese
从Octopi中安装“adobe-source-han-sans-cn-fonts”(Simplified Chinese OpenType/CFF fonts)然后重启即可！
* 方案二  
建议使用Adobe与Google合作开发的开源字体——思源字体，只需拷贝NotoSansHans-Regular.otf ([百度网盘下载](http://pan.baidu.com/s/1kTC9TB5)) 到 /usr/share/fonts/OTF目录下重启即可。
* 方案三（仅当无法联网时使用）  
~~拷贝一个TTF类型的中文字体到/usr/share/fonts/TTF目录下重启即可。~~  

### 登录系统后自动启动应用程序
https://wiki.archlinux.org/index.php/LXQt_(简体中文)
#### 界面方式打开
// 中文
LXQt 主菜单中依次点击 -> 首选项 -> LXQt 设置 -> LXQt 会话设置。
// 英文
主菜单 > Prefercences > LXQt settings > Session Settings > Autostart

#### 命令行方式打开
```Bash
lxqt-config-session
```

### 安装Fcitx输入法

依次点击 开始 > 系统工具 > 添加/删除软件，在打开的Octopi的搜索栏中输入fcitx，在搜索结果中找到fcitx-qt5，右击选择Install，然后它会自动安装Fcitx输入法。
安装完成后
在/etc/profile添加：
```Bash
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"
```
最后重启系统即完成Fcitx输入法的安装与启用配置。
#参考#
* [archlinux20140501中文xfce4及fcitx输入法设置](http://zhanglixingge.blog.163.com/blog/static/17459818920145156311834/)
* [Archlinux+xfce4.10 Fcitx无法输入中文的问题](http://bbs.wps.cn/forum.php?mod=viewthread&tid=22361599&highlight=)

### 更新软件包

```Bash
su pacman -Syu
```

### 在桌面或文件夹中单击打开文件/目录的问题

开始 > 首先项 > LXQt外观配置 > Widget Style > Active item on single click