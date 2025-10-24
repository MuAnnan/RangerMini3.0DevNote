# 概述

该笔记中参考的文档:

ranger_ros2 (Github) (使用 ROS2 控制小车): https://github.com/agilexrobotics/ranger_ros2

其他可能可以参考到的文档:

ugv_sdk (Gtihub) (控制小车的 SDK，ranger_ros2 也是基于该 SDK): https://github.com/westonrobot/ugv_sdk

ugv_sdk 中的 Python 示例代码：https://github.com/westonrobot/ugv_sdk/blob/main/test/python/test_ranger_robot.py

ranger_ros (Github) (使用 ROS 控制小车): https://github.com/agilexrobotics/ranger_ros





# ranger_ros2 仓库部署

[ranger_ros2](https://github.com/agilexrobotics/ranger_ros2) 仓库实现了用 ROS2 控制小车，下面是它的部署步骤 (可在 Ubuntu22 上部署并运行成功) (原仓库 README.md 部署步骤有略微错误，这里已修改):

1. 安装依赖：

   ```shell
   sudo apt install libasio-dev libboost-all-dev
   ```

2. 创建 workspace 文件夹 和 src 文件夹

3. 进入到 src 文件夹下，将项目克隆下来，进行编译 (这两个项目有备份):

   ```shell
   git clone https://github.com/westonrobot/ugv_sdk.git
   git clone https://github.com/westonrobot/ranger_ros2.git
   cd ..
   colcon build --symlink-install
   ```

4. 配置 CAN-to-USB 适配器

   1. 启动 gs_usb 内核模块（如果已经添加了此模块，则无需再次添加）（好像是写一次就可以了）

      ```shell
      sudo modprobe gs_usb
      ```

   2. 首次使用 ranger_ros2 包时运行以下命令：

      ```shell
      sudo bash ./src/ranger_ros2/ranger_bringup/scripts/setup_can2usb.bash
      ```

   3. 如果不是首次使用 ranger_ros2 包，且每次小车断电重启后要运行以下命令：

      ```shell
      sudo bash ./src/ranger_ros2/ranger_bringup/scripts/bringup_can2usb.bash
      ```

   4. 使用以下命令测试是否连接成功：

      ```shell
      candump can0
      ```



## 在 Jetson 上部署

在进行 `sudo modprobe gs_usb` 时，会遇到如下类似报错：

```bash
modprobe: FATAL: Module gs_usb not found in directory /lib/modules/5.15.122-tegra
```



https://github.com/agilexrobotics/ranger_ros2/issues/16

参考一个问答帖

在该贴中，遇到了同样的报错，该报错出现在 Jetpack 6 上，而 Jetpack 5.1.2 上却运行良好。

这个人做的是：

1. 下载 Jetpack 5.1.2 的 defconfig (已有)；打开它的 defconfig 文件，在 `~/Downloads/jetson_35_4_1_public_sources/Linux_for_Tegra/source/public/kernel/kernel-5.10/arch/arm64/configs/defconfig` 中（该文件也有提供直接下载）
2. 在文件中搜索，查看 Jetpack 6 中缺失的模块是否存在于 

按照开发者指南同步 Jetpack 6.0 DP 的内核源代码：

```bash
cd ~/nvidia/nvidia_sdk/JetPack_6.0_DP_Linux_DP_JETSON_ORIN_NANO_TARGETS/Linux_for_Tegra/source
./source_sync.sh -k -t jetson_36.2
```

打开 defconfig 文件

```bash
~/nvidia/nvidia_sdk/JetPack_6.0_DP_Linux_DP_JETSON_ORIN_NANO_TARGETS/Linux_for_Tegra/source/kernel/kernel-jammy-src/arch/arm64/configs/defconfig
```

检查 Jetpack 5.1.2 中可用的模块是否也存在于 Jetpack 6.0 中。如果不存在，就在文件底部添加配置并保存。

然后继续构建 Jetson Linux  内核，按照下面的链接：

https://docs.nvidia.com/jetson/archives/r36.2/DeveloperGuide/SD/Kernel/KernelCustomization.html#building-the-jetson-linux-kernel

```bash
cd <install-path>/Linux_for_Tegra/source
./generic_rt_build.sh "enable"
export CROSS_COMPILE=<toolchain-path>/bin/aarch64-buildroot-linux-gnu-
make -C kernel
export INSTALL_MOD_PATH=<install-path>/Linux_for_Tegra/rootfs/
sudo -E make install -C kernel
cp kernel/kernel-jammy-src/arch/arm64/boot/Image \<install-path>/Linux_for_Tegra/kernel/Image
```

然后继续进行 Jetson 的烧录：

https://docs.nvidia.com/jetson/archives/r36.2/DeveloperGuide/SD/FlashingSupport.html

```bash
cd ~/nvidia/nvidia_sdk/JetPack_6.0_DP_Linux_DP_JETSON_ORIN_NANO_TARGETS/Linux_for_Tegra
sudo tools/l4t_flash_prerequisites.sh
使用跳线连接将 Jetson 设置为恢复模式？
```





参考的文档:

https://forums.developer.nvidia.com/t/missing-gs-usb-kernel-module-for-jetpack-6/275287/7









# 启动 ranger mini v3 节点

除第一次外，之后的每次运行都要使用以下命令配置 CAN-to-USB 适配器（包括仅拔线):

```shell
# 进入该 workspace 下
sudo bash ./src/ranger_ros2/ranger_bringup/scripts/bringup_can2usb.bash  # 这里原仓库 README.md 中路径缺少一个 .
candump can0  # 测试是否连接成功
```

CAN-to-USB 适配器配置成功后，使用以下命令启动 ranger mini v3 小车的节点:

```bash
ros2 launch ranger_bringup ranger_mini_v3.launch.xml  # 这里原仓库 README.md 中缺少 .xml
```





# 通信控制 ranger mini v3 节点

在另一个终端中可以使用以下话题命令控制小车:

```shell
source install/setup.bash  # 在该 workspace 下
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.3}}"
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.3}}"
```

其中 linear (线速度)，x 是向前进，y 是右走。angular (线速度) 控制转弯前进。

