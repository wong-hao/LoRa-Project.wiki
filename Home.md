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
      - make: [源代码安装cmake](https://blog.csdn.net/qq_34935373/article/details/90266958)生成的bin文件夹中，卸载旧版本: make uninstall
      - C compiler: /usr/bin/clang
      - C++ complier: /usr/bin/clang++
   - WSL远程开发
      - https://www.jetbrains.com/help/clion/how-to-use-wsl-development-environment-in-product.html
      - [从Source distributions安装Cmake]
      - [安装Cmake的必备条件](https://www.jianshu.com/p/55249a0272ad)
      - 注意不用在windows系统上安装cmake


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
8. docker文件位置:Debian\var\lib\docker-desktop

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

### 5 ZSH
1. [安装](https://zhuanlan.zhihu.com/p/166103184)
2. [配置](https://blog.csdn.net/weixin_30417487/article/details/96954525)
   安装完后输入zsh，再输入2，生成默认配置文件
```
# Set up the prompt
  
autoload -Uz promptinit
promptinit
prompt adam1

setopt histignorealldups sharehistory

# Use emacs keybindings even if our EDITOR is set to vi
bindkey -e

# Keep 1000 lines of history within the shell and save it to ~/.zsh_history:
HISTSIZE=1000
SAVEHIST=1000
HISTFILE=~/.zsh_history

# Use modern completion system
autoload -Uz compinit
compinit

zstyle ':completion:*' auto-description 'specify: %d'
zstyle ':completion:*' completer _expand _complete _correct _approximate
zstyle ':completion:*' format 'Completing %d'
zstyle ':completion:*' group-name ''
zstyle ':completion:*' menu select=2
eval "$(dircolors -b)"
zstyle ':completion:*:default' list-colors ${(s.:.)LS_COLORS}
zstyle ':completion:*' list-colors ''
zstyle ':completion:*' list-prompt %SAt %p: Hit TAB for more, or the character to insert%s
zstyle ':completion:*' matcher-list '' 'm:{a-z}={A-Z}' 'm:{a-zA-Z}={A-Za-z}' 'r:|[._-]=* r:|=* l:|=*'
zstyle ':completion:*' menu select=long
zstyle ':completion:*' select-prompt %SScrolling active: current selection at %p%s
zstyle ':completion:*' use-compctl false
zstyle ':completion:*' verbose true

zstyle ':completion:*:*:kill:*:processes' list-colors '=(#b) #([0-9]#)*=0=01;31'
zstyle ':completion:*:kill:*' command 'ps -u $USER -o pid,%cpu,tty,cputime,cmd'
```

3. oh-my-zsh
   - 修改hosts:
   ```
   185.199.108.133 raw.githubusercontent.com

   185.199.109.133 raw.githubusercontent.com

   185.199.110.133 raw.githubusercontent.com

   185.199.111.133 raw.githubusercontent.com
   ```
   - github官方repo使用wget安装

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
           int packet_num = 180;

           for (int mote_fcnt = 0; mote_fcnt < packet_num; mote_fcnt++) {
              if ((mote_fcnt != 0) &&
                 ((mote_fcnt % 4 == 0) || (mote_fcnt % 5 == 0) || (mote_fcnt % 7 == 0) ||
                    (mote_fcnt % 11 == 0) || (mote_fcnt % 13 == 0))) {
                 error_num++;
              }
           }

           printf("PDR: %f\n", (packet_num-error_num) / packet_num);
           ```
       - 全部由interval决定有风险：PDR波动不够大，容易被看出来
     - 次要由same决定 
       - 12 * huge = 45-50
       - 10 * huge = 35 - 45 
       - 8 * huge = 25-35
       - 6 * huge = 20-29
       - 4 * huge = 11-20
       - 3 * huge = 5-10
       - 2 * huge + 4 * small = 5-10
       - 已有4个huge不同后2个huge相同：在基础错误率上2-40%错
       - 已有4个huge不同后3个huge相同：在基础错误率上5-70%错
       - 已有4个huge不同后4个huge相同：在基础错误率上全错
       - 已有8个huge不同后2个huge相同：在基础错误率上4-60%错
       - 已有8个huge不同后3个huge相同：在基础错误率上全错
       - 已有4个small不同后2个small相同：在基础错误率上全对
       - 已有4个small不同后3个small相同：在基础错误率上1-20%错
       - 已有4个small不同后4个small相同：在基础错误率上全错
       - 已有8个small不同后2个small相同：在基础错误率上5-60%错
       - 已有8个small不同后3个small相同：在基础错误率上全错
       - 相同设置也会有5%上下浮动
     - Hugo / small
       - Latency 15s: huge
       - Latency 0.1s: small
       - 数量相同，small比hugo少错5-10bit
   - Throughout
   - 0-30, 40-50突变，较为合理(基础错误率30%全错多少有点离谱)

### 7 HV POWER MONITOR
1. 具体说明书中的USB powered device (mouse, keyboard, etc.)部分
2. 硬件：
   - 功耗仪的USBA口-终端的USBA口
   - 功耗仪的USBB口（正面）-电脑的USBA口（右边）：以保证USB供电为5V
   - 功耗仪的USBB口（背面）-转接器
   - 功耗仪的圆孔（背面）-电源
   - 结论：电脑被插满了，就连鼠标也没地方用了
3. 软件：
   - Set Vout：5V
   - VOLTAGE SOURCE: USB
   - DISPLAYED CHANNELS: 
     - Main
     - USB
   - USB PASSTHROUGH：On
   - DISPLAYED MEASUREMENTS：全勾
4. set capture triggers：
   - Stop: after N s
5. 运行：
   - 设置成功了之后插上即可供电
   - 功耗软件里的RUN只是开始测量而非开始供电
   - CCLoRa与Legacy LoRaWAN必须同一次测量，否则当时供电的电流电压不同，计算出的功率最低值也不同
6. 计算
   - 从pt文件导出csv时必须连接Monitor且Vout enable，USB PASSTHROUGH：On，否则数据文件中Vout为负值 
   - Main Avg Voltage (V)
   - USB Avg Current (mA)