# STS测试编译参考文档

本目录包含基于strongSwan库和STS代码编写测试的完整参考文档。

## 📚 文档列表

### 1. STS_TEST_README.md (6.8KB)
**文档索引和总览**
- 所有文档的说明和使用场景
- 快速命令参考
- 学习路径建议
- FAQ常见问题

**推荐：** 先阅读此文档了解整体结构

---

### 2. STS_TEST_COMPILATION_GUIDE.md (16KB) ⭐⭐⭐⭐⭐
**完整详细的编译指南**
- 文件结构要求
- 头文件包含规则
- 编译选项详解（每个选项的作用和必要性）
- 链接选项详解
- 6个常见错误及解决方案
- 完整代码示例
- 检查清单
- 调试技巧

**推荐：** 遇到编译问题时详细查阅

---

### 3. QUICK_REFERENCE.md (4.0KB) ⭐⭐⭐⭐
**快速参考卡片**
- 3步快速开始
- 最小代码模板
- 5个最常见错误
- 3个必须记住的点
- 快速调试命令

**推荐：** 打印出来或在另一个屏幕打开，随时查阅

---

## 🎯 核心要点

### 必须记住的3个点

1. **config.h包含方式**
   ```bash
   -include $BUILD_DIR/config.h
   ```

2. **库文件位置**
   ```bash
   src/libstrongswan/.libs/
   src/libcharon/.libs/
   ```

3. **运行时环境**
   ```bash
   export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
   ```

---

## 🚀 快速开始

```bash
# 1. 查看快速参考
cat ref/QUICK_REFERENCE.md

# 2. 运行测试框架
./run_my_learning_test.sh

# 3. 遇到问题查看完整指南
cat ref/STS_TEST_COMPILATION_GUIDE.md
```

---

## 📖 推荐阅读顺序

### 新手入门
1. `STS_TEST_README.md` - 了解文档结构
2. `QUICK_REFERENCE.md` - 快速上手
3. 实践：运行测试框架
4. `STS_TEST_COMPILATION_GUIDE.md` - 深入理解

### 遇到问题
1. `QUICK_REFERENCE.md` - 5个最常见错误
2. `STS_TEST_COMPILATION_GUIDE.md` - 详细排查

---

**创建日期：** 2025-10-15  
**用途：** STS测试编译参考和问题排查
