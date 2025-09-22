# 🛠️ Cotrust G101  U-Boot 编译指南

------

## 📦 1. 安装依赖包

在 Ubuntu 22.04 环境中，先更新系统并安装必要的软件包：

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y \
  build-essential \
  gcc-arm-linux-gnueabihf \
  bison flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
  udev dosfstools uuid-runtime git-lfs device-tree-compiler python3 \
  python-is-python3 fdisk bc debhelper \
  python3-pyelftools python3-setuptools python3-distutils python3-pkg-resources \
  swig libfdt-dev libpython3-dev
```

------

## 📁 2. 获取代码

使用 `git` 克隆 U-Boot 项目源码，并切换到对应分支（如有）：
```shell
git clone https://github.com/evtest-hash/cotrust-t113-u-boot.git
cd cotrust-t113-u-boot
```


## 🔧 3. 设置交叉编译环境变量

U-Boot 需要使用交叉编译器进行编译：

```bash
export CROSS_COMPILE=arm-linux-gnueabihf-
export ARCH=arm
```

------

## 🧹 4. 清理旧的构建结果（可选）

为确保干净的编译环境，可以执行如下命令清除旧的构建缓存：

```bash
make distclean
```

------

## ⚙️ 5. 配置并编译

使用 Cotrust G101 的默认配置开始编译：

```bash
make cotrust_g101_defconfig
make -j$(nproc)
```

其中 `-j$(nproc)` 表示使用当前主机所有 CPU 核心并行编译。

------

## 📦 6. 编译输出

编译成功后，U-Boot 可执行镜像一般位于项目根目录下：

```
u-boot-sunxi-with-spl.bin
```


------



