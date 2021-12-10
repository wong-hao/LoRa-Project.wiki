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
   
### 5 Docker
1. [换源](http://testingpai.com/article/1607957866086)
2. - Docker分离模式后台启动 ``docker-compose up -d``
   - 停止后重新启动 ``restart: always``
   - 停止部分容器 ``docker ps -a`` + ``docker stop 容器ID``
   - 停止所有容器 ``docker stop $(docker ps -aq)``
   - 删除所有容器``docker rm $(docker ps -aq)``
   - 查看日志方法：与Debian不同，不通过命令行
     - 显示部分容器日志 ``docker logs -f <container_ID>``
     - 显示所有容器日志  ``docker-compose logs``
    - 更新：shut down the services, run ``docker-compose pull``
    - 容器:
      - 删除：docker rm containerID
      - 启动停止的：docker start containerID
      - 停止：docker stop containerID
    - 镜像:
      - 删除：docker rmi imageID (必须先删除与其绑定的容器)
      - 启动与其绑定的容器：docker run imageID
  3. 常用软件配置
3. - Mysql
    ```
    # Use root/example as user/password credentials
      version: '3.1'

      services:

        db:
          image: mysql
          # image: mysql: 5.7
          command: --default-authentication-plugin=mysql_native_password
          # restart: always
          environment:
            MYSQL_ROOT_PASSWORD: root
          ports:
            - 3306:3306
          volumes:
            - data:/var/lib/mysql
        adminer:
          image: adminer
          # restart: always
          ports:
            - 8080:8080

      volumes:
        data:
    ```
  - EMQX

    ```
      ---
      version: "4.3.10"
      services:
        emqx:
          image: emqx/emqx
          ports:
            - 1883:1883
            - 8081:8081
            - 8083:8083
            - 8084:8084
            - 8883:8883
            - 18083:18083
    ```

  - qbittorrent
  
    ```
    ---
    version: "2.1"
    services:
      qbittorrent:
        image: lscr.io/linuxserver/qbittorrent
        container_name: qbittorrent
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Europe/London
          - WEBUI_PORT=8090
        volumes:
          - /path/to/appdata/config:/config
          - /path/to/downloads:/downloads
        ports:
          - 6881:6881
          - 6881:6881/udp
          - 8090:8090
        restart: unless-stopped
    ```

    - frps
    ```
    ---
    version: "3.1"
    services:
      frps:
        image: snowdreamtech/frps
        container_name: frps
        volumes:
          - /etc/frp/frps.ini:/etc/frp/frps.ini
        restart: always
        network_mode: "host"
    ```

    - rabbitmq
    ```
    ---
    version: "4.3.10"
    services:
      rabbitmq:
        image: rabbitmq:management
        container_name: some-rabbit
        hostname: my-rabbit
        ports:
          - 15672:15672
          - 1883:1883
          - 5672:5672 
          - 15675:15675 
        # restart: unless-stopped
    ```

### 6 Aliyun
**[阿里云服务器配置](https://help.aliyun.com/document_detail/25475.html?spm=a2c4g.11186623.2.14.81c071afVJYuXn#allowRemoteAccess)**
1. ```cpp
   协议类型          端口范围          授权对象
   TCP                1/65535       0.0.0.0/0
   UDP             8080/8080        0.0.0.0/0
   UDP             8000/8000        0.0.0.0/0
   UDP             1700/1700        0.0.0.0/0
   TCP             1883/1883        0.0.0.0/0
   ```
2. ```cpp
   account  password
   admin    admin
   ```
3. Login:
  - [Chirpstack](https://www.chirpstack.io/application-server/use/login/) 
  - 域名解析: ``chirpstack	A	默认	47.110.36.225``，但必须工信部备案
4. [ECS Linux解决SSH会话连接超时问题](https://help.aliyun.com/document_detail/38034.html)

### 7 MQTT broker: rabbitmq
1. [安装1](https://blog.csdn.net/HoloLens/article/details/80059991): 初始用户只有guest，需要手动创建admin
2. [安装2](https://www.xiaoheidiannao.com/215891.html): docker上一步创建的时候指定的admin用户，请确保该用户有访问 vhost “/”的权限
3. 注意重启之mqtt插件可能需要手动重启：观察Management