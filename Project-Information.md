## Problem

https://github.com/vim/vim/issues/3573#issuecomment-433705924

> It would be great to have a standardized APIs for project-related information (e.g. file lists, root directory, VCS type, a way to set project-specific buffer-local options / variables etc.). Much of this can be implemented in vim plugins but it would be preferable if vim provided a standard way to do this.

## Project Information

Vim can introduce a way to provide following information:

- root directory
- file list
- buffer-local options

Plugins can have a place to store project-specific configurations:

- ctags/cscope parameters
- linter parameters
- include folders (c/c++)
- CFLAG / CXXFLAG / LDFLAGS (c/c++)
- actions: command to run, debug etc.

## Goals

- A way to locate project root (use root markers).
- A place for plugins to read project-specific configurations (like `.vscode` folder in vscode).
- A standard that plugins can follow even if running in old vims.

## Solution

### Root marker

Introduce a new option `rootmarker` for locating project root of current file, it defaults to `.vimprj` and can be set:

```VimL
set rootmarker=.vimprj
set rootmarker=.vscode
set rootmarker=.git
set rootmarker=.project
```

### Locating project root

The project root of current file is the nearest parent directory with a folder named `.vimprj` (can be changed by set rootmarker=xxx) in it.

A buffer-specific variable `v:project` is used to store the project root directory of current buffer, it is initialized when you open a file as:

```VimL
let v:projectroot = fnamemodify(find(&rootmarker, '.;'), ':h')
```

If `.vimprj` can not be found in the parent directories, an empty string will be used.