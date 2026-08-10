# 本分支记录在幻14Air（GA403WW）上安装fedora44 KDE并配置个人使用环境
## 安装fedora
这个不用记了，用ventoy启动然后安装就行，要进BIOS关掉安全启动
## 更改镜像源为阿里云
```
bash <(curl -sSL https://linuxmirrors.cn/main.sh)
```
选择阿里云镜像，然后不要跳过系统更新，让它更新一次系统<br>
## 安装输入法fcitx5和雾凇拼音
```
sudo dnf install fcitx5 fcitx5-qt fcitx5-gtk fcitx5-chinese-addons fcitx5-configtool fcitx5-rime
```
```
sudo dnf install librime-lua
```
打开设置-Keyboard-Visual Keyboard，选择Fcitx 5 Wayland Launcher（Experimental）并应用。<br>
接下来安装雾凇拼音，右键fcitx，点击input configuration，在右边搜rime并添加至左边，下载雾凇拼音的压缩包https://mirror.nju.edu.cn/github-release/iDvel/rime-ice/LatestRelease/full.zip
，访问~/.local/share/fcitx5/rime文件夹，把里面的东西清空，然后解压压缩包，把压缩包的东西放进去，然后重启fcitx。

## 安装chrome

## 安装Howdy
先手动安装 dlib
```
# 安装编译工具和依赖
sudo dnf install cmake gcc-c++ python3-devel python3-pip  -y
# 从源码编译安装dlib
pip3 install --user --no-cache-dir --no-binary dlib dlib
# 验证dlib是否安装成功
ls -la ~/.local/lib/python3.14/site-packages/dlib/
# 创建软链接
sudo ln -sf ~/.local/lib/python3.14/site-packages/dlib/_dlib_pybind11*.so /usr/lib64/python3.14/site-packages/
```
接着安装face_recognition、numpy、opencv-python
```
# 使用 pip 安装 face_recognition
pip3 install --user face_recognition
# 安装numpy
pip3 install --user numpy
# 安装opencv
pip3 install --user opencv-python
# 创建numpy软链接
sudo ln -sf ~/.local/lib/python3.14/site-packages/numpy /usr/lib64/python3.14/site-packages/
```
修改 Howdy 的依赖检查（强制安装）
```
# 下载 Howdy 的 RPM 包
sudo dnf download howdy --destdir=/tmp

# 强制安装（忽略依赖）
cd /tmp
sudo rpm -ivh --nodeps howdy-*.x86_64.rpm
```
创建软链接让 Howdy 能找到 dlib
```
# 确认 Python 版本
python3 --version

# 假设是 Python 3.14
sudo ln -sf ~/.local/lib/python3.14/site-packages/dlib /usr/lib64/python3.14/site-packages/
sudo ln -sf ~/.local/lib/python3.14/site-packages/face_recognition /usr/lib64/python3.14/site-packages/
sudo ln -sf ~/.local/lib/python3.14/site-packages/face_recognition_models /usr/lib64/python3.14/site-packages/
```


接下来配置摄像头
先列出所有摄像头
```
ls -la /dev/video*
```
查看每个设备支持的格式
```
v4l2-ctl -d /dev/video0 --list-formats-ext
v4l2-ctl -d /dev/video1 --list-formats-ext
v4l2-ctl -d /dev/video2 --list-formats-ext
```
如果输出中只有 GREY（8-bit Grayscale）或 Y8 → 这就是红外摄像头（Windows Hello 用的）。<br>

也可以用 ffplay 直接预览画面来确认，黑白的那个就是红外：
```
ffplay /dev/video0   # 彩色画面
ffplay /dev/video2   # 红外（灰度）画面
```
确认摄像头后修改文件
```
# 编辑配置文件
sudo nano /etc/howdy/config.ini
```
找到 [video] 部分，设置你的红外摄像头（/dev/video2）：
```
[video]
device_path = /dev/video2
frame_width = 640
frame_height = 400
recording_plugin = opencv
```
下载howdy数据文件
```
# 创建目录
sudo mkdir -p /usr/share/howdy/models

# 下载模型文件
cd /tmp
sudo wget -O mmod_human_face_detector.dat.bz2 https://github.com/davisking/dlib-models/raw/master/mmod_human_face_detector.dat.bz2
sudo wget -O shape_predictor_5_face_landmarks.dat.bz2 https://github.com/davisking/dlib-models/raw/master/shape_predictor_5_face_landmarks.dat.bz2

# 解压
sudo bunzip2 -f mmod_human_face_detector.dat.bz2
sudo bunzip2 -f shape_predictor_5_face_landmarks.dat.bz2

# 移动到 Howdy 模型目录
sudo mv mmod_human_face_detector.dat /usr/share/howdy/models/
sudo mv shape_predictor_5_face_landmarks.dat /usr/share/howdy/models/

# 创建软链接（让 Howdy 能找到）
sudo ln -sf /usr/share/howdy/models /usr/share/howdy/dlib-data

# 补充一个缺失的模型
sudo wget -O dlib_face_recognition_resnet_model_v1.dat https://github.com/ageitgey/face_recognition_models/raw/master/face_recognition_models/models/dlib_face_recognition_resnet_model_v1.dat

# 移动到正确的位置
sudo mv dlib_face_recognition_resnet_model_v1.dat /usr/share/howdy/models/

#验证所有模型文件
ls -la /usr/share/howdy/models/
```


录入人脸
```
sudo howdy add
```
录入后修改pam.d的文件
```
# 1. 备份原文件
sudo cp /etc/pam.d/kde /etc/pam.d/kde.bak

# 2. 编辑文件
sudo nano /etc/pam.d/kde
```
在第一行添加
```
auth        sufficient      pam_howdy.so
```
同理可以修改pam.d目录下的sudo

然后在pam.d下新建plasmalogin文件夹，粘贴以下内容
```
#%PAM-1.0
auth        sufficient      pam_howdy.so
auth        include         system-auth
account     include         system-auth
password    include         system-auth
session     include         system-auth
```
以上修改完后重启，开机登录时按一下enter看看也没有扫脸



## 安装DisplayLink驱动
接下来安装一下displaylink驱动，扩展坞需要。<br>
驱动暂时不支持7.0以上的内核，先切到旧的6系内核，让grub默认选择旧内核启动
```
#查看电脑内都有哪些内核
sudo grubby --info=ALL | grep -E "^index=|kernel="
```
输出示例：
```
index=0
kernel="/boot/vmlinuz-7.1.4-204.fc44.x86_64"
index=1
kernel="/boot/vmlinuz-7.0.14-201.fc44.x86_64"
index=2
kernel="/boot/vmlinuz-6.19.10-300.fc44.x86_64"
```
找到你要设置的内核对应的 index= 编号，然后执行（假设你想设置 6.19.10 为默认，其索引为 2）：
```
sudo grubby --set-default-index=2
```
验证设置
```
sudo grubby --default-index
sudo grubby --default-kernel
```
重启后生效

重启完成后来安装displaylink驱动，访问https://github.com/displaylink-rpm/displaylink-rpm/releases
，下载fedora44 x86对应的rpm包<br>
下载后安装（假设你把rpm包下载到了Downloads目录里）
```
cd ~/Downloads
sudo dnf install ./fedora-44-displaylink-*.rpm
```
安装后检查
```
# 查看服务状态
sudo systemctl status displaylink-driver.service

# 如果服务没启动，手动启动
sudo systemctl start displaylink-driver.service
```
## 安装steam
```
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm -y

sudo dnf install steam -y
```


## 安装Watt Toolkit
访问https://github.com/BeyondDimension/SteamTools/releases
，下载后缀为tgz的文件，解压放到你想要的地方，然后双击steam++.sh启动watt toolkit，配置加速项加速<br>
其中steam的加速是要导入证书的，但是watt toolkit官方给的教程是错的，他让你去Chrome内核的浏览器里导入，但是steam的浏览器是完全独立于chrome的。<br>
正确的做法是进到steam浏览器里面导入，随便打开一个游戏，shift+tab打开steam界面，点击下面的指南针图标打开网页浏览器，然后在地址栏输入
```
chrome://settings/security
```
打开chrome设置的安全界面，下滑找到Manage certificates，点击之后找到Authorities，点击，然后找到import，然后找到以下目录（根据实际情况变通/home/gcross/.local/share/Steam++/Plugins/Accelerator/），选择后缀文件名为cer的证书然后导入即可

## 安装asusctl
启用 COPR 仓库并更新
```
sudo dnf copr enable lukenukem/asus-linux
sudo dnf update --refresh
```
安装核心工具包
```
sudo dnf install asusctl supergfxctl rog-control-center
```
启动并启用后台服务
```
sudo systemctl daemon-reload
sudo systemctl enable --now asusd.service
sudo systemctl enable supergfxd.service
```
## 安装wine
```
sudo dnf install wine
```
```
#添加32位支持
sudo dnf install wine.i686
```
安装完之后运行wine --version检查，如果返回版本号，则安装成功
## 添加wine中文环境启动脚本
如果你像我一样用的英语系统语言，则需要配置一个启动脚本，强制以全中文环境启动，否则某些GalGame会报错
```
#创建wine-zh脚本
nano ~/bin/wine-zh
```
脚本内容如下
```
export LANG=zh_CN.UTF-8
export LC_ALL=zh_CN.UTF-8
export WINEPREFIX="$HOME/.wine"
export WINEARCH="win64"
export DISPLAY=:0
export PULSE_SERVER=unix:${XDG_RUNTIME_DIR}/pulse/native

# 关键：强制 Wine 使用 UTF-8 处理文件路径
export WINEFILEPATH="UTF-8"

# 设置日志路径
LOG_DIR="$HOME/.wine/logs"
mkdir -p "$LOG_DIR"
LOG_FILE="$LOG_DIR/wine-zh-$(date +%Y%m%d_%H%M%S).log"

# 清理旧的 Wine 服务（避免冲突）
wineserver -k 2>/dev/null
sleep 0.5

# 显示启动信息
echo "=========================================" | tee -a "$LOG_FILE"
echo "Wine 启动时间: $(date)" | tee -a "$LOG_FILE"
echo "运行的命令: wine $@" | tee -a "$LOG_FILE"
echo "日志文件: $LOG_FILE" | tee -a "$LOG_FILE"
echo "=========================================" | tee -a "$LOG_FILE"

# 运行程序并记录日志
wine "$@" 2>&1 | tee -a "$LOG_FILE"
```
win+x退出，记得保存<br>
可以找个游戏测试一下

```
~/bin/wine-zh 游戏.exe
```
可以将脚本做进右键菜单里

```
#创建应用条目（用于文件关联）
cat > ~/.local/share/applications/wine-zh.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Wine (中文环境)
Comment=用 Wine 中文环境运行 Windows 程序
Exec=/home/gcross/bin/wine-zh %f
Icon=wine
MimeType=application/x-ms-dos-executable;application/x-msi;application/x-ms-shortcut;application/x-bat;
StartupNotify=true
NoDisplay=false
EOF
```
```
#创建 Dolphin 右键服务菜单
mkdir -p ~/.local/share/kio/servicemenus
cat > ~/.local/share/kio/servicemenus/run-with-wine.desktop << 'EOF'
[Desktop Entry]
Type=Service
ServiceTypes=KonqPopupMenu/Plugin
MimeType=application/x-ms-dos-executable;application/x-msi;application/x-ms-shortcut;application/x-bat;
Actions=run-with-wine
X-KDE-Priority=TopLevel

[Desktop Action run-with-wine]
Name=用 Wine 中文环境运行
Icon=wine
Exec=/home/gcross/bin/wine-zh %f
EOF
```
⚠️关键：服务菜单文件必须有执行权限
```
chmod 755 ~/.local/share/kio/servicemenus/run-with-wine.desktop
```

