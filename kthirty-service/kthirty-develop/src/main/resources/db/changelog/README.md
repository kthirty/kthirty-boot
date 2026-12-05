# kthirty-develop 数据库变更

命名见 `kthirty-core-db` 的 `db/changelog/README.md`。版本与 system 共用一条序列，本模块从 V012 起。

依赖 system 的 `sys_menu`、`sys_role_menu_rl` 以及开发目录菜单（`V010`）。

| 版本 | 文件 | 说明 |
|------|------|------|
| V012 | `V012__dev_form_ddl.xml` | 在线表单（含树形列） |
| V013 | `V013__dev_report_ddl.xml` | 在线报表 |
| V014 | `V014__dev_menu_dml.xml` | 动态数据、报表菜单及授权 |

下一脚本使用 **V015**。
