![Banner do n8n](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [日本語](ja.md) · **Português (Brasil)** · [Русский](ru.md) · [Türkçe](tr.md) · [简体中文](zh-CN.md)

</div>

# n8n – Plataforma para criar agentes de IA e automatizar fluxos de trabalho

O n8n é uma plataforma fair-code para criar e implantar agentes de IA e fluxos de trabalho. Combine um editor visual com seu próprio código, execute o n8n na sua infraestrutura ou na [nuvem](https://app.n8n.cloud/login) e use mais de 1.500 integrações. Do protótipo à produção, você pode contar com a IA para automatizar tarefas do dia a dia.

![Captura de tela do n8n.io](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## Principais recursos

- **Automação pensada para IA** — Crie e coloque em operação fluxos de trabalho com IA e agentes que executam tarefas em várias etapas com seus próprios dados, modelos e ferramentas
- **Liberdade para escolher o modelo** — Use modelos da OpenAI, da Anthropic ou do Google, ou modelos de código aberto, e troque de provedor sem alterar sua arquitetura
- **Do protótipo à produção** — Crie fluxos de trabalho com IA em várias etapas, com regras lógicas, uso de ferramentas, aprovações humanas e visibilidade completa da execução
- **Código quando você precisar** — Combine o editor visual com JavaScript, Python e pacotes npm para criar fluxos de trabalho avançados com IA
- **IA para empresas** — Hospede o n8n na sua infraestrutura ou faça uma implantação segura com controle de acesso baseado em funções, trilhas de auditoria e suporte ao tratamento de dados sensíveis
- **Aproveite o que você já usa** — Conecte a IA aos seus sistemas com mais de 1.500 integrações e mais de 9.000 [modelos de fluxos de trabalho](https://n8n.io/workflows)

## Início rápido

Experimente o n8n agora mesmo com nosso script de instalação. É necessário ter o [Docker](https://www.docker.com/) instalado.

```sh
curl -fsSL https://get.n8n.io | sh
```

Você também pode implantar o n8n manualmente com o [Docker](https://docs.n8n.io/hosting/installation/docker/).

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Acesse o editor em http://localhost:5678

## Materiais de apoio

- 📚 [Documentação](https://docs.n8n.io)
- 🔧 [Mais de 1.500 integrações](https://n8n.io/integrations)
- 💡 [Exemplos de fluxos de trabalho](https://n8n.io/workflows)
- 🤖 [Guia de IA e LangChain](https://docs.n8n.io/advanced-ai/)
- 👥 [Fórum da comunidade](https://community.n8n.io)
- 📖 [Tutoriais da comunidade](https://community.n8n.io/c/tutorials/28)

## Suporte

Precisa de ajuda? No fórum da comunidade, você pode tirar dúvidas e conversar com outros usuários.
[community.n8n.io](https://community.n8n.io)

## Licença

O n8n segue o modelo [fair-code](https://faircode.io) e é distribuído sob as licenças [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) e [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md).

- **Código-fonte disponível** — Consulte o código-fonte a qualquer momento
- **Hospedagem própria** — Implante o n8n onde quiser
- **Extensível** — Adicione seus próprios nós e funcionalidades

As [licenças Enterprise](mailto:license@n8n.io) oferecem funcionalidades e suporte adicionais.

Para saber mais sobre o modelo de licenciamento, consulte a [documentação](https://docs.n8n.io/n8n-community-license/).

## Como contribuir

Encontrou um bug 🐛 ou teve uma ideia para uma nova funcionalidade ✨? Confira nosso [guia de contribuição](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md) para configurar o ambiente de desenvolvimento e conhecer as boas práticas do projeto.

### Como enviar um pull request para este fork

1. [Crie um fork deste repositório](https://github.com/mohamadkheiry/n8n/fork) ou use o que você já tem.
2. Crie uma branch a partir da `master` de `mohamadkheiry/n8n`, faça e teste as alterações e envie a branch para o seu fork.
3. [Abra a página de comparação](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1) e selecione **compare across forks** se necessário. Escolha `mohamadkheiry/n8n` em **base repository**, `master` em **base**, seu fork em **head repository** e sua branch em **compare**.
4. Clique em **Create pull request**, descreva a alteração e como você a testou e envie a solicitação.

[Ver os pull requests deste fork](https://github.com/mohamadkheiry/n8n/pulls)

## Faça parte da equipe

Quer ajudar a definir o futuro da automação? Confira nossas [vagas](https://n8n.io/careers) e venha fazer parte da equipe!

## O que significa n8n?

**Resposta curta.** É a abreviação de “nodemation” e se pronuncia “n-eight-n” em inglês.

**Resposta longa.** “Recebo essa pergunta com bastante frequência (mais do que eu esperava), então achei que provavelmente seria melhor responder aqui. Quando estava procurando um bom nome para o projeto que tivesse um domínio disponível, percebi logo que todos os nomes bons que me vinham à cabeça já estavam registrados. No fim, escolhi ‘nodemation’. A parte ‘node-’ vem do fato de que o projeto usa uma visualização em nós e também o Node.js. Já o final ‘-mation’ vem de ‘automation’, que em inglês significa ‘automação’, justamente o que o projeto pretende facilitar. Só que eu achava o nome muito comprido e não me imaginava digitando algo tão longo toda vez que usasse a linha de comando. Foi assim que cheguei a ‘n8n’.” — **Jan Oberhauser, fundador e CEO do n8n.io** (tradução do inglês)
