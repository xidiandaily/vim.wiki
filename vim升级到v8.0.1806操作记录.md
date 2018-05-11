## 1. 升级之前的内容

## 2. 待升级的版本

[页面](https://github.com/vim/vim-win32-installer/releases)

[v8.0.1806](https://github.com/vim/vim-win32-installer/releases/download/v8.0.1806/gvim_8.0.1806_x86.exe)

## 3. 备份文件

备份 ``vim/VIMPROJ/`` 下面的 ``*.vim``文件

## 3. 安装版本

版本安装之后，会清掉原来的 ``D：\Vim``下面的所有文件

## 4. 部署vimfile

### 4.1 下载 自己的 vimfile项目

``git clone https://github.com/xidiandaily/vim.git``

### 4.2 拷贝 vimfile 到 vim安装目录

### 4.3 更新 git 子模块

在 vim 根目录执行``git submodule init && git submodule update``

### 4.3 执行 dein 初始化
首次配置需要手动调用初始化命令，命令行模式输入(注意包含第一个冒号) ``:call dein#install()``、``:call dein#recache_runtimepath()``

## 5. 恢复项目文件

将第3步备份的`*.vim``文件 恢复到 ``vim/VIMPROJ/`` `