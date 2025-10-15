# STS测试编译完全指南

## 📋 目录
1. [概述](#概述)
2. [文件结构要求](#文件结构要求)
3. [头文件包含规则](#头文件包含规则)
4. [编译选项详解](#编译选项详解)
5. [链接选项详解](#链接选项详解)
6. [常见错误及解决方案](#常见错误及解决方案)
7. [完整示例](#完整示例)
8. [检查清单](#检查清单)

---

## 概述

基于strongSwan库和现有STS代码编写测试时，必须严格遵循特定的编译配置。本文档总结了所有关键要点，避免重复出错。

### 核心原则
- ✅ 使用与现有成功测试相同的编译配置
- ✅ 正确包含config.h配置文件
- ✅ 设置正确的头文件搜索路径
- ✅ 链接正确的strongSwan库文件
- ✅ 设置运行时库路径

---

## 文件结构要求

### 1. 测试文件位置

**必须放在正确的目录：**
```
src/libcharon/sa/ikev2/tasks/your_test.c
```

**❌ 错误示例：**
```
./your_test.c                    # 根目录 - 错误
./my_test/your_test.c           # 自定义目录 - 错误
src/your_test.c                 # 错误的层级
```

**✅ 正确示例：**
```
src/libcharon/sa/ikev2/tasks/my_learning_test.c
src/libcharon/sa/ikev2/tasks/sts_protocol_flow_test.c
```

### 2. 必需的源文件

测试程序需要编译以下文件：

```bash
# 你的测试文件
src/libcharon/sa/ikev2/tasks/your_test.c

# STS状态机实现
src/libcharon/sa/ikev2/tasks/sts_state_machine_enhanced.c

# PQC测试数据
src/libcharon/sa/ikev2/tasks/pqc_test_data.c
```

**⚠️ 注意：**
- 不要遗漏任何一个源文件
- 文件顺序无关紧要，但建议按上述顺序

---

## 头文件包含规则

### 1. 测试文件中的头文件包含顺序

**✅ 正确的包含顺序：**

```c
// 1. 首先包含STS状态机头文件
#include "sts_state_machine_enhanced.h"

// 2. 然后包含strongSwan库头文件
#include <library.h>
#include <plugins/plugin_loader.h>

// 3. 最后包含标准C库头文件
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

**❌ 常见错误：**

```c
// 错误1：使用相对路径
#include "../sts_state_machine_enhanced.h"  // ❌

// 错误2：使用绝对路径
#include "src/libcharon/sa/ikev2/tasks/sts_state_machine_enhanced.h"  // ❌

// 错误3：顺序错误
#include <stdio.h>
#include "sts_state_machine_enhanced.h"  // 应该先包含STS头文件
```

### 2. 不要手动包含config.h

**❌ 错误：**
```c
#include "config.h"  // 不要这样做！
```

**✅ 正确：**
- config.h通过编译选项 `-include` 自动包含
- 在编译脚本中使用：`-include $BUILD_DIR/config.h`

---

## 编译选项详解

### 1. 完整的编译选项

```bash
COMPILE_FLAGS="-include $BUILD_DIR/config.h \
-I$BUILD_DIR \
-I$TEST_DIR/src/libcharon \
-I$TEST_DIR/src/libstrongswan \
-I$TEST_DIR/src/libstrongswan/plugins \
-I$TEST_DIR/src/libcharon/sa \
-I$TEST_DIR/src/libcharon/sa/ikev2 \
-I$TEST_DIR/src/libcharon/sa/ikev2/tasks \
-DHAVE_CONFIG_H=1 \
-DSTROGNSWAN_VERSION=\"6.0.1\" \
-DDEBUG_LEVEL=1 \
-DTESTING=1 \
-Wall -Wextra"
```

### 2. 每个选项的作用

| 选项 | 作用 | 是否必需 |
|------|------|----------|
| `-include $BUILD_DIR/config.h` | 自动包含配置文件 | ✅ 必需 |
| `-I$BUILD_DIR` | 包含构建目录 | ✅ 必需 |
| `-I.../libcharon` | libcharon头文件路径 | ✅ 必需 |
| `-I.../libstrongswan` | libstrongswan头文件路径 | ✅ 必需 |
| `-I.../plugins` | 插件头文件路径 | ✅ 必需 |
| `-I.../tasks` | 任务头文件路径 | ✅ 必需 |
| `-DHAVE_CONFIG_H=1` | 定义配置宏 | ✅ 必需 |
| `-DSTROGNSWAN_VERSION="6.0.1"` | 版本定义 | ⚠️ 推荐 |
| `-DDEBUG_LEVEL=1` | 调试级别 | ⚠️ 推荐 |
| `-DTESTING=1` | 测试模式标志 | ⚠️ 推荐 |
| `-Wall -Wextra` | 警告选项 | ⚠️ 推荐 |

### 3. 关键点说明

#### a. config.h的包含方式

**✅ 正确方式：**
```bash
-include /path/to/build/config.h
```

**❌ 错误方式：**
```bash
-DHAVE_CONFIG_H  # 只定义宏，不包含文件
-I/path/to/build # 只添加路径，不自动包含
```

#### b. 头文件搜索路径的顺序

路径顺序很重要！编译器按顺序搜索：

```bash
# 1. 构建目录（最高优先级）
-I$BUILD_DIR

# 2. libcharon目录
-I$TEST_DIR/src/libcharon

# 3. libstrongswan目录
-I$TEST_DIR/src/libstrongswan

# 4. 具体的子目录
-I$TEST_DIR/src/libcharon/sa/ikev2/tasks
```

---

## 链接选项详解

### 1. 完整的链接选项

```bash
LINK_FLAGS="-L$TEST_DIR/src/libstrongswan/.libs \
-L$TEST_DIR/src/libcharon/.libs \
-lstrongswan \
-lcharon \
-lm -lpthread -ldl"
```

### 2. 每个选项的作用

| 选项 | 作用 | 是否必需 |
|------|------|----------|
| `-L.../libstrongswan/.libs` | strongSwan库路径 | ✅ 必需 |
| `-L.../libcharon/.libs` | charon库路径 | ✅ 必需 |
| `-lstrongswan` | 链接strongSwan库 | ✅ 必需 |
| `-lcharon` | 链接charon库 | ✅ 必需 |
| `-lm` | 链接数学库 | ✅ 必需 |
| `-lpthread` | 链接线程库 | ✅ 必需 |
| `-ldl` | 链接动态加载库 | ✅ 必需 |

### 3. 关键点说明

#### a. 库文件位置

**✅ 正确的库文件位置：**
```
src/libstrongswan/.libs/libstrongswan.so
src/libcharon/.libs/libcharon.so
```

**❌ 错误的位置：**
```
src/libstrongswan/libstrongswan.so     # 缺少.libs目录
/usr/lib/libstrongswan.so              # 系统库（版本可能不匹配）
```

#### b. 链接顺序

链接顺序很重要！依赖关系：

```bash
# 正确顺序
-lstrongswan  # 基础库
-lcharon      # 依赖strongswan
-lm -lpthread -ldl  # 系统库
```

**❌ 错误顺序：**
```bash
-lcharon -lstrongswan  # 顺序反了，可能导致链接错误
```

---

## 常见错误及解决方案

### 错误1: config.h not included

**错误信息：**
```
error: #error config.h not included, pass "-include [...]/config.h" to gcc
```

**原因：**
- 没有使用 `-include` 选项包含config.h

**解决方案：**
```bash
# 添加这个选项
-include $BUILD_DIR/config.h
```

### 错误2: cannot find -lstrongswan

**错误信息：**
```
/usr/bin/ld: cannot find -lstrongswan: No such file or directory
```

**原因：**
- 库文件路径不正确
- strongSwan库未编译

**解决方案：**
```bash
# 1. 检查库文件是否存在
ls -la src/libstrongswan/.libs/libstrongswan.so*

# 2. 如果不存在，需要先编译strongSwan
make -j4

# 3. 确保链接选项包含正确路径
-L$TEST_DIR/src/libstrongswan/.libs
```

### 错误3: undefined reference to library_init

**错误信息：**
```
undefined reference to `library_init'
```

**原因：**
- 没有正确链接strongSwan库
- 链接顺序错误

**解决方案：**
```bash
# 确保包含这些链接选项
-lstrongswan -lcharon -lm -lpthread -ldl
```

### 错误4: error while loading shared libraries

**错误信息：**
```
./test: error while loading shared libraries: libstrongswan.so.0: 
cannot open shared object file: No such file or directory
```

**原因：**
- 运行时找不到动态库

**解决方案：**
```bash
# 设置LD_LIBRARY_PATH环境变量
export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
```

### 错误5: incompatible pointer type

**错误信息：**
```
warning: passing argument 1 of 'sts_state_machine_enhanced_create' 
from incompatible pointer type
```

**原因：**
- 函数参数类型不匹配
- `sts_state_machine_enhanced_create` 需要 `ike_sa_t*` 参数

**解决方案：**
```c
// ✅ 正确：传入NULL
sts_state_machine_enhanced_t *sm = sts_state_machine_enhanced_create(NULL, TRUE);

// ❌ 错误：传入错误类型
pqc_test_data_t *data = pqc_test_data_create();
sts_state_machine_enhanced_t *sm = sts_state_machine_enhanced_create(data, TRUE);
```

### 错误6: conflicting types for 'sigwaitinfo'

**错误信息：**
```
error: conflicting types for 'sigwaitinfo'
```

**原因：**
- config.h包含方式不正确
- 系统头文件冲突

**解决方案：**
```bash
# 使用-include确保config.h首先被包含
-include $BUILD_DIR/config.h
```

---

## 完整示例

### 1. 测试文件模板

**文件：`src/libcharon/sa/ikev2/tasks/my_test.c`**

```c
/*
 * 我的STS测试
 */

// 头文件包含（注意顺序）
#include "sts_state_machine_enhanced.h"
#include <library.h>
#include <plugins/plugin_loader.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// 测试统计
typedef struct {
    int total;
    int passed;
    int failed;
} test_stats_t;

static test_stats_t g_stats = {0, 0, 0};

// 测试宏
#define TEST_ASSERT(condition, message) \
    do { \
        g_stats.total++; \
        if (condition) { \
            g_stats.passed++; \
            printf("✅ %s\n", message); \
        } else { \
            g_stats.failed++; \
            printf("❌ %s\n", message); \
        } \
    } while(0)

// 测试函数
static void test_example(void)
{
    printf("\n🧪 测试示例\n");
    
    // 创建状态机
    sts_state_machine_enhanced_t *sm = sts_state_machine_enhanced_create(NULL, TRUE);
    TEST_ASSERT(sm != NULL, "创建状态机成功");
    
    // 清理
    if (sm) sm->destroy(sm);
}

// 主函数
int main(void)
{
    printf("🚀 我的STS测试\n\n");
    
    // 初始化strongSwan库
    if (!library_init(NULL, "my_test")) {
        printf("❌ Failed to initialize strongSwan library\n");
        return 1;
    }
    printf("✅ strongSwan library initialized\n");
    
    // 加载插件
    if (!lib->plugins->load(lib->plugins, "random")) {
        printf("⚠️  Warning: Random plugin failed to load\n");
    } else {
        printf("✅ Random plugin loaded\n");
    }
    
    // 运行测试
    test_example();
    
    // 打印结果
    printf("\n📊 测试总结\n");
    printf("总数: %d, 通过: %d, 失败: %d\n", 
           g_stats.total, g_stats.passed, g_stats.failed);
    
    // 清理
    library_deinit();
    
    return (g_stats.failed == 0) ? 0 : 1;
}
```

### 2. 编译脚本模板

**文件：`compile_my_test.sh`**

```bash
#!/bin/bash

# 颜色定义
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# 目录设置
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
TEST_DIR="$SCRIPT_DIR"
BUILD_DIR="$TEST_DIR/build"
SOURCE_DIR="$TEST_DIR/src/libcharon/sa/ikev2/tasks"

echo -e "${BLUE}=== 编译我的测试 ===${NC}"

# 检查config.h
if [ ! -f "$BUILD_DIR/config.h" ]; then
    echo -e "${RED}错误: 找不到 $BUILD_DIR/config.h${NC}"
    echo -e "${YELLOW}提示: 请先运行 ./configure 生成配置文件${NC}"
    exit 1
fi

# 检查测试文件
if [ ! -f "$SOURCE_DIR/my_test.c" ]; then
    echo -e "${RED}错误: 找不到 $SOURCE_DIR/my_test.c${NC}"
    exit 1
fi

# 编译选项
COMPILE_FLAGS="-include $BUILD_DIR/config.h \
-I$BUILD_DIR \
-I$TEST_DIR/src/libcharon \
-I$TEST_DIR/src/libstrongswan \
-I$TEST_DIR/src/libstrongswan/plugins \
-I$TEST_DIR/src/libcharon/sa \
-I$TEST_DIR/src/libcharon/sa/ikev2 \
-I$TEST_DIR/src/libcharon/sa/ikev2/tasks \
-DHAVE_CONFIG_H=1 \
-DSTROGNSWAN_VERSION=\"6.0.1\" \
-DDEBUG_LEVEL=1 \
-DTESTING=1 \
-Wall -Wextra"

# 链接选项
LINK_FLAGS="-L$TEST_DIR/src/libstrongswan/.libs \
-L$TEST_DIR/src/libcharon/.libs \
-lstrongswan \
-lcharon \
-lm -lpthread -ldl"

# 编译
echo -e "${BLUE}编译中...${NC}"
gcc $COMPILE_FLAGS -o my_test \
    "$SOURCE_DIR/my_test.c" \
    "$SOURCE_DIR/sts_state_machine_enhanced.c" \
    "$SOURCE_DIR/pqc_test_data.c" \
    $LINK_FLAGS 2>&1

if [ $? -eq 0 ]; then
    echo -e "${GREEN}✅ 编译成功!${NC}"
    exit 0
else
    echo -e "${RED}❌ 编译失败!${NC}"
    exit 1
fi
```

### 3. 运行脚本模板

**文件：`run_my_test.sh`**

```bash
#!/bin/bash

# 颜色定义
GREEN='\033[0;32m'
BLUE='\033[0;34m'
RED='\033[0;31m'
NC='\033[0m'

# 目录设置
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

echo -e "${BLUE}=== 运行我的测试 ===${NC}"

# 设置运行时环境
export LD_LIBRARY_PATH="$SCRIPT_DIR/src/libstrongswan/.libs:$SCRIPT_DIR/src/libcharon/.libs:$LD_LIBRARY_PATH"
export PLUGINS_DIR="$SCRIPT_DIR/src/libstrongswan/plugins"

echo -e "${GREEN}环境变量设置:${NC}"
echo "LD_LIBRARY_PATH=$LD_LIBRARY_PATH"
echo "PLUGINS_DIR=$PLUGINS_DIR"
echo ""

# 运行测试
if [ -f "$SCRIPT_DIR/my_test" ]; then
    "$SCRIPT_DIR/my_test"
else
    echo -e "${RED}错误: 找不到 my_test${NC}"
    echo "请先运行: ./compile_my_test.sh"
    exit 1
fi
```

---

## 检查清单

### 编译前检查

- [ ] 测试文件位于正确目录：`src/libcharon/sa/ikev2/tasks/`
- [ ] 头文件包含顺序正确
- [ ] 不要手动包含 `config.h`
- [ ] `build/config.h` 文件存在
- [ ] strongSwan库已编译（`.libs` 目录存在）

### 编译选项检查

- [ ] 使用 `-include $BUILD_DIR/config.h`
- [ ] 包含所有必需的 `-I` 路径
- [ ] 定义 `-DHAVE_CONFIG_H=1`
- [ ] 包含所有源文件（测试文件 + state_machine + test_data）

### 链接选项检查

- [ ] 使用 `-L` 指定 `.libs` 目录
- [ ] 链接 `-lstrongswan -lcharon`
- [ ] 链接系统库 `-lm -lpthread -ldl`
- [ ] 链接顺序正确

### 运行前检查

- [ ] 设置 `LD_LIBRARY_PATH` 环境变量
- [ ] 设置 `PLUGINS_DIR` 环境变量（如果需要插件）
- [ ] 可执行文件有执行权限

### 代码检查

- [ ] 使用 `sts_state_machine_enhanced_create(NULL, TRUE/FALSE)` 创建状态机
- [ ] 调用 `library_init()` 初始化库
- [ ] 调用 `library_deinit()` 清理库
- [ ] 正确释放资源（`chunk_free`, `destroy`）

---

## 快速参考

### 最小可编译测试

```c
#include "sts_state_machine_enhanced.h"
#include <library.h>
#include <stdio.h>

int main(void) {
    if (!library_init(NULL, "test")) return 1;
    printf("✅ 测试成功\n");
    library_deinit();
    return 0;
}
```

### 最小编译命令

```bash
gcc -include build/config.h \
    -Ibuild -Isrc/libcharon -Isrc/libstrongswan \
    -Isrc/libcharon/sa/ikev2/tasks \
    -DHAVE_CONFIG_H=1 \
    -o test test.c \
    src/libcharon/sa/ikev2/tasks/sts_state_machine_enhanced.c \
    src/libcharon/sa/ikev2/tasks/pqc_test_data.c \
    -Lsrc/libstrongswan/.libs -Lsrc/libcharon/.libs \
    -lstrongswan -lcharon -lm -lpthread -ldl
```

### 最小运行命令

```bash
export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
./test
```

---

## 总结

### 三个关键点

1. **config.h的包含方式**
   ```bash
   -include $BUILD_DIR/config.h  # 必须使用-include
   ```

2. **库文件的位置**
   ```bash
   src/libstrongswan/.libs/  # 注意.libs目录
   src/libcharon/.libs/
   ```

3. **运行时库路径**
   ```bash
   export LD_LIBRARY_PATH="src/libstrongswan/.libs:src/libcharon/.libs:$LD_LIBRARY_PATH"
   ```

### 记住这个公式

```
成功编译 = 正确的文件位置 + 正确的编译选项 + 正确的链接选项 + 正确的运行环境
```

---

## 附录：调试技巧

### 1. 查看详细编译过程

```bash
# 添加-v选项查看详细信息
gcc -v $COMPILE_FLAGS ...
```

### 2. 检查库文件是否存在

```bash
ls -la src/libstrongswan/.libs/libstrongswan.so*
ls -la src/libcharon/.libs/libcharon.so*
```

### 3. 检查符号是否存在

```bash
nm src/libstrongswan/.libs/libstrongswan.so | grep library_init
```

### 4. 查看运行时库依赖

```bash
ldd ./my_test
```

### 5. 使用strace调试运行时错误

```bash
strace -e open ./my_test 2>&1 | grep "libstrongswan"
```

---

**最后更新：** 2025-10-15  
**版本：** 1.0  
**作者：** STS测试框架开发团队
