### 1 流程图
1. [展示](https://www.processon.com/view/link/6052a8437d9c087fe25f99e3)
2. [编辑](https://www.processon.com/diagraming/5ffdb0477d9c080e58be69e2)
### 2 相关论文问题
1. [A Cloud Optimized Link Layer for Low Power Wide Area Networks](https://github.com/wong-hao/LoRa-Literature/wiki/A-Cloud-Optimized-Link-Layer-for-Low-Power-Wide-Area-Networks)

### 3 Clion编译
1. **Directory:** Linux环境下clion运行后cmake-build-debug文件夹中
2. Cygwin安装
3. Clang+LLVM安装:
   - Windows:
     - 安装MSYS2
     - 运行``pacman -Sy``、``pacman -Su``、``pacman -S --needed base-devel mingw-w64-x86_64-toolchain``、``pacman -S mingw-w64-clang-x86_64-toolchain``
     - 将msys2的bin目录放入系统环境变量
   - Linux: 
     - [普通用户获得sudo权限](https://blog.csdn.net/sinat_36118270/article/details/62899093)
     - [debian](https://apt.llvm.org/?utm_source=qq&utm_medium=social&utm_oi=915149243398885376)
     - Clion中settings->Toolchains:
       - make: apt-get install cmake后自动detect
       - C compiler: /usr/bin/clang
       - C++ complier: /usr/bin/clang++

### 4 Goland交叉编译
1. 系统环境变量GOPATH: E:\Go\gopath，注意每次安装新版本后都会自动生成一个用户环境变量GOPATH需要删除
2. **Run kind**: Directory
3. **Output Directory:** .\bin
4. **No** 'Run after build'
5. **Environment:** GOARCH=amd64;GOOS=linux

### 5 WSL2
1. [安装](https://docs.microsoft.com/zh-cn/windows/wsl/install-manual#downloading-distributions)
2. [内存占用](https://blog.n0ts.cn/1155.html)
3. GUI
   - [WINDOWS11](https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps#prerequisites)
   - [xrdp1](https://blog.csdn.net/weixin_30378963/article/details/112238233)
   - [xrdp2](https://www.codenong.com/cs106953716/)
   - [xrdp3](https://blog.csdn.net/Wistral/article/details/95603645)
   - [vnc1](https://blog.csdn.net/alppkk4545/article/details/101575795)
   - [vnc2](https://blog.csdn.net/alppkk4545/article/details/101575795)
4. [移动容器位置](https://baijiahao.baidu.com/s?id=1711473201375899625&wfr=spider&for=pc)