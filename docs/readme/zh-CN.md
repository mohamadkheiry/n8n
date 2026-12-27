![n8n 横幅](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [日本語](ja.md) · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · [Türkçe](tr.md) · **简体中文**

</div>

# n8n – AI 智能体与工作流自动化平台

n8n 是一个采用 fair-code 模式的平台，用于构建和部署 AI 智能体与工作流。你可以在可视化画布上编排工作流，按需编写自定义代码，选择自行托管或在[云端](https://app.n8n.cloud/login)运行，还可以接入 1,500 多种集成。从原型设计到生产部署，你都可以放心地将实际业务交给 AI 自动化处理。

![n8n.io 界面截图](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## 核心功能

- **为 AI 而生的自动化平台** — 使用自己的数据、模型和工具，构建 AI 工作流和多步骤智能体并投入实际运行
- **灵活选择模型，自由切换服务商** — 接入 OpenAI、Anthropic、Google 的模型或开源模型，无需更改架构即可切换服务商
- **从原型到生产** — 设计多步骤 AI 工作流，编排逻辑、调用工具、设置人工审批，并全面监测运行情况
- **按需编写代码** — 将可视化编排与 JavaScript、Python 和 npm 包结合起来，构建复杂的 AI 工作流
- **企业级 AI** — 支持自行托管，提供基于角色的访问控制、审计追踪和敏感数据处理功能，保障部署安全
- **充分利用现有资源** — 借助 1,500 多种集成和 9,000 多个工作流[模板](https://n8n.io/workflows)，将 AI 接入现有系统

## 快速入门

使用安装脚本即可立即试用 n8n（需要 [Docker](https://www.docker.com/)）。

```sh
curl -fsSL https://get.n8n.io | sh
```

也可以使用 [Docker](https://docs.n8n.io/hosting/installation/docker/) 手动部署。

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

在浏览器中访问 http://localhost:5678 即可打开编辑器。

## 资源

- 📚 [文档](https://docs.n8n.io)
- 🔧 [1,500 多种集成](https://n8n.io/integrations)
- 💡 [工作流示例](https://n8n.io/workflows)
- 🤖 [AI 与 LangChain 指南](https://docs.n8n.io/advanced-ai/)
- 👥 [社区论坛](https://community.n8n.io)
- 📖 [社区教程](https://community.n8n.io/c/tutorials/28)

## 获取支持

需要帮助？欢迎到社区论坛寻求支持，与其他用户交流。
[community.n8n.io](https://community.n8n.io)

## 许可证

n8n 采用 [fair-code](https://faircode.io) 模式，依据 [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) 和 [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md) 分发。

- **源码可见** — 随时可以查看源代码
- **支持自行托管** — 可在任意环境中部署
- **可扩展** — 可以添加自己的节点和功能

如需更多功能和支持，可[咨询企业许可证](mailto:license@n8n.io)。

有关许可模式的更多信息，请参阅[文档](https://docs.n8n.io/n8n-community-license/)。

## 参与贡献

发现了错误 🐛，或是对新功能有想法 ✨？请查看[贡献指南](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md)，了解如何搭建开发环境以及有哪些最佳实践。

### 向本仓库提交拉取请求

1. [派生此仓库](https://github.com/mohamadkheiry/n8n/fork)，或使用已有的 fork。
2. 从 `mohamadkheiry/n8n` 的 `master` 分支创建新分支，完成修改并测试，然后将新分支推送到你的 fork。
3. [打开比较页面](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1)，如有需要，选择 **compare across forks**。将 **base repository** 设为 `mohamadkheiry/n8n`，将 **base** 设为 `master`，将 **head repository** 设为你的 fork，将 **compare** 设为你的新分支。
4. 点击 **Create pull request**，说明修改内容和测试方法，然后提交。

[查看本仓库的拉取请求](https://github.com/mohamadkheiry/n8n/pulls)

## 加入团队

想和我们一起塑造自动化的未来？欢迎查看[招聘职位](https://n8n.io/careers)，加入我们的团队！

## n8n 是什么意思？

**简短回答**　n8n 是“nodemation”的缩写，读作“n-eight-n”。

**详细回答**　“我经常被问到这个问题（比我预想的还要频繁），所以我想，还是在这里回答一下比较好。当初我想给项目起个好名字，还得有一个没被注册的域名。可我很快就发现，能想到的好名字都已经被人抢先注册了。最后我选了 nodemation。开头的‘node-’有两层含义，一是项目采用了节点视图（Node-View），二是它使用了 Node.js。结尾的‘-mation’取自‘automation’（自动化），这正是这个项目想帮大家实现的事。不过，我嫌这个名字太长，实在难以想象每次在命令行里都要敲这么长一串字母。于是，最后就有了‘n8n’。” —— **Jan Oberhauser，n8n.io 创始人兼首席执行官（译自英文原文）**
