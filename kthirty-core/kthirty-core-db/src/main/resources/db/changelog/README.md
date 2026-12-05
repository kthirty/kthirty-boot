# Liquibase 变更规范（全项目）

主入口：`db.changelog-master.yaml` → `includeAll` 扫描各模块 `classpath:/db/changelog/**/*.xml`。

`includeAll` 按**文件路径字典序**执行，不会按数字版本比较。因此版本号必须**固定宽度补零**，否则 `V10` 会排在 `V2` 前面。

## 文件命名（Flyway 风格）

```
V{三位版本}__{描述}.xml
```

| 段 | 说明 | 示例 |
|----|------|------|
| `V` | 固定前缀 | `V` |
| 三位版本 | 全项目**全局递增**，不足补零 | `001` … `014`，下一号从 `015` 起 |
| `__` | 双下划线 | |
| 描述 | `{模块}_{对象}_{ddl\|dml}` | `sys_user_ddl` |

- 版本在**所有模块之间共用一条序列**（system 的 `V001`–`V011`，develop 从 `V012` 起），这样字典序就是执行顺序。
- **changeSet `id`** 与描述对齐且全局唯一，例如 `sys_user_ddl`。不要用版本号当 id（改文件名时 id 仍稳定）。
- **author**：`KTHIRTY`。
- DDL 用 `preConditions` + `onFail="MARK_RAN"`；DML 用 `tableIsEmpty` 或 `sqlCheck`。
- 已在环境执行过的文件不要改名、不要改 changeSet 内容。

## 当前版本

| 版本 | 模块 | 文件 |
|------|------|------|
| V001–V008 | system | 表结构 |
| V009–V011 | system | 基础数据、菜单、字典 |
| V012–V013 | develop | 表结构 |
| V014 | develop | 开发菜单 |

下一脚本使用 **V015**。
