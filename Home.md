# ROS 安装与使用指南

## 安装 ROS

### 引用链接
* [机器人操作系统 ROS 的安装心得以及 rosdep 问题的处理（B站视频）](https://www.bilibili.com/video/BV1aP41137k9/?spm_id_from=333.1007.top_right_bar_window_history.content.click&vd_source=a96192589d92f9a7add9510be4b7d687)
* [ROS 官方安装指南](http://wiki.ros.org/noetic/Installation/Ubuntu)

### 安装步骤
1. 在完成 1.5 步骤后，运行以下命令启动 ROS 核心：  
  ```bash
  roscore
  ```



### 1. 官方软件安装
[官方软件库](https://index.ros.org/packages/)  

![image](https://github.com/user-attachments/assets/a483ea3c-1903-4b63-ad55-dc292fd03474)  

选择noetic（版本）和软件名
  ```bash
  sudo apt install ros-noetic-软件名
  ```

#### 小乌龟模拟器
```bash
sudo apt install ros-noetic-turtlesim
rosrun turtlesim turtlesim_node
```

#### 控制工具
```bash
sudo apt install ros-noetic-rqt-robot-steering
rosrun rqt_robot_steering rqt_robot_steering
```

## 2. git安装ros软件
### Catkin 工作空间目录结构

典型的 Catkin 工作空间结构如下：

```
catkin_ws/
├── src/         # 源代码目录，存放所有 ROS 包
├── build/       # 构建时生成的中间文件
└── devel/       # 构建完成后生成的开发环境
```

### catkin_make 工作机制
1. 扫描 src 目录  
   catkin_make 会自动扫描 catkin_ws/src 中的所有 ROS 包，并根据其依赖关系进行编译。
2. 生成 build 和 devel 目录  
   * **build/**: 存放编译过程中产生的临时文件  
   * **devel/**: 存放生成的二进制文件、环境设置脚本等开发环境文件

### 执行路径要求
catkin_make 需要在工作空间的根目录（catkin_ws/）下运行，确保正确找到 src 目录及其内容。

### 从 Git 安装一个包的流程

示例：仿真系统安装

1. 新建 catkin_ws/src 文件夹，然后运行：  
   ```bash
   git clone https://github.com/6-robot/wpr_simulation/tree/master/scripts
   ```
2. 进入脚本文件夹，运行安装脚本（安装编译所需依赖库）：  
   ```bash
   ./install_for_noetic.sh
   ```
3. 编译：  
   ~/catkin_ws目录下运行catkin_make进行编译

4. 加载工作空间：  
   ```bash
   source ~/catkin_ws/devel/setup.bash
   ```
   提示：  
   source ~/catkin_ws/devel/setup.bash 仅在当前终端有效，需要在同一终端执行。为便于使用，可以将上述命令添加到终端启动脚本中。

### 设置自动加载工作空间

编辑终端启动脚本：
```bash
gedit ~/.bashrc
```

在文件末尾添加以下内容：
```bash
source ~/catkin_ws/devel/setup.bash
```

保存并关闭文件，之后每次启动终端会自动加载工作空间。

## 3. 使用 VSCode
### 安装  
官网下载安装后，安装ros插件，并将 ~/catkin_ws文件夹添加到工作区
### 编译项目
按下 `Ctrl + Shift + B`，选择 `catkin_make.build` 编译。  
若需修改快捷键，可编辑 `tasks.json` 文件，确保如下设置：

```json
"group": {"kind":"build","isDefault": true}
```

### 修复代码无法找到头文件的问题
如果代码提示头文件无法找到，删除 `.vscode/c_cpp_properties.json` 文件后重启 VSCode 即可。

## 4. Terminator 终端管理器

### 安装 Terminator
```bash
sudo apt install terminator
```

### 快捷键操作
* **启动**: `Ctrl + Alt + T`
* **水平分割**: 鼠标右键
* **切换焦点**: `Alt + 方向键`

若快捷键被占用，可以通过以下命令更改输入法快捷键：
```bash
ibus-setup
```

## 5. 创建 ROS 包

在 ROS 中，一个包包含一组节点。以下是创建包的示例：
```bash
catkin_create_pkg 包名 rospy roscpp std_msgs
```

输出示例：
```
Created file 包名/package.xml
Created file 包名/CMakeLists.txt
Created folder 包名/include/包名
Created folder 包名/src
Successfully created files in /home/用户/catkin_ws/src/包名.
```

创建的文件会自动加载到工作空间。

## 常用指令

* **roscd**：进入指定包的目录，例如：  
  ```bash
  roscd 包名
  ```
  查看已安装包的位置：  
  ```bash
  roscd turtlesim
  ```
  系统安装的包位于 `/opt/ros/noetic/share/`，通过 apt 安装的是现成可运行的；而 catkin_ws 中的是源码包，需要自行编译。
