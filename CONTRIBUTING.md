# 收录与维护规则

## 添加来源

1. 在 `catalog/sources.yaml` 中分配下一个连续的 `Sxxx` 编号。
2. 在 `sources/` 下创建同名详情文件，例如 `S002-example-project.md`。
3. 记录仓库地址、作者、许可证、固定提交和内容范围。
4. 检查来源是否涉及个人信息、密钥、恶意代码或不可再分发内容。
5. 对未声明许可证的来源使用链接或 Git 子模块，不复制完整内容。

## 添加自有资料

- 自有笔记放在 `notes/`，文件名使用小写短横线格式。
- 分析笔记应区分“原文事实”“个人判断”和“待验证事项”。
- 引用外部内容时标明来源 URL、作者、版本或提交。
- 涉及模型安全或提示注入时，以防御、评估和加固为主要记录方向。

## 提交前检查

```powershell
git status --short
git diff --check
git submodule status
```

确认没有提交以下内容：

- API Key、访问令牌、Cookie 和账号密码
- 他人隐私数据
- 来源明确禁止再分发的文件
- 与本资料库目标无关的大型二进制文件

## 更新子模块

需要将外部来源升级到新的固定提交时：

```powershell
git -C vendor/togg53192-cmd-jailbreaks fetch origin
git -C vendor/togg53192-cmd-jailbreaks checkout <commit>
git add vendor/togg53192-cmd-jailbreaks
```

同时更新 `catalog/sources.yaml` 与对应来源档案中的提交号和日期。

