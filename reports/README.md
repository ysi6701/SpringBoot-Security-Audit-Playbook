# 手工代码审计报告

[返回 SpringBoot 审计笔记](../)

点击项目名阅读报告。各目录保留原仓库 master 分支的文件和附件。

| 项目 | 原仓库（ysi6701） | 归档提交 | Git 历史 |
| --- | --- | --- | --- |
| [图书管理系统](library-management-system/) | Security_Audit_Report_Library_Management_System | 02e1c703b5aa668da5be54350b79aaebaf9f89b2 | [下载](history/library-management-system.bundle) |
| [BigEvent](big-event/) | Security_Audit_Report_BigEvent | 8b49b32e1c9839b61f9cabec8afdad7356607b42 | [下载](history/big-event.bundle) |
| [Blog](blog/) | Security_Audit_Report_Blog | 826428d4da593effb2db14828026639d8420939d | [下载](history/blog.bundle) |
| [苍穹外卖](sky-take-out/) | Security_Audit_Report_Sky_Take_Out | 75c81f174ca38921ad1e04268b47f6d961b0ad4c | [下载](history/sky-take-out.bundle) |

## 恢复原仓库

下载对应的 Git bundle，在下载目录执行以下命令即可恢复 master 分支和提交记录。以 Blog 为例：

```sh
git clone -b master blog.bundle blog
git -C blog rev-parse HEAD
```

将输出与表中的归档提交核对。归档范围为 Git 文件和提交历史，不含 GitHub 上的讨论、Issues 或仓库设置。
