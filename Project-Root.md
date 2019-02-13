https://github.com/vim/vim/issues/3573#issuecomment-433705924

> It would be great to have a standardized APIs for project-related information (e.g. file lists, root directory, VCS type, a way to set project-specific buffer-local options / variables etc.). Much of this can be implemented in vim plugins but it would be preferable if vim provided a standard way to do this.

## 方案1：修改 Vim

- 默认配置目录：默认名字为 .vimprj (vim project) 短一点，命令行下面少打些字。
- 配置目录的名称用户可以通过 `rootmarker` 配置项目修改：

      set rootmarker=.vimprj
      set rootmarker=.vscode
      set rootmarker=.git
      set rootmarker=.project

- 项目根目录：

  从当前文件所在目录往上搜索，直到碰到存在 `rootmarker` 定义的目录名称，比如 `.vimprj`：

      let v:rootdir = fnamemodify(find(&rootmarker, '.;'), ':h')

  每个文件再打开的时候由 vim 用上述方法自动搜索它所属的根目录，并且写到 `v:rootdir` 变量中（该变量每个 buffer 都不相同），如果找不到，就为空字符串。如果文件打开的时候没有找到 `.vimprj` 但是用户后来在文件所在目录创建了 `.vimprj` 文件夹，那么关闭再打开的时候这个值就有了。

  插件可以根据这个值，来做一些和项目相关的事情，比如在同一个项目内 grep，或者搜索文件，生成 tag。

- 项目本地设置：

  如果一个项目的 `.vimprj` 目录中存在 `local.vim`，那么打开任何该目录下面的文件，都会自动去 source 一下该 `local.vim`。

- 文件列表：

  项目的 `.vimprj` 目录中可以存在一个名为 `filelist.txt` 的文件，用来描述该项目里有哪些文件，每个文件一行，使用相对路径（相对于根目录）：
      src/hello.py
      src/world.py
      src/module/xp.py
  
  该文件不是必须的，如果不存在的话，相当于项目目录下面所有文件都属于 “项目文件”

  该文件不支持通配符（便于当作参数传给其他工具），但是可以由一些命令帮助快速添加。
    
  