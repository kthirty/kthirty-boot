# kthirty-system 数据库变更

命名见 `kthirty-core-db` 的 `db/changelog/README.md`：`V{三位}__描述.xml`，版本全项目共用。

| 版本 | 文件 | 说明 |
|------|------|------|
| V001 | `V001__sys_user_ddl.xml` | 用户表 |
| V002 | `V002__sys_dept_ddl.xml` | 部门表 |
| V003 | `V003__sys_menu_ddl.xml` | 菜单表 |
| V004 | `V004__sys_role_ddl.xml` | 角色表 |
| V005 | `V005__sys_post_ddl.xml` | 岗位表 |
| V006 | `V006__sys_dict_ddl.xml` | 字典表 |
| V007 | `V007__sys_data_permission_ddl.xml` | 数据权限 |
| V008 | `V008__sys_relation_ddl.xml` | 角色菜单、用户角色、用户部门岗位 |
| V009 | `V009__sys_base_dml.xml` | admin、超级管理员、用户角色 |
| V010 | `V010__sys_menu_dml.xml` | 菜单种子（含岗位） |
| V011 | `V011__sys_dict_dml.xml` | 字典种子 |

本模块下一号若仍属 system，使用 **V015**（V012–V014 已由 develop 占用）。
