# STS测试编译快速参考卡片

## 🚀 快速开始（3步）

### 1️⃣ 创建测试文件
```bash
# 位置必须正确
src/libcharon/sa/ikev2/tasks/your_test.c
```

### 2️⃣ 编译
```bash
./compile_your_test.sh
```

### 3️⃣ 运行
```bash
./run_your_test.sh
```

---

## 📝 测试文件模板（最小版）

```c
#include "sts_state_machine_enhanced.h"
#include <library.h>
#include <stdio.h>

int main(void) {
    // 初始化
    if (!library_init(NULL, "test")) return 1;
    
    // 你的测试代码
    sts_state_machine_enhanced_t *sm = 
        sts_state_machine_enhanced_create(NULL, TRUE);
    
    if (sm) {
        printf("✅ 测试成功\n");
        sm->destroy(sm);
    }
    
    // 清理
    library_deinit();
    return 0;
}
```

---

## 🔧 编译脚本模板（最小版）

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
BUILD_DIR="$SCRIPT_DIR/build"
SOURCE_DIR="$SCRIPT_DIR/src/libcharon/sa/ikev2/tasks"

gcc -include $BUILD_DIR/config.h \
    -I$BUILD_DIR \
    -I$SCRIPT_DIR/src/libcharon \
    -I$SCRIPT_DIR/src/libstrongswan \
    -I$SCRIPT_DIR/src/libcharon/sa/ikev2/tasks \
    -DHAVE_CONFIG_H=1 \
    -o your_test \
    "$SOURCE_DIR/your_test.c" \
    "$SOURCE_DIR/sts_state_machine_enhanced.c" \
    "$SOURCE_DIR/pqc_test_data.c" \
    -L$SCRIPT_DIR/src/libstrongswan/.libs \
    -L$SCRIPT_DIR/src/libcharon/.libs \
    -lstrongswan -lcharon -lm -lpthread -ldl
```

---

## 🏃 运行脚本模板（最小版）

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

export LD_LIBRARY_PATH="$SCRIPT_DIR/src/libstrongswan/.libs:$SCRIPT_DIR/src/libcharon/.libs:$LD_LIBRARY_PATH"
export PLUGINS_DIR="$SCRIPT_DIR/src/libstrongswan/plugins"

./your_test
```

---

## ⚠️ 5个最常见错误

### 1. config.h not included
```bash
# 解决：添加这个选项
-include $BUILD_DIR/config.h
```

### 2. cannot find -lstrongswan
```bash
# 解决：检查库文件
ls -la src/libstrongswan/.libs/libstrongswan.so*
# 如果不存在，运行：make -j4
```

### 3. error while loading shared libraries
```bash
# 解决：设置环境变量
export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
```

### 4. 头文件找不到
```bash
# 解决：检查文件位置
# 必须在：src/libcharon/sa/ikev2/tasks/
```

### 5. incompatible pointer type
```c
// 错误：
sts_state_machine_enhanced_create(test_data, TRUE);

// 正确：
sts_state_machine_enhanced_create(NULL, TRUE);
```

---

## 🎯 3个必须记住的点

### 1. config.h包含方式
```bash
✅ -include $BUILD_DIR/config.h
❌ -DHAVE_CONFIG_H
❌ #include "config.h"
```

### 2. 库文件位置
```bash
✅ src/libstrongswan/.libs/
❌ src/libstrongswan/
❌ /usr/lib/
```

### 3. 运行时环境
```bash
✅ export LD_LIBRARY_PATH="src/libstrongswan/.libs:..."
❌ 直接运行 ./test
```

---

## 📋 编译前检查清单

- [ ] 测试文件在 `src/libcharon/sa/ikev2/tasks/`
- [ ] `build/config.h` 存在
- [ ] `.libs/` 目录存在（库已编译）
- [ ] 编译脚本有执行权限 `chmod +x`
- [ ] 使用 `-include` 包含config.h
- [ ] 包含3个源文件（test + state_machine + test_data）
- [ ] 设置 `LD_LIBRARY_PATH`

---

## 🔍 快速调试命令

```bash
# 检查config.h
ls -la build/config.h

# 检查库文件
ls -la src/libstrongswan/.libs/libstrongswan.so*
ls -la src/libcharon/.libs/libcharon.so*

# 检查符号
nm src/libstrongswan/.libs/libstrongswan.so | grep library_init

# 查看依赖
ldd ./your_test

# 重新编译strongSwan
make clean && make -j4
```

---

## 📖 完整文档

详细说明请查看：`STS_TEST_COMPILATION_GUIDE.md`

---

## 💡 学习路径

1. ✅ 运行现有测试框架 `./run_my_learning_test.sh`
2. ✅ 取消注释示例代码
3. ✅ 添加简单测试（创建状态机）
4. ✅ 添加M1消息测试
5. ✅ 添加M2消息测试
6. ✅ 添加完整握手测试
7. ✅ 参考 `sts_protocol_flow_test.c` 学习高级用法

---

**记住：** 遇到问题先查这个快速参考，再查完整指南！
