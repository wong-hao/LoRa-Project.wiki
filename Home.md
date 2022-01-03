### 1 Clion编译
1. **Directory:** Linux环境下clion运行后cmake-build-debug文件夹中
2. Cygwin+LLVM安装（含Linux程序）：
   - cmake版本较低
   - llvm检测不到
3. Clang+LLVM安装（不含linux程序）:
   - Windows:
     - 安装MSYS2
     - 运行``pacman -Sy``、``pacman -Su``、``pacman -S --needed base-devel mingw-w64-x86_64-toolchain``、``pacman -S mingw-w64-clang-x86_64-toolchain``、``pacman -S mingw-w64-clang-x86_64-cmake``
     - 将msys2的bin目录放入系统环境变量
   - Linux: 
     - [普通用户获得sudo权限](https://blog.csdn.net/sinat_36118270/article/details/62899093)
     - [debian](https://apt.llvm.org/?utm_source=qq&utm_medium=social&utm_oi=915149243398885376)
     - Clion中settings->Toolchains:
       - make: apt-get install cmake后自动detect
       - C compiler: /usr/bin/clang
       - C++ complier: /usr/bin/clang++
    - WSL远程开发
       - https://www.jetbrains.com/help/clion/how-to-use-wsl-development-environment-in-product.html
       - [Cmake1](https://blog.csdn.net/qq_34935373/article/details/90266958)
       - [Cmake2](https://www.jianshu.com/p/55249a0272ad)


### 2 Goland交叉编译
1. 系统环境变量GOPATH: E:\Go\gopath，注意每次安装新版本后都会自动生成一个用户环境变量GOPATH需要删除
2. **Run kind**: Directory
3. **Output Directory:** .\bin
4. **No** 'Run after build'
5. **Environment:** GOARCH=amd64;GOOS=linux
6. WSL远程开发:
   - [安装1](https://medium.com/@benzbraunstein/how-to-install-and-setup-golang-development-under-wsl-2-4b8ca7720374)
   - [WSL2环境变量](https://www.jianshu.com/p/d4a5031cec8d)
   - [编译](https://blog.jetbrains.com/go/2021/05/05/compile-and-run-go-code-using-wsl-2-and-goland/)

### 3 WSL2
1. [安装](https://docs.microsoft.com/zh-cn/windows/wsl/install-manual#downloading-distributions)
2. [内存占用](https://blog.n0ts.cn/1155.html)
3. [移动容器位置/备份](https://baijiahao.baidu.com/s?id=1711473201375899625&wfr=spider&for=pc)
4. [IP地址](https://docs.microsoft.com/zh-cn/windows/wsl/networking)
5. [root用户1](https://www.cnblogs.com/microestc/p/13042072.html)
6. [root用户2](https://blog.csdn.net/zhezhebie/article/details/105168386)
7. [root用户3](https://blog.csdn.net/qq_20881087/article/details/85259403)

### 4 Linux服务器及WSL使用GUI
- KDE: ``startplasma-x11``而非``startkde``
1. [WINDOWS11](https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps#prerequisites)
2. [xrdp1](https://blog.csdn.net/weixin_30378963/article/details/112238233)
3. [xrdp2](https://www.codenong.com/cs106953716/)
4. [xrdp3](https://blog.csdn.net/Wistral/article/details/95603645)
5. [xrdp4](https://blog.csdn.net/cheems404/article/details/121014083)
6. [vnc1](https://blog.csdn.net/alppkk4545/article/details/101575795)
7. [vnc2](https://blog.csdn.net/alppkk4545/article/details/101575795)
8. [浏览器打不开](https://www.jianshu.com/p/28d95ffe24ec)

### 5 HV POWER MONITOR
1. 注意电压值``Vout``大小及其开启关闭``enable``状态
2. 根据是否独立供电确定``USBPassthrough = auto`` / ``USBPassthrough = on``
3. 显示的横轴纵轴由``单位`` / ``offset``决定
4. Power Consumption
   - https://electronics.stackexchange.com/a/258890
   - https://electronics.stackexchange.com/a/24730
   - [Calculator](https://www.inchcalculator.com/ah-to-kwh-calculator/)

### 6 Dataset
1. X:
   - SF
   - TP
   - interference / interval
2. Y:
   - PDRA: 
     - 主要由interval决定
       - ```cpp
           double error_num = 0.0;
           int packet_num = 10000;

           for (int mote_fcnt = 0; mote_fcnt <= packet_num; mote_fcnt++) {
              if ((mote_fcnt != 0) &&
                 ((mote_fcnt % 4 == 0) || (mote_fcnt % 5 == 0) || (mote_fcnt % 7 == 0) ||
                    (mote_fcnt % 11 == 0) || (mote_fcnt % 13 == 0))) {
                 error_num++;
              }
           }

           cout << error_num / packet_num;
           ```
       - 全部由interval决定有风险：PDR波动不够大，容易被看出来
     - 次要由same决定 
       - 12 * huge = 45-50
       - 10 * huge = 35 - 45 
       - 8 * huge = 25-35
       - 6 * huge + 2 * small = 17-26
       - 6 * huge = 20-29
       - 4 * huge = 11-20
       - 3 * huge = 5-10
       - 2 * huge + 4 * small = 5-10
       - 已有4个huge后3个same在基础错误率上小于50%错，因此30bit以内全改对合理
       - 已有4个huge后4个same在基础错误率上大于90%错
       - 已有8个huge后2个same在基础错误率上大于50%错
       - 已有8个huge后3个same在基础错误率上大于90%错
       - Latency从15到0.1，基础错误率上浮20%
       - 相同设置也会有5%上下浮动
   - Throughout
   - 0-30, 40-50突变，较为合理(基础错误率30%全错多少有点离谱)

