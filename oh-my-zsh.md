## 什么是oh my zsh

众所周知，大部分的Linux发行版的默认命令解释器是Bash。除此之外还有很多，例如： zsh, sh, csh, ash等。

## 为什么要用zsh

相比于默认的bash，zsh有更多的自定义选项，支持扩展。因此zsh可以实现更强大的命令补全，命令高亮等一系列功能。

## oh my zsh

默认的zsh配置有点麻烦，因此一个叫 robbyrussel 的用户在 GitHub 上制作了一个配置文件 oh-my-zsh，这是目前为止最流行的 Zsh 配置：

[oh-my-zsh地址](https://github.com/ohmyzsh/ohmyzsh)

第一步： 把 oh-my-zsh 项目 Clone 下来：

git clone https://github.com/robbyrussell/oh-my-zsh.git ~/.oh-my-zsh

第二步： 复制 .zshrc

cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc

第三步： 更改你的默认 Shell

chsh -s /bin/zsh


## 主题配置

你可能会觉得现在的主题已经超棒了，但是记得吗，我说过Zsh支持很多个性化配置和插件。现在，编辑 ~/.zshrc 文件（比如用 Vim 或者 VSCode），

你会看到有一行教ZSH_THEME="robbyrussell"的脚本，把它替换成ZSH_THEME="agnoster"。然后回到终端，输入 source ~/.zshrc，你会发现你的Zsh主题变了。

针对zsh主题，在[oh my zsh主题](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes)中有各个主题介绍。

## 插件

oh-my-zsh 的自带插件都储存在 "~/.oh-my-zsh/plugins" 目录中，如果你希望安装一个插件，可以在 "~/.zshrc" 的 plugins=(xxx, xxx, ...) 这一行里加入插件名称。

如果你需要安装第三方插件和主题，你可以在 "~/.zshrc" 的某一行（比如末尾）加入 source /path/to/plugin

比如你希望添加一个 zsh-syntax-highlighting 插件

source ~/.zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
# 这里要根据你自己的输入目录，而不是抄我的，否则不成功











