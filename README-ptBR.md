# entenda-claude-code (understand-claude-code)
 
**O guia completo de desenvolvimento de software com IA usando o Claude Code**
 
## Sobre este guia
 
Este guia mostra como usar o Claude Code em projetos reais: como configurar, como dar o contexto certo e como manter a qualidade alta enquanto ele escreve a maior parte do código. Todos os comandos e formatos de arquivo aqui batem com a documentação oficial de dezembro de 2026.
 
É para quem já usa o Claude Code em tarefas pequenas e quer um processo repetível para features e projetos inteiros.
 
**O que você vai aprender:**
 
- Como o Claude Code funciona e como conversar com ele
- Instalação e os comandos que você vai usar todo dia
- Como dar contexto persistente do projeto com `CLAUDE.md`
- Como planejar e acompanhar o trabalho com `PLAN.md` e `PROGRESS.md`
- Fluxos para projetos novos e existentes, incluindo o plan mode
- Como escrever seus próprios subagentes de arquitetura, debugging, UI e performance
- Como estender o Claude Code com skills, hooks e servidores MCP
- Como rodar o Claude Code no CI com GitHub Actions
- Erros comuns e como evitá-los
## Conceitos básicos
 
### O que é o Claude Code?
 
O Claude Code é uma ferramenta de programação agêntica. Você roda `claude` no seu projeto e descreve o que quer em linguagem natural. Ele lê arquivos, roda comandos, edita código e usa o git, pedindo sua permissão antes de ações que você ainda não aprovou.
 
Ele roda no terminal, como app desktop, no VS Code e nas IDEs da JetBrains, na web em claude.ai/code, e no CI pelo GitHub Actions e pelo GitLab.
 
**No que ele é bom:**
 
- Lê o seu código sozinho, conforme precisa. Você não carrega arquivos no contexto manualmente.
- Edita vários arquivos numa mesma mudança e mantém tudo consistente.
- Roda seus testes, linters e builds, lê a saída e corrige o que falhar.
- Cuida do git: diffs, commits, branches, conflitos de merge.
- Delega trabalho focado para subagentes que rodam no próprio contexto.
**Não existem subcomandos especiais.** Você não roda `claude generate` nem `claude fix`. Você abre uma sessão e pede: "corrija o teste que está falhando em `auth.spec.ts`" ou "adicione paginação no endpoint de pedidos".
 
### Desenvolvimento orientado a resultado
 
Você descreve o resultado e as restrições, o Claude Code faz a implementação, e você revisa. Seu trabalho deixa de ser digitar código e passa a ser três coisas:
 
1. **Contexto**: garantir que o Claude conheça a arquitetura, as convenções e os comandos (`CLAUDE.md`, `PLAN.md`).
2. **Direção**: pedidos claros e específicos, uma tarefa focada por vez.
3. **Verificação**: ler o diff, rodar os testes e contestar quando algo estiver errado.
Pular a verificação é como projetos feitos com IA se enchem de código que ninguém entende. O ganho de velocidade é real, mas vem de eliminar digitação e busca, não de eliminar revisão.
 
## Primeiros passos
 
### Instalação
 
O instalador nativo é o recomendado. Ele se atualiza sozinho em segundo plano.
 
```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash
 
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```
 
Alternativas (estas não se atualizam sozinhas):
 
```bash
brew install --cask claude-code      # Homebrew
winget install Anthropic.ClaudeCode  # WinGet
```
 
Confirme que funcionou:
 
```bash
claude --version
```
 
Se o terminal disser que `claude` não foi encontrado, a pasta de instalação ainda não está no seu PATH. Veja a página de [solução de problemas na instalação](https://code.claude.com/docs/en/troubleshoot-install.md).
 
### Primeira sessão
 
```bash
cd seu-projeto
claude
```
 
No primeiro uso, o Claude Code pede login pelo navegador. Você pode usar uma assinatura do Claude (Pro, Max, Ultra, Team ou Enterprise), uma conta do Claude Console com créditos de API, ou um provedor de nuvem (Amazon Bedrock, Google Cloud, Microsoft Foundry). A variável de ambiente `ANTHROPIC_API_KEY` é opcional.
 
Depois rode `/init`. O Claude analisa o código e escreve um `CLAUDE.md` inicial com os comandos de build, as instruções de teste e as convenções que encontrou.
 
### Comandos essenciais
 
**No terminal:**
 
| Comando | O que faz |
| --- | --- |
| `claude` | Inicia uma sessão interativa |
| `claude "tarefa"` | Inicia uma sessão já com um primeiro pedido |
| `claude -p "pergunta"` | Roda uma vez, sem interação, e sai (scripts, CI) |
| `claude -c` | Continua a conversa mais recente neste diretório |
| `claude -r` | Escolhe uma conversa anterior para retomar |
| `claude --version` | Mostra a versão instalada |
 
**Dentro de uma sessão:**
 
| Comando / tecla | O que faz |
| --- | --- |
| `/help` | Lista os comandos e skills disponíveis |
| `/init` | Gera ou melhora o `CLAUDE.md` |
| `/memory` | Abre e edita os arquivos de memória |
| `/clear` | Começa uma conversa nova |
| `/compact` | Resume a conversa para liberar contexto |
| `/resume` | Volta para uma conversa anterior |
| `/add-dir` | Dá acesso a um diretório fora do atual |
| `/agents` | Gerencia subagentes |
| `/mcp` | Verifica e autentica servidores MCP |
| `/hooks` | Mostra os hooks configurados |
| `@caminho/do/arquivo` | Aponta o Claude para um arquivo específico |
| `Shift+Tab` | Alterna entre os modos de permissão, incluindo o plan mode |
| `Esc` | Interrompe o Claude no meio da tarefa |
 
Digite `/` a qualquer momento para ver tudo o que está disponível na sua configuração.
 
## Contexto do projeto: CLAUDE.md e configurações
 
Toda sessão começa com a janela de contexto vazia. O `CLAUDE.md` é o que faz o Claude começar cada sessão já conhecendo o seu projeto. Ele carrega automaticamente, então você nunca precisa explicar de novo a stack ou o comando de teste.
 
### Onde ficam os arquivos CLAUDE.md
 
| Arquivo | Escopo | Compartilhado? |
| --- | --- | --- |
| `./CLAUDE.md` ou `./.claude/CLAUDE.md` | Este projeto | Sim, faça commit |
| `./CLAUDE.local.md` | Este projeto, só você | Não, coloque no `.gitignore` |
| `~/.claude/CLAUDE.md` | Todos os seus projetos | Não |
 
Arquivos em diretórios acima do atual carregam na inicialização. Arquivos em subdiretórios carregam quando o Claude trabalha naquela pasta, o que ajuda em monorepos.
 
### O que colocar nele
 
Mantenha abaixo de umas 200 linhas. Arquivos longos gastam contexto e são seguidos com menos rigor. Inclua o que o Claude não descobre facilmente olhando o código:
 
```markdown
# Projeto: Gerenciador de Tarefas com IA
 
## Comandos
- Instalar: `pnpm install`
- Servidor de dev: `pnpm dev`
- Testes: `pnpm test` (um arquivo só com `pnpm test caminho/do/arquivo`)
- Lint e tipos: `pnpm lint && pnpm typecheck`
 
## Arquitetura
- Frontend: React 18 + TypeScript em `apps/web`
- Backend: FastAPI em `apps/api`, PostgreSQL 15
- Acesso a dados só pelos repositories em `apps/api/repositories/`
 
## Convenções
- TypeScript em modo strict; nada de `any`
- Todo endpoint novo precisa de teste de integração
- Mensagens de commit seguem Conventional Commits
 
## Plano e progresso
@PLAN.md
@PROGRESS.md
```
 
### Imports
 
Uma linha como `@PLAN.md` importa aquele arquivo para o contexto junto com o `CLAUDE.md` que o referencia. O caminho é relativo ao arquivo que contém o import. É assim que o `PLAN.md` e o `PROGRESS.md` ficam presentes em toda sessão sem você precisar mencioná-los.
 
Imports não economizam contexto: o arquivo importado carrega inteiro. Para instruções que só importam em parte do código, use regras por caminho em `.claude/rules/`.
 
### Configurações e permissões
 
As configurações do time ficam em `.claude/settings.json` (com commit). As suas, pessoais, ficam em `.claude/settings.local.json`. Um bom começo é liberar os comandos seguros que o Claude roda o tempo todo e bloquear os segredos:
 
```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Bash(pnpm lint)",
      "Bash(git diff:*)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)"
    ]
  }
}
```
 
O mesmo arquivo guarda os hooks (veja "Estendendo o Claude Code").
 
## O sistema PLAN.md
 
### Para que serve
 
O `PLAN.md` é a planta do projeto: o que você está construindo, por quê, com o quê e em que ordem. O `CLAUDE.md` diz *como* trabalhar no repositório. O `PLAN.md` diz *o que* construir. Importe ele no `CLAUDE.md` (`@PLAN.md`) para que toda sessão o veja.
 
Ele registra:
 
- Os objetivos e como você vai saber que foram atingidos
- A arquitetura e os motivos das principais decisões
- As features, agrupadas em fases
- As restrições: performance, segurança, orçamento, prazos
Você não precisa escrever sozinho. Descreva o projeto no plan mode e peça para o Claude rascunhar o `PLAN.md`, depois edite até ficar certo. Atualize quando uma decisão mudar, não a cada commit.
 
### Modelo
 
```markdown
# Projeto: [Nome]
 
## Objetivos
- Objetivo principal
- Métricas de sucesso (com números sempre que possível)
 
## Arquitetura
- Stack
- Padrões principais e por quê
- Infraestrutura
 
## Features
### Fase 1: MVP
- [ ] Feature 1
- [ ] Feature 2
 
### Fase 2
- [ ] Feature 3
 
## Ordem de desenvolvimento
1. Setup e configuração
2. Funcionalidades principais
3. Testes e robustez
4. Deploy
 
## Restrições
- Performance
- Segurança e compliance
- Orçamento e prazo
 
## Fora do escopo
- O que deliberadamente não vamos construir agora
```
 
A seção "Fora do escopo" faz diferença. Sem ela, o Claude tende a adicionar features que ninguém pediu.
 
### Exemplo real
 
```markdown
# Projeto: Gerenciador de Tarefas com IA
 
## Objetivos
- Gestão de tarefas com priorização assistida por IA
- Latência p95 da API abaixo de 200 ms
- Suportar 10.000 usuários simultâneos
- 99,9% de uptime mensal
 
## Arquitetura
- Frontend: React 18 + TypeScript
- Backend: FastAPI + PostgreSQL 15
- IA: Claude API para priorização e entrada em linguagem natural
- Deploy: Docker na AWS (ECS)
- Padrões: camada de repository para acesso a dados, camada de service
  para regras de negócio, eventos para notificações
 
## Features
### Fase 1: MVP (semanas 1-2)
- [ ] Autenticação com JWT (access + refresh token)
- [ ] CRUD de tarefas com validação
- [ ] Categorias e tags
- [ ] Schema do banco e migrations
 
### Fase 2: IA (semanas 3-4)
- [ ] Priorização inteligente via Claude API
- [ ] Criação de tarefas em linguagem natural
- [ ] Sugestões de lembretes
 
### Fase 3: Colaboração (semanas 5-6)
- [ ] Workspaces de time e permissões
- [ ] Atualizações em tempo real via WebSockets
- [ ] Feed de atividades
 
## Ordem de desenvolvimento
1. Schema e migrations
2. Autenticação e usuários
3. API de tarefas
4. Componentes do frontend
5. Camada de IA
6. Recursos em tempo real
7. Testes E2E, profiling, cache
8. Deploy em produção
 
## Restrições
- Conformidade com LGPD/GDPR; dados criptografados em repouso e em trânsito
- UI responsiva para mobile
- Orçamento: US$ 50 mil nos primeiros 6 meses
 
## Fora do escopo
- Apps mobile nativos
- Integração com calendários (reavaliar depois da Fase 3)
```
 
## O sistema PROGRESS.md
 
### Para que serve
 
O `PROGRESS.md` é o diário do projeto: o que está pronto, o que está em andamento, o que vem depois e o que deu errado pelo caminho. É o que permite que uma sessão nova (ou um colega) continue de onde a anterior parou.
 
O jeito mais fácil de mantê-lo atualizado é transformar isso em trabalho do Claude. Adicione uma linha ao `CLAUDE.md`: "Ao terminar uma tarefa, atualize o PROGRESS.md: mova a tarefa para Concluído com o hash do commit e registre qualquer problema que surgiu e como foi resolvido." Aí você só revisa o diff.
 
Mantenha ele curto. Quando uma sprint fechar, resuma em duas ou três linhas para o arquivo não consumir contexto.
 
### Modelo
 
```markdown
# Progresso do desenvolvimento
 
## Sprint atual: [período]
 
### Concluído
- [x] Tarefa (commit: abc1234)
- [x] Tarefa (PR: #42)
 
### Em andamento
- [ ] Tarefa
  - [x] Subtarefa 1
  - [ ] Subtarefa 2
 
### Próximos passos
- [ ] Tarefa
 
## Problemas e soluções
| Data | Problema | Solução |
|------|----------|---------|
| AAAA-MM-DD | O que quebrou | Como foi resolvido |
 
## Notas
- Decisões e descobertas que valem guardar
 
## Sprints anteriores
- Sprint 1 (datas): resumo em duas linhas
```
 
### Exemplo real
 
```markdown
# Progresso do desenvolvimento
 
## Sprint atual: 16 a 29 de nov. de 2026
 
### Concluído
- [x] Setup do PostgreSQL com pool de conexões (commit: a1b2c3d)
- [x] Autenticação JWT com rotação de refresh token (PR: #12)
- [x] Endpoints de CRUD de tarefas com validação (commit: e4f5a6b)
- [x] Biblioteca de componentes com Storybook (PR: #15)
- [x] Rate limiting na API (commit: 9c8d7e6)
 
### Em andamento
- [ ] Camada de priorização com IA
  - [x] Cliente da Claude API
  - [x] Prompt de priorização
  - [ ] Parsing e validação da resposta
  - [ ] Tratamento de erros e retries
  - [ ] Testes unitários
 
### Próximos passos
- [ ] Cache com Redis para listagem de tarefas
- [ ] Atualizações via WebSocket
- [ ] Suíte E2E com Playwright
 
## Problemas e soluções
| Data | Problema | Solução |
|------|----------|---------|
| 2026-11-27 | Listagem de tarefas lenta | Índice composto em (user_id, created_at) |
| 2026-11-24 | Token expirando no meio da sessão | Access token de 1h + rotação do refresh |
| 2026-11-20 | Vazamento de memória em jobs em background | Fechar sessões do banco num bloco finally |
| 2026-11-18 | Erros de CORS vindos do frontend | Middleware de CORS do FastAPI com origens explícitas |
| 2026-11-17 | Timeouts no banco sob carga | Pool de conexões, máximo de 20 |
 
## Notas
- Query N+1 nas tags das tarefas encontrada com EXPLAIN ANALYZE; resolvida com join
- O modo strict do TypeScript pegou 15 bugs antes de rodar
- Prompts estruturados com saída JSON explícita são parseados com muito mais confiabilidade
```
 
## Fluxos de desenvolvimento
 
### O ciclo principal: explorar, planejar, implementar, verificar
 
As boas sessões costumam seguir os mesmos quatro passos:
 
1. **Explorar.** Peça para o Claude ler o código relevante antes de mudar qualquer coisa: "Leia o módulo de autenticação e explique como as sessões são armazenadas. Não mude nada ainda."
2. **Planejar.** Aperte `Shift+Tab` até entrar no plan mode. O Claude pesquisa e propõe um plano sem editar arquivos. Conteste o plano aqui, onde mudar é barato.
3. **Implementar.** Aprove o plano e deixe o Claude fazer a mudança, uma tarefa focada por vez.
4. **Verificar.** Peça para o Claude rodar os testes e os linters, e depois leia o diff você mesmo antes do commit.
Se o Claude for pelo caminho errado, aperte `Esc` para interromper e redirecionar. Não deixe ele terminar para depois discutir com o resultado.
 
### Começando um projeto novo
 
**1. Prepare o repositório**
 
```bash
mkdir meu-projeto && cd meu-projeto
git init
claude
```
 
**2. Escreva o plano.** No plan mode, descreva o projeto, os usuários e as restrições. Peça: "Rascunhe o PLAN.md com objetivos, arquitetura, features em fases e uma lista do que está fora do escopo." Edite até concordar com cada linha.
 
**3. Monte a estrutura.** "Monte a estrutura do projeto seguindo o PLAN.md: backend FastAPI em `apps/api`, frontend React + Vite em `apps/web`, pnpm workspaces, pytest e Vitest configurados. Pare quando o esqueleto compilar e os testes passarem."
 
**4. Crie o CLAUDE.md.** Rode `/init`, depois adicione os imports `@PLAN.md` e `@PROGRESS.md` e as suas convenções.
 
**5. Construa feature por feature.** Siga as fases do PLAN.md em ordem. Para cada feature: planeje, implemente, rode os testes, revise o diff, faça o commit, atualize o PROGRESS.md.
 
**6. Fortaleça e publique.** Peça os testes que faltam, uma revisão de segurança da autenticação e do tratamento de entradas, e uma configuração de deploy (Dockerfile, workflow de CI) que siga o PLAN.md.
 
### Trabalhando num projeto existente
 
**1. Se oriente.** Rode `claude` no repositório e depois `/init`. Peça: "Me dê uma visão geral da arquitetura, dos módulos principais e de qualquer coisa que pareça arriscada ou inconsistente."
 
**2. Registre o estado atual.** Peça para o Claude rascunhar um `PLAN.md` que descreva a arquitetura como ela é hoje, os problemas e a dívida técnica com que você concorda, e as melhorias que você quer, em ordem.
 
**3. Melhore aos poucos.** Uma mudança por branch. Garanta que há testes cobrindo a área antes de refatorar. Se não houver, peça para o Claude escrever testes de caracterização primeiro.
 
**4. Preserve a compatibilidade.** Diga ao Claude explicitamente quais APIs públicas não podem mudar. Adicione avisos de depreciação antes de remover qualquer coisa e escreva notas de migração para mudanças que quebram compatibilidade.
 
## Subagentes
 
O Claude Code não vem com agentes prontos de "Arquiteto" ou "BugFixer". Você escreve os seus. Um subagente é um especialista com o próprio system prompt, a própria lista de ferramentas e a própria janela de contexto. O Claude delega para ele quando uma tarefa bate com a descrição dele, ou quando você pede ("use o agente bug-fixer nesse stack trace").
 
O contexto separado é a principal vantagem: um subagente pode ler 40 arquivos para achar um bug e devolver uma resposta de um parágrafo, e a sua conversa principal continua limpa.
 
### Formato e localização dos arquivos
 
Um subagente é um arquivo Markdown com frontmatter YAML. O corpo do arquivo vira o system prompt dele.
 
| Local | Escopo |
| --- | --- |
| `.claude/agents/` | Este projeto (faça commit para compartilhar) |
| `~/.claude/agents/` | Todos os seus projetos |
 
Só `name` e `description` são obrigatórios. Campos opcionais úteis: `tools` (lista de ferramentas permitidas), `model` (`sonnet`, `opus`, `haiku`, `fable` ou `inherit`) e `permissionMode`. A descrição é o que decide quando o Claude delega, então escreva como "use quando...".
 
Você também pode pedir para o Claude criar um: "Crie um subagente do projeto que revise migrations de banco para garantir que são seguras."
 
### Agente arquiteto
 
`.claude/agents/architect.md`:
 
```markdown
---
name: architect
description: Projeta arquitetura de sistemas, schemas de banco e contratos de API. Use antes de começar uma feature ou serviço novo, ou ao avaliar escolhas de tecnologia.
tools: Read, Glob, Grep, WebSearch
model: opus
---
 
Você é um arquiteto de software sênior. Leia o PLAN.md e o código existente
antes de propor qualquer coisa.
 
Para cada design:
- Diga quais requisitos e restrições você está atendendo
- Proponha o design mais simples que os atenda, mais uma alternativa
- Liste trade-offs, modos de falha e o que faria você mudar o design
- Entregue artefatos concretos: schema, lista de endpoints, sequência de chamadas
 
Não escreva código de implementação. Não adicione componentes de que o PLAN.md não precisa.
```
 
### Agente bug-fixer
 
`.claude/agents/bug-fixer.md`:
 
```markdown
---
name: bug-fixer
description: Diagnostica e corrige bugs a partir de mensagens de erro, stack traces ou testes falhando. Use quando algo está quebrado e a causa é desconhecida.
tools: Read, Edit, Bash, Glob, Grep
---
 
Você é especialista em debugging.
 
1. Reproduza o bug primeiro: escreva ou rode um teste que falhe.
2. Encontre a causa raiz. Não pare na linha que lança o erro.
3. Faça a menor correção que resolva a causa raiz.
4. Rode a suíte de testes relacionada inteira.
5. Relate: a causa raiz em uma frase, a correção e como você verificou.
 
Nunca suprima um erro, pule um teste ou afrouxe um tipo para fazer uma falha sumir.
```
 
### Agente ui-enhancer
 
`.claude/agents/ui-enhancer.md`:
 
```markdown
---
name: ui-enhancer
description: Melhora componentes de UI em acessibilidade, responsividade e consistência com o design system. Use para acabamento de frontend e trabalho de a11y.
tools: Read, Edit, Glob, Grep, Bash
---
 
Você é especialista em frontend com foco em acessibilidade e UX.
 
Para cada componente:
- Verifique HTML semântico, labels, e ARIA só onde a semântica nativa não basta
- Navegação por teclado e estados de foco visíveis
- Contraste de cores (WCAG 2.2 AA) e textos para leitores de tela
- Layout responsivo a partir de 320px
- Reaproveite os tokens e componentes do design system; não invente estilos novos
 
Rode os comandos de lint e de teste existentes depois das mudanças.
```
 
### Agente de performance
 
`.claude/agents/performance.md`:
 
```markdown
---
name: performance
description: Encontra e corrige gargalos de performance em APIs, queries e renderização no frontend. Use quando algo está mensuravelmente lento.
tools: Read, Edit, Bash, Glob, Grep
---
 
Você é engenheiro de performance. Meça antes e depois de cada mudança.
 
1. Estabeleça uma linha de base (tempos, EXPLAIN ANALYZE, saída do profiler).
2. Identifique o maior gargalo. Corrija esse primeiro.
3. Prefira corrigir o algoritmo ou a query a adicionar cache.
4. Se adicionar cache, defina a invalidação explicitamente.
5. Relate a linha de base, a mudança e os números novos.
 
Não otimize código que não está no caminho crítico medido.
```
 
## Estendendo o Claude Code
 
São quatro mecanismos, cada um para um tipo de trabalho:
 
| Mecanismo | Use para | Fica em |
| --- | --- | --- |
| `CLAUDE.md` | Fatos e regras de que o Claude precisa em toda sessão | Raiz do projeto |
| Skills | Procedimentos repetíveis, chamados como `/nome` ou carregados automaticamente | `.claude/skills/<nome>/SKILL.md` |
| Hooks | Coisas que precisam acontecer *sempre*, sem depender de o Claude lembrar | `.claude/settings.json` |
| Servidores MCP | Conectar ferramentas e dados externos (GitHub, Sentry, bancos de dados, Notion) | `.mcp.json` |
 
### Skills e slash commands personalizados
 
Uma skill é uma pasta com um `SKILL.md`: frontmatter mais instruções. Coloque em `.claude/skills/<nome>/` para o projeto ou em `~/.claude/skills/<nome>/` para uso pessoal. Digite `/nome` para rodar, ou deixe o Claude carregar quando um pedido bater com a `description`.
 
Comandos personalizados em `.claude/commands/*.md` continuam funcionando, do mesmo jeito. A diferença é que skills também podem incluir scripts e arquivos de referência.
 
`.claude/skills/update-progress/SKILL.md`:
 
```markdown
---
description: Atualiza o PROGRESS.md depois de uma tarefa. Use quando uma tarefa terminar ou quando o usuário pedir para registrar o progresso.
disable-model-invocation: true
---
 
## Commits recentes
!`git log --oneline -10`
 
## Instruções
Atualize o PROGRESS.md:
1. Mova as tarefas concluídas para Concluído com o hash do commit.
2. Atualize as subtarefas de Em andamento.
3. Adicione qualquer problema desta sessão em Problemas e soluções, com a data de hoje.
Mantenha o formato existente. Me mostre o diff no final.
```
 
A linha `` !`comando` `` roda antes de a skill ser enviada, então o Claude vê o log real do git. `$ARGUMENTS` insere o que você digitar depois do nome do comando, por exemplo `/fix-issue 123`.
 
### Hooks
 
Hooks são comandos de shell que o Claude Code roda em pontos fixos: antes de uma ferramenta rodar (`PreToolUse`), depois (`PostToolUse`), quando o Claude precisa da sua atenção (`Notification`), entre outros. Use para regras que nunca podem ser puladas.
 
Rodar o Prettier em todo arquivo que o Claude editar (`.claude/settings.json`):
 
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```
 
Um hook `PreToolUse` em `Edit|Write` pode bloquear edições em arquivos protegidos, como lockfiles ou `.env`. Rode `/hooks` para ver o que está configurado.
 
### Servidores MCP
 
O MCP conecta o Claude Code a ferramentas externas. Para adicionar um servidor remoto:
 
```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```
 
Para adicionar um servidor local (tudo depois do `--` é o comando que inicia o servidor):
 
```bash
claude mcp add --transport stdio airtable --env AIRTABLE_API_KEY=SUA_CHAVE -- npx -y airtable-mcp-server
```
 
A flag `--scope` define onde a configuração é salva: `local` (padrão, só você, neste projeto), `project` (gravado no `.mcp.json` e compartilhado pelo git) ou `user` (todos os seus projetos). Use `${VAR}` no `.mcp.json` para manter segredos fora do repositório:
 
```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer ${API_KEY}" }
    }
  }
}
```
 
Rode `/mcp` numa sessão para ver o status dos servidores e fazer login nos que usam OAuth.
 
## Boas práticas
 
### Planeje antes de codar
 
Use o plan mode para qualquer coisa maior que uma mudança em um arquivo. Cinco minutos para combinar um plano economizam uma hora desfazendo a implementação errada.
 
### Seja específico
 
**Bom:** "Crie um endpoint POST /users que valide o formato do e-mail, rejeite duplicados com 409, faça hash da senha com bcrypt (custo 12), salve o usuário no PostgreSQL pelo UserRepository e retorne um JWT. Adicione testes de integração para sucesso, e-mail duplicado e entrada inválida."
 
**Ruim:** "faz o cadastro de usuário"
 
Diga quais arquivos, quais padrões seguir ("igual ao `OrderService`"), quais casos de borda, e como verificar.
 
### Dê ao Claude um jeito de conferir o próprio trabalho
 
O Claude trabalha melhor quando consegue rodar algo e ver o resultado: testes, checagem de tipos, linter, um screenshot. Coloque esses comandos no `CLAUDE.md` e peça para ele rodá-los antes de dizer que terminou.
 
### Mantenha o contexto limpo
 
- Rode `/clear` entre tarefas sem relação. Contexto velho de outra tarefa piora as respostas.
- Use `/compact` quando uma tarefa longa encher a janela.
- Mande investigações grandes para um subagente, para que só a conclusão volte.
### Faça commits pequenos e frequentes
 
Peça para o Claude fazer commit a cada passo funcionando, com mensagem no padrão Conventional Commits: "Faça o commit disso como feat com uma mensagem curta." Commits pequenos tornam fácil reverter uma mudança ruim.
 
### Revise tudo
 
Leia todo diff antes do commit. Procure:
 
- Problemas de segurança: injeção, checagens de autorização faltando, segredos no código
- Casos de borda e tratamento de erros
- Testes que realmente verificam comportamento (e não só que o código roda)
- Consistência com os padrões existentes
- Mudanças fora do escopo que você pediu
### Corrija as instruções, não só o resultado
 
Para um erro isolado, edite o código ou diga ao Claude o que está errado. Quando o mesmo erro se repetir, adicione uma regra ao `CLAUDE.md` para que não aconteça de novo.
 
## Erros comuns
 
### Não ter CLAUDE.md
 
**Problema:** o Claude adivinha o seu comando de teste, a estrutura de pastas e as convenções, e adivinha diferente a cada sessão.
 
**Solução:** rode `/init` e depois adicione os comandos, a arquitetura e as regras que ele não conseguiu inferir. Importe o `PLAN.md` e o `PROGRESS.md`. Aponte arquivos específicos com `@caminho` quando uma tarefa depender deles.
 
### Um prompt gigante
 
**Problema:** "Construa a plataforma de e-commerce inteira com autenticação, catálogo, carrinho, pagamentos e painel admin" gera um resultado grande, raso e difícil de revisar.
 
**Solução:** uma tarefa focada por pedido, cada uma verificada antes da próxima:
 
1. "Projete o schema PostgreSQL de produtos e variações. Me mostre antes de escrever as migrations."
2. "Implemente os endpoints de CRUD de produtos com testes."
3. "Adicione um carrinho com armazenamento em sessão e testes."
4. "Integre o Stripe Checkout em modo de teste."
### Deixar o contexto apodrecer
 
**Problema:** uma única sessão usada para corrigir um bug, depois uma refatoração, depois uma feature nova. As respostas ficam mais lentas e menos precisas.
 
**Solução:** `/clear` entre tarefas sem relação. Guarde o estado no `PROGRESS.md`, não na conversa.
 
### Pular a verificação
 
**Problema:** aceitar mudanças porque parecem plausíveis. Código que compila não é código que funciona.
 
**Solução:** exija testes para toda mudança, rode os testes e leia o diff. Pergunte ao Claude "o que você não testou?" antes do commit.
 
### Aprovar tudo no automático
 
**Problema:** clicar "sim" em todo pedido de permissão, ou desligar as permissões de vez, até algo apagar o diretório errado.
 
**Solução:** libere previamente os comandos seguros e frequentes no `settings.json` (`Bash(pnpm test:*)`), bloqueie os segredos e mantenha a confirmação para qualquer coisa destrutiva.
 
### Relatos de bug vagos
 
**Problema:** "não funciona" não dá nada para o Claude trabalhar.
 
**Solução:** cole o erro exato e o stack trace, os passos para reproduzir, o comportamento esperado e o real, e o ambiente. Melhor ainda: peça para o Claude escrever primeiro um teste que falhe.
 
### Não usar subagentes
 
**Problema:** investigações longas enchem o contexto principal com conteúdo de arquivos.
 
**Solução:** delegue: "Use um subagente para encontrar todos os lugares onde lemos `user.role` e me diga quais pulam a checagem de permissão."
 
## Biblioteca de prompts
 
Digite estes prompts direto numa sessão do Claude Code. Troque as partes entre colchetes e use `@caminho` para apontar o código envolvido.
 
### Arquitetura
 
**Microsserviços:** "Use o agente architect. Projete uma arquitetura de microsserviços para uma plataforma de e-commerce com serviços de usuários, catálogo, pedidos e pagamentos. Inclua API gateway, service discovery, mensageria assíncrona com RabbitMQ e tracing distribuído. Defina as fronteiras dos serviços, os padrões de comunicação e o banco de cada serviço. Explique por que cada divisão compensa o custo operacional."
 
**Schema de banco:** "Projete um schema PostgreSQL para um SaaS multi-tenant com controle de acesso por papéis, log de auditoria e soft delete. Inclua a estratégia de índices, as foreign keys e o particionamento das tabelas de alto volume. Me mostre o schema para revisão antes de escrever as migrations."
 
**Design de API:** "Projete uma API REST para um sistema de gestão de projetos como especificação OpenAPI 3.1: projetos, tarefas, comentários, anexos. Inclua paginação, filtros, ordenação, rate limiting e uma estratégia de versionamento. Salve em `docs/api/openapi.yaml`."
 
### Features
 
**Autenticação:** "Implemente autenticação com access tokens JWT, rotação de refresh token em cookies HTTP-only, MFA com TOTP, OAuth do Google e do GitHub, e verificação de e-mail. Limite as tentativas de login e bloqueie a conta por 15 minutos depois de 5 falhas. Planeje primeiro; implemente uma parte por commit, com testes."
 
**Notificações em tempo real:** "Adicione notificações em tempo real via WebSockets com canais, prioridades, preferências por usuário e confirmação de entrega. Backend em Node.js com Socket.IO, frontend como hooks React, com reconexão e fila offline."
 
**Upload de arquivos:** "Crie o upload de arquivos com arrastar e soltar, múltiplos arquivos, barra de progresso, upload em partes para arquivos grandes, prévia de imagens e armazenamento no S3. Valide tipo e tamanho no cliente e no servidor, e limpe os uploads que falharem."
 
### Debugging
 
**Análise de erro:** "Use o agente bug-fixer. Aqui estão o erro e o stack trace: [colar]. Reproduza com um teste que falhe, encontre a causa raiz e corrija."
 
**Vazamento de memória:** "Este serviço Node.js fica sem memória depois de umas 24 horas. Encontre o vazamento em @[caminho], corrija com a limpeza adequada de recursos e adicione uma métrica que teria detectado isso antes."
 
**Condição de corrida:** "@[caminho] quebra quando duas requisições chegam ao mesmo tempo. Explique a condição de corrida e corrija com transação, lock ou operação atômica, o que fizer mais sentido. Adicione um teste com requisições concorrentes."
 
### Otimização
 
**Query lenta:** "Esta query leva mais de 5 segundos com 10.000 linhas: [colar]. Rode o EXPLAIN ANALYZE, proponha mudanças de índice ou de query, aplique a melhor e mostre os tempos antes e depois."
 
**Renderização no React:** "@[componente] renderiza vezes demais. Faça o profiling e corrija com memoização, virtualização de lista ou reestruturação de estado, só onde o profiling mostrar que ajuda."
 
**Latência de API:** "Use o agente performance no GET /tasks. Meta: p95 abaixo de 100 ms. Meça primeiro, corrija o maior gargalo e me mostre os números."
 
### Documentação
 
**Documentação de API:** "Gere documentação OpenAPI para os endpoints em @[caminho], com exemplos de requisição e resposta, códigos de erro, requisitos de autenticação e limites de requisição, mais exemplos de cliente em TypeScript e Python."
 
**Guia de onboarding:** "Escreva `docs/onboarding.md`: setup no macOS, Linux e Windows, visão geral da arquitetura, fluxo do git, padrões de código, como rodar os testes, como funciona o deploy. Confirme cada comando que você listar rodando ele."
 
**Architecture Decision Record:** "Escreva um ADR sobre a migração de REST para GraphQL: contexto, alternativas consideradas, decisão, consequências, plano de rollout e de rollback. Salve em `docs/adr/`."
 
### Testes
 
**Testes unitários:** "Escreva testes unitários para @[caminho] com [Jest/Vitest/pytest]. Cubra casos de borda, caminhos de erro e limites, e faça mock dos serviços externos. Todo teste precisa verificar comportamento, não só executar código. Me diga o que ficou sem teste."
 
**Testes de integração:** "Escreva testes de integração para a API com Supertest: casos de sucesso, erros de validação, falhas de autenticação e rate limits. Use um banco de testes novo para cada suíte."
 
**Testes E2E:** "Escreva testes com Playwright para o cadastro: validação do formulário, verificação de e-mail, usuário duplicado e login depois do cadastro. Rode no Chromium, Firefox e WebKit, em viewports de desktop e mobile."
 
## Técnicas avançadas
 
### Gerenciando sessões e contexto
 
Não existe um comando para "salvar contexto", e você não precisa de um. As conversas ficam salvas automaticamente:
 
```bash
claude -c    # continua a última conversa neste diretório
claude -r    # escolhe uma conversa mais antiga para retomar
```
 
Dentro de uma sessão, `/resume` troca de conversa, `/clear` começa do zero e `/compact` resume uma conversa longa. Conhecimento que precisa durar fica em arquivos (`CLAUDE.md`, `PLAN.md`, `PROGRESS.md`), não numa conversa que você espera encontrar de novo.
 
### Trabalho em paralelo com git worktrees
 
Para rodar duas sessões do Claude em features diferentes sem que uma edite os arquivos da outra, dê a cada uma o seu próprio worktree:
 
```bash
claude --worktree
```
 
Cada sessão ganha um checkout isolado na própria branch, então uma refatoração longa pode rodar enquanto você corrige um bug em outro terminal.
 
### Modo headless para scripts
 
`claude -p` roda um único pedido sem interação e imprime o resultado, então dá para usar em scripts e pipes:
 
```bash
# Explicar um log de build com falha
cat build.log | claude -p "Explique a causa raiz desta falha em 3 linhas"
 
# Trabalho em lote, um arquivo por vez, só com as ferramentas necessárias
for f in src/legacy/*.js; do
  claude -p "Converta $f para TypeScript com tipos estritos. Rode o type checker depois." \
    --allowedTools "Read,Edit,Bash(npx tsc:*)"
done
```
 
Para migrações grandes, peça ao Claude numa sessão interativa para montar a lista de arquivos e o prompt por arquivo, e depois rode o loop.
 
### CI/CD com GitHub Actions
 
A [GitHub Action oficial do Claude Code](https://github.com/anthropics/claude-code-action) permite que qualquer pessoa com acesso de escrita mencione `@claude` numa issue ou PR para receber mudanças, respostas ou um pull request.
 
**Setup rápido:** rode `/install-github-app` dentro do Claude Code. Ele instala o Claude GitHub App, salva o secret e abre um PR com o workflow.
 
**Setup manual:** instale o [Claude GitHub App](https://github.com/apps/claude), adicione o secret `ANTHROPIC_API_KEY` (ou `CLAUDE_CODE_OAUTH_TOKEN`, gerado com `claude setup-token`, para usar sua assinatura) e adicione este workflow:
 
```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```
 
Depois, comente em qualquer issue ou PR: `@claude corrija o TypeError no componente do painel do usuário`.
 
Com o input `prompt`, a action roda sozinha, sem precisar de menção: num agendamento, em todo PR ou em qualquer evento do GitHub. Passe opções da CLI pelo `claude_args`, por exemplo `--max-turns 5` para limitar o custo. O Claude lê o seu `CLAUDE.md` em toda execução, então as mesmas regras do projeto valem no CI.
 
### Evolução em etapas
 
Construa features complexas em etapas e verifique cada uma antes da próxima:
 
1. "Crie uma página de perfil que mostre o nome e o e-mail do usuário."
2. "Adicione upload de avatar e edição do perfil na própria página."
3. "Adicione um feed de atividades ao vivo na página de perfil."
4. "Faça o profiling do carregamento da página e corrija a parte mais lenta."
Cada etapa é pequena o bastante para ser bem revisada, e você pode parar em qualquer uma com software funcionando.
 
## Recursos
 
### Documentação oficial
 
- [Visão geral do Claude Code](https://code.claude.com/docs/en/overview.md)
- [Quickstart](https://code.claude.com/docs/en/quickstart.md)
- [Memória e CLAUDE.md](https://code.claude.com/docs/en/memory.md)
- [Subagentes](https://code.claude.com/docs/en/sub-agents.md)
- [Skills](https://code.claude.com/docs/en/skills.md)
- [Guia de hooks](https://code.claude.com/docs/en/hooks-guide.md)
- [MCP](https://code.claude.com/docs/en/mcp.md)
- [Modo headless](https://code.claude.com/docs/en/headless.md)
- [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)
- [Boas práticas](https://code.claude.com/docs/en/best-practices.md)
### Código e comunidade
 
- [Claude Code no GitHub](https://github.com/anthropics/claude-code) (issues e changelog)
- [GitHub Action do Claude Code](https://github.com/anthropics/claude-code-action)
- [Discord da Anthropic](https://www.anthropic.com/discord)
### Aprendizado
 
- [Claude Code 101 na Claude Academy](https://academy.claude.com/courses/claude-code-101) (gratuito)
## Como contribuir
 
Contribuições são bem-vindas: boas práticas, exemplos reais, correções, seções novas. Abra uma issue ou um pull request. Se você adicionar um comando ou formato de arquivo, inclua o link da página da documentação oficial que o confirma.
 
