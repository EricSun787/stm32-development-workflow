# STM32 Development Workflow

用于 STM32 固件开发的 Claude Code Skill，基于 STM32CubeCLT 工具链。

## 简介

本 Skill 提供 STM32 嵌入式开发的专业指导，无需依赖 Keil MDK 或 STM32CubeIDE。涵盖从工具链安装到命令行固件烧录的完整流程。

**支持 MCU：** STM32F1、STM32F4、STM32H7 系列（及兼容型号）

## 使用场景

- 搭建 STM32CubeCLT 开发环境
- 为 STM32 项目创建构建脚本
- 配置 HAL 库和编译器选项
- 排查编译和链接错误
- 使用命令行通过 ST-Link 烧录固件
- 了解项目结构和启动文件

## 调用方式

在请求中提及 STM32 开发：

- "帮我搭建一个 STM32 项目"
- "如何不用 IDE 构建 STM32 固件？"
- "stm32 构建脚本"
- "stm32 烧录编程"
- "stm32 cubeclt 配置"

## 能力范围

### 1. 工具链配置
- STM32CubeCLT 安装指导
- 环境变量配置
- Windows/Unix 路径设置

### 2. 项目结构
- 推荐的目录布局
- HAL 库组织方式
- CMSIS 集成方法

### 3. 构建配置
- HAL 模块选择（hal_conf.h）
- 编译器标志和 MCU 选项
- 链接器脚本配置
- GCC ARM 工具链选项

### 4. 构建自动化
- Shell 脚本模板
- Makefile 示例
- CI/CD 集成方案

### 5. 烧录编程
- ST-Link 连接验证
- 固件升级流程
- STM32CubeProgrammer CLI 用法
- SWD 编程命令

### 6. 故障排查
常见错误及解决方案：
- HAL 模块未定义错误
- 缺少系统文件
- 链接器脚本问题
- 时钟配置不匹配

## 示例工作流

```
用户："帮我创建一个 STM32F4 构建脚本"

Skill 将提供：
1. 完整的 build.sh 模板
2. HAL 配置指导
3. 编译器标志建议
4. 烧录命令示例
```

## 环境要求

- 已安装 STM32CubeCLT
- ST-Link 调试器硬件
- 目标 STM32 开发板

## 输出格式

回复内容包括：
- 可直接使用的 shell 脚本
- 带解释的代码片段
- 分步操作流程
- 故障排查对照表

## 作者

**EricSun**

## 版本

1.0.0

## 许可证

MIT
