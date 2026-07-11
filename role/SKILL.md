---
name: role
description: 列出所有角色供用户选择加载。输入 /role 或 /role list 列出；/role <角色名> 直接加载。
---

# 角色加载

三定框架的参考实现。加载 ROLE.md 角色定义文件，让 Claude Code 按该角色的行为边界工作。

## /role（无参数）或 /role list

1. 扫描 `~/.claude/roles/global/` 和 `~/.claude/roles/projects/` 两级目录
2. 分组列出角色名：
   ```
   ## 全局角色
   1. 技术探索者
   2. 代码审查师

   ## 项目角色
   3. 我的应用 > 构建师
   4. 我的应用 > 文案师
   ```
3. 用 AskUserQuestion 让用户选号
4. 选中后读取对应 `ROLE.md`，从这轮起按该角色框架工作

## /role <角色名>

1. 在 `global/` 和 `projects/` 下搜索匹配的目录名
2. 找到后直接读 `ROLE.md` 加载；没找到报"无此角色"
3. projects 下的角色如不唯一，列出所有匹配让用户选
