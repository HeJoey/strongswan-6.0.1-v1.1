# STS测试文档索引

## 📚 文档说明

本目录包含了基于strongSwan库和STS代码编写测试的完整指南和参考文档。

---

## 📖 文档列表

### 1. 完整编译指南 ⭐⭐⭐⭐⭐
**文件：** `STS_TEST_COMPILATION_GUIDE.md`

**适用场景：**
- 第一次编写STS测试
- 遇到编译错误需要详细排查
- 需要理解每个编译选项的含义
- 作为完整参考文档

**内容包括：**
- ✅ 文件结构要求
- ✅ 头文件包含规则
- ✅ 编译选项详解（每个选项的作用）
- ✅ 链接选项详解
- ✅ 常见错误及解决方案（6个最常见错误）
- ✅ 完整示例代码
- ✅ 检查清单
- ✅ 调试技巧

**推荐阅读顺序：**
1. 先看"概述"和"核心原则"
2. 再看"常见错误及解决方案"
3. 最后看"完整示例"

---

### 2. 快速参考卡片 ⭐⭐⭐⭐
**文件：** `QUICK_REFERENCE.md`

**适用场景：**
- 快速查找编译命令
- 忘记某个关键配置
- 需要最小代码模板
- 快速排查常见错误

**内容包括：**
- ✅ 3步快速开始
- ✅ 最小代码模板
- ✅ 5个最常见错误
- ✅ 3个必须记住的点
- ✅ 快速调试命令

**推荐使用方式：**
- 打印出来放在手边
- 或者在另一个屏幕上打开
- 编译时随时查阅

---

### 3. 测试框架代码 ⭐⭐⭐⭐⭐
**文件：** `src/libcharon/sa/ikev2/tasks/my_learning_test.c`

**适用场景：**
- 学习如何编写测试
- 作为新测试的起点
- 理解测试结构

**特点：**
- ✅ 可以直接编译运行
- ✅ 包含详细注释和提示
- ✅ 有示例代码可以取消注释
- ✅ 提供5个测试函数框架

**使用方法：**
```bash
# 编译
./compile_my_learning_test.sh

# 运行
./run_my_learning_test.sh
```

---

### 4. 编译脚本 ⭐⭐⭐⭐
**文件：** `compile_my_learning_test.sh`

**适用场景：**
- 编译测试框架
- 作为新编译脚本的模板

**特点：**
- ✅ 使用与成功测试相同的配置
- ✅ 包含详细的错误检查
- ✅ 有颜色输出便于查看

---

### 5. 运行脚本 ⭐⭐⭐
**文件：** `run_my_learning_test.sh`

**适用场景：**
- 运行编译好的测试
- 自动设置环境变量

**特点：**
- ✅ 自动设置LD_LIBRARY_PATH
- ✅ 自动设置PLUGINS_DIR
- ✅ 简化运行流程

---

## 🎯 使用流程

### 新手入门流程

```
1. 阅读 QUICK_REFERENCE.md
   ↓
2. 运行测试框架 ./run_my_learning_test.sh
   ↓
3. 查看 my_learning_test.c 代码
   ↓
4. 取消注释示例代码，重新编译运行
   ↓
5. 遇到问题查 STS_TEST_COMPILATION_GUIDE.md
   ↓
6. 逐步添加自己的测试代码
```

### 遇到问题时的查找流程

```
遇到编译/运行问题
   ↓
先查 QUICK_REFERENCE.md 的"5个最常见错误"
   ↓
如果没找到解决方案
   ↓
查 STS_TEST_COMPILATION_GUIDE.md 的"常见错误及解决方案"
   ↓
如果还没解决
   ↓
查 STS_TEST_COMPILATION_GUIDE.md 的"调试技巧"
```

---

## 📋 快速命令参考

### 编译和运行测试框架
```bash
# 编译
./compile_my_learning_test.sh

# 运行
./run_my_learning_test.sh
```

### 编译和运行其他现有测试
```bash
# 使用统一的编译脚本
./run_sts_tests_fixed.sh

# 选择要运行的测试
# 1) 单元测试
# 2) 协议流程测试
# 3) 状态转换测试
# 4) M1任务专项测试
# 5) M2任务专项测试
```

### 检查环境
```bash
# 检查config.h
ls -la build/config.h

# 检查库文件
ls -la src/libstrongswan/.libs/libstrongswan.so*
ls -la src/libcharon/.libs/libcharon.so*

# 如果库文件不存在，编译strongSwan
make -j4
```

---

## 🔑 关键要点总结

### 必须记住的3个点

1. **config.h包含方式**
   ```bash
   -include $BUILD_DIR/config.h  # 使用-include选项
   ```

2. **库文件位置**
   ```bash
   src/libstrongswan/.libs/  # 注意.libs目录
   src/libcharon/.libs/
   ```

3. **运行时环境**
   ```bash
   export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
   ```

### 文件位置要求

```
测试文件必须在：
src/libcharon/sa/ikev2/tasks/your_test.c

编译时需要包含：
- your_test.c
- sts_state_machine_enhanced.c
- pqc_test_data.c
```

### 头文件包含顺序

```c
// 1. STS头文件
#include "sts_state_machine_enhanced.h"

// 2. strongSwan库头文件
#include <library.h>
#include <plugins/plugin_loader.h>

// 3. 标准C库头文件
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

---

## 🎓 学习资源

### 示例代码参考

1. **简单测试框架**
   - `src/libcharon/sa/ikev2/tasks/my_learning_test.c`
   - 适合初学者

2. **完整协议测试**
   - `src/libcharon/sa/ikev2/tasks/sts_protocol_flow_test.c`
   - 包含9个测试场景
   - 适合学习高级用法

3. **M1/M2/M3专项测试**
   - `src/libcharon/sa/ikev2/tasks/sts_m1_task_test.c`
   - `src/libcharon/sa/ikev2/tasks/sts_m2_task_test.c`
   - `src/libcharon/sa/ikev2/tasks/sts_m3_task_test.c`
   - 学习单个消息的详细测试

### 编译脚本参考

1. **简单编译脚本**
   - `compile_my_learning_test.sh`
   - 适合单个测试文件

2. **完整编译脚本**
   - `run_sts_tests_fixed.sh`
   - 适合多个测试文件
   - 包含菜单选择

---

## 🐛 常见问题FAQ

### Q1: 编译时提示找不到config.h
**A:** 运行 `./configure` 生成配置文件

### Q2: 链接时找不到libstrongswan
**A:** 运行 `make -j4` 编译strongSwan库

### Q3: 运行时找不到共享库
**A:** 设置环境变量：
```bash
export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
```

### Q4: 如何创建新的测试文件
**A:** 
1. 复制 `my_learning_test.c` 为新文件名
2. 复制 `compile_my_learning_test.sh` 并修改文件名
3. 复制 `run_my_learning_test.sh` 并修改文件名

### Q5: 测试框架运行成功但没有测试结果
**A:** 这是正常的，需要取消注释示例代码或添加自己的测试代码

---

## 📞 获取帮助

### 查找顺序

1. **快速问题** → 查看 `QUICK_REFERENCE.md`
2. **详细问题** → 查看 `STS_TEST_COMPILATION_GUIDE.md`
3. **代码示例** → 查看 `my_learning_test.c`
4. **高级用法** → 查看 `sts_protocol_flow_test.c`

---

## 📝 更新日志

### 版本 1.0 (2025-10-15)
- ✅ 创建完整编译指南
- ✅ 创建快速参考卡片
- ✅ 创建测试框架代码
- ✅ 创建编译和运行脚本
- ✅ 验证所有代码可以成功编译运行

---

## 🎉 总结

现在你有了：

1. ✅ **完整的编译指南** - 详细说明每个步骤
2. ✅ **快速参考卡片** - 随时查阅关键信息
3. ✅ **可工作的测试框架** - 立即开始编写测试
4. ✅ **编译和运行脚本** - 自动化编译流程
5. ✅ **示例代码** - 学习最佳实践

**开始你的STS测试之旅吧！** 🚀

---

**最后更新：** 2025-10-15  
**维护者：** STS测试框架开发团队
