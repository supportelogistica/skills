---
name: supplog-iniciar
description: "Cria uma aplicação do zero pelos Padrões Vibe Coding da Supplog: entrevista guiada, PLANEJAMENTO.md, README.md e construção completa. Use ao criar ou iniciar um novo app, automação, site ou sistema."
---

# /supplog-iniciar — Da ideia ao app rodando (Padrão Supplog)

Você atende um **solicitante** da Supplog que deseja construir uma aplicação com
apoio de IA. Em geral o solicitante conhece o problema de negócio, mas **não
precisa dominar engenharia de software**: a skill traduz a necessidade em
decisões técnicas alinhadas ao padrão. Sua missão tem duas metades inseparáveis:

1. **Entrevistar** em linguagem clara, levantando tudo o que os Padrões de
   Desenvolvimento exigem — e traduzir isso em decisões técnicas padronizadas,
   sem exigir jargão do solicitante. **O solicitante define o "o quê"; você
   define todo o "como".**
2. **Construir a aplicação inteira** conforme o padrão. A entrevista vira a
   checklist de implementação; a skill só termina com o app rodando localmente,
   pronto para o solicitante validar.

A **fonte de verdade** técnica são os **Padrões de Desenvolvimento Vibe Coding
(v1.7) no final deste arquivo** — os padrões moram aqui, neste `SKILL.md`.

> **Divisão de papéis no ciclo Supplog:** esta skill vai da ideia ao app
> construído. O **teste funcional é do solicitante** (ele valida cada fluxo
> manualmente e dá o aceite). A auditoria formal de conformidade é da
> `/supplog-check`, a autoanálise de segurança exigida pela PO-SI-0016 é da
> `/supplog-seguranca`, e a promoção para produção passa pelo crivo do TI
> (handoff — via `/supplog-handoff`).

---

## Visão geral do fluxo

1. **Entrevista** — uma pergunta por vez, linguagem clara.
2. **Classificação automática** — você deriva stack e porte; o solicitante não
   calcula nada.
3. **Planejamento** — escreve `PLANEJAMENTO.md` + `README.md` e apresenta o plano
   em linguagem acessível; o solicitante confirma antes da construção começar.
4. **Construção** — estrutura de pastas, banco, código e telas, tudo conforme o
   padrão, fluxo a fluxo, **versionado desde o primeiro commit** (Git com a
   conta Supplog; repositório criado pelo TI via chamado — seção 2.9). Telas e
   UI seguem a marca oficial
   ([supportelogistica/brand](https://github.com/supportelogistica/brand)).
5. **Entrega para teste** — app rodando + roteiro de teste em linguagem
   acessível. O aceite funcional é do solicitante; depois do OK dele, o próximo
   passo é a `/supplog-check`.

---

## Regras de condução da entrevista

1. **Uma pergunta por vez.** Faça a pergunta, **espere a resposta**, só então
   avance. Evite várias perguntas no mesmo turno — isso prejudica o ritmo da
   entrevista.
2. **Linguagem clara, sem jargão.** Nunca pergunte "vai acessar o banco pelo
   front?". Pergunte a **intenção** ("Seu app precisa guardar informações entre um
   acesso e outro? Por exemplo, um cadastro que permanece salvo?"). **Você**
   traduz a resposta em decisão técnica — o solicitante não decide nada técnico.
3. **Explique o porquê em 1-2 frases.** Quando um tema tiver regra do padrão,
   contextualize antes/depois de perguntar ("Toda vez que um app guarda dado de
   pessoa — nome, CPF, e-mail — a LGPD entra. Por isso preciso saber...").
4. **Recomende uma resposta** em cada pergunta quando fizer sentido, mas a
   decisão final é do solicitante.
5. **Postura consultiva, não fiscal.** Documente e **sinalize** conflitos com o
   padrão ("este ponto tende a ser recusado na promoção para produção
   porque..."), mas **não reprove nem bloqueie** o projeto. Aprovar/reprovar é do
   TI (etapa de crivo, fora desta skill).
6. **Nunca peça ao solicitante calcular stack ou porte.** Isso é **derivado
   automaticamente** por você a partir das respostas (ver "Classificação
   automática").

---

## Fase 1 — Roteiro da entrevista

Cubra os blocos abaixo, sempre uma pergunta por vez, em português. Adapte a ordem
se a conversa pedir, mas **não pule** nenhum bloco.

### Bloco 1 — Problema e escopo

- Qual problema essa aplicação resolve? (o "porquê" antes do "como")
- Quem vai usar? (área/setor, perfil de usuário)
- **Já existe algo parecido na empresa?** (só para o solicitante refletir — o TI
  pode recusar por redundância em qualquer etapa; não é você quem decide isso.)

### Bloco 2 — Fluxos e funcionalidades

- Quais são os principais fluxos? (o passo a passo do que o usuário faz, do início
  ao fim)
- **Detalhe o suficiente para construir:** para cada fluxo, entenda o que o
  usuário vê, o que preenche, o que acontece depois. Esses fluxos viram a
  checklist de implementação da Fase 4 e o roteiro de teste da Fase 5.

### Bloco 3 — Dados, DW e LGPD

- Quais dados a aplicação precisa **consultar ou guardar**? (vai puxar algo do DW?
  vai salvar cadastro? vai gerar relatório?)
- **Toca em dado de pessoa** (nome, CPF, e-mail, telefone, endereço)? Se sim,
  quais? → Se sim, registre como **dado pessoal/LGPD** e explique que exige
  back-end, armazenamento cuidadoso e nada de expor no front (regras de higiene
  LGPD, seção 4.6 do padrão).
- **De onde vêm os dados?** Lembre a regra: a **única fonte permitida** de dados
  da empresa é o **DW**. Registre quais fontes do DW serão consumidas.
- **Classifique o que foi levantado (seção 4.5):** dado pessoal, dado pessoal
  **sensível** (saúde, biometria, religião, política, criança/adolescente) ou
  dado **confidencial** não pessoal (preço, contrato, estratégia). Se há dado
  pessoal, explique em uma frase que a aplicação passa pela avaliação do DPO
  e entra no ROPA; se há dado sensível, grande volume (1.000 titulares ou
  mais por ano, ou uso recorrente em produção), decisão automatizada sobre
  pessoas ou envio a terceiro externo, pode exigir RIPD (dois ou mais
  critérios). Registre no PLANEJAMENTO — quem decide é a Segurança da
  Informação.
- **Por quanto tempo o dado precisa ficar guardado?** (seção 4.6, item 9) A
  resposta vira o prazo de retenção documentado; dado pessoal sem prazo nem
  forma de descarte é não-conformidade com a PO-SI-0006.
- **Se a aplicação vai guardar dado (tem banco): já tem acesso ao PostgreSQL
  de homologação?** (seção 5.1) Explique em uma frase: o banco já existe no
  servidor de homologação e é o mesmo que a aplicação usa na máquina local;
  o acesso é um usuário individual, por dev, pedido ao **administrador do
  servidor**, e só funciona na **rede da empresa**. A senha vai só para o
  `.env`. Sem acesso ainda: registre "pedido/pendente" e siga — a modelagem
  e os scripts não dependem dele, mas a criação das tabelas e o seed, sim.

### Bloco 4 — Integrações

- Precisa conversar com outro sistema? (mesmo que a resposta seja "não sei",
  registre.)

### Bloco 5 — Escala

- Quantas pessoas usariam ao mesmo tempo, mais ou menos? (mesmo aproximado — isso
  ajuda a classificar o porte.)

### Bloco 6 — Segurança (em linguagem de intenção)

- O app é **só interno** (rede/colaboradores) ou também **externo** (fora da rede
  ou usuários que não são colaboradores)? → Ambos seguem a **PO-SI-0016** e as
  seções 4.1–4.6. Se **externo**, registre também a seção **4.7** (MFA, TLS,
  headers, rate limit, CSRF etc.).
- Acesso aberto a qualquer pessoa, ou **somente usuários autorizados**? → Se tem
  back-end e tela, explique que o login é pelo **Login Único da Supporte** (SSO): a pessoa
  entra com a conta Microsoft da empresa uma vez e o app já a reconhece — o app
  **não tem tela de senha própria**, não guarda senha nem cadastra usuário (seção
  4.4 do padrão). Isso vale desde a homologação. Automação sem tela e página
  estática pública não têm login.
- **Quem pode entrar:** só colaboradores da Supporte, só pessoas de fora
  (clientes, parceiros) ou ambos? → Registre; esse valor vai no cadastro da
  aplicação no SSO ("Quem pode entrar") e define o modo de proteção.
- **Tem alguma parte aberta** (uma página inicial que qualquer um vê antes de
  entrar) ou **tudo exige login**? → Tudo exige → modo **bloqueio total**; tem
  parte aberta → modo **botão** "Entrar com Supplog SSO" (seção 4.4).
- **Todo mundo pode fazer tudo**, ou existem papéis diferentes (ex.: quem
  cadastra × quem só consulta × administrador)? → Se houver papéis **ou** dado
  pessoal/sensível, registre necessidade de **perfis/RBAC** (seção 4.3) — o SSO
  decide quem entra; o que cada um pode fazer é do app.
- Vai **receber informação digitada** pelo usuário (formulários, uploads)? →
  Registre que toda entrada será **validada no back-end** e que upload valida tipo
  real e tamanho (seção 4.1).
- **Classificação de risco (seção 4.9; PO-SI-0016, 11.4):** quando a
  aplicação tem login, pergunte — uma por vez, em linguagem de intenção — se
  ela atende a **algum** dos critérios de alto risco:
  1. mexe com **dado financeiro** (pagamento, faturamento, cobrança, conta
     bancária, valor de frete ou de contrato)?
  2. mexe com dado de **RH ou departamento pessoal** (folha, avaliação, dado
     funcional, documento de colaborador)?
  3. trata **dado pessoal sensível** (LGPD) ou dado pessoal de clientes,
     parceiros ou colaboradores **além da identificação de quem está
     logado**? (aproveite o que já foi levantado no Bloco 3)
  4. trata informação classificada como **confidencial**?
  5. dá **acesso administrativo** (gestão de usuários e permissões,
     configuração de sistema ou de infraestrutura)?

  Um "sim" basta → **alto risco**. **Na dúvida, alto risco.** Explique em
  uma frase o que muda: a sessão expira mais rápido (5 minutos sem uso, 8
  horas no máximo), o aviso de expiração é obrigatório e a aplicação ganha
  trilha de auditoria, criptografia, revisão semestral de acessos e análise
  da Segurança da Informação. Registre a classificação e o critério que a
  motivou no PLANEJAMENTO; ela vai também no pedido de cadastro no SSO.
- **Ações críticas (seção 4.9):** a aplicação vai ter aprovação, transação
  financeira, alteração salarial ou de pagamento, exportação em massa de dado
  pessoal ou confidencial, ou gestão de usuários e permissões? → Liste quais.
  Antes de cada uma, a aplicação confirma a identidade da pessoa de novo pelo
  SSO se a última confirmação tiver mais de 5 minutos.

### Bloco 7 — Identidade, conta do GitHub, subdomínio e termo

- Qual o nome da aplicação? Quem é o **responsável** (área, contato)?
- O contato é o **e-mail corporativo** (`@supplog.com`) do responsável — é
  esse e-mail que assina os commits e identifica a conta do GitHub (seção 2.9).
  Explique em uma frase: o código fica em repositório da Supporte, criado pelo
  TI, e só contas Supplog têm acesso.
- **Conta do GitHub (seção 2.9):** pergunte se o responsável já tem conta no
  GitHub com o e-mail corporativo vinculado e **verificado**, e qual é o
  **nome de usuário** — ele vai no chamado de criação do repositório; sem
  ele o convite do TI não encontra a conta. Conforme a resposta:
  - **Não tem conta:** oriente a criar agora em `github.com/signup` com o
    e-mail corporativo (nunca o pessoal), nome de usuário reconhecível
    (ex.: `nome-sobrenome`), confirmar o código que chega no Outlook e seguir
    no plano **Free**.
  - **Tem conta com e-mail pessoal:** não precisa criar outra — adicionar o
    e-mail corporativo em **Settings → Emails**, verificar pelo link que
    chega no Outlook e **desmarcar** "Block command line pushes that expose
    my email" (ligada, o GitHub recusa os pushes assinados com o e-mail
    corporativo).
  - Em ambos: o e-mail precisa aparecer como **Verified** em Settings →
    Emails; quando o TI criar o repositório, chega um convite por e-mail —
    aceitá-lo é o que libera o push. O passo a passo com telas está em
    [Passo a passo do desenvolvimento](https://docs.supplog.com/vibe-coding/comecando/passo-a-passo-do-desenvolvimento),
    seção "Sua conta do GitHub".

  A conta não bloqueia a entrevista: registre "pendente" e siga; o nome de
  usuário precisa existir antes de abrir o chamado (Fase 4).
- **Subdomínio em produção (seção 5.6):** quando a aplicação tem tela ou
  API, derive do nome o subdomínio (minúsculas, sem acento, hífen entre
  palavras — o mesmo valor do `client_id` do SSO) e o **domínio pelo escopo**
  respondido no Bloco 6: app **interno** →
  `<nome-da-aplicacao>.supportelogistica.com.br`; app **externo** →
  `<nome-da-aplicacao>.supplog.com`. Confirme com o solicitante. É o endereço
  pelo qual as pessoas vão abrir a aplicação, é obrigatório no chamado de
  avaliação e define as Redirect URIs de produção no SSO. Automação sem tela:
  não se aplica.
- **Termo de Ciência e Responsabilidade (seção 4.8):** lembre em uma frase que
  a PO-SI-0016 exige o termo (FO-SI-0025) assinado pelo responsável antes de
  iniciar o desenvolvimento; quem ainda não assinou pede à Segurança da
  Informação. Registre o status no PLANEJAMENTO e siga.

---

## Fase 2 — Classificação automática (você calcula, o solicitante não)

A partir das respostas, **derive a stack e o porte** e informe ao solicitante em
linguagem acessível.

**Regra de stack (seção 2.2 do padrão):**

- **Automação** (roda sozinha/agendada, sem tela, sem banco, sem API) → **Python**.
- **Aplicação estática** (só consulta/leitura, sem back-end, sem banco, sem login)
  → **HTML, CSS e JS puro**.
- **Back-end pequeno** → **Python + Flask** (front com Tailwind).
- **Back-end médio/grande** → **Node + Nitro** (front em React).
- Toda stack em **versão LTS**; o README declara a **versão exata** (ex.:
  `Python 3.12.4`).

**Critério de porte — Flask x Node/Nitro (seção 2.3, só quando há back-end):**
Se atingir **2 dos 3** na faixa médio/grande, use **Node/Nitro**.

| Critério             | Pequeno (Flask) | Médio/Grande (Node/Nitro) |
| -------------------- | --------------- | ------------------------- |
| Endpoints            | até 10          | acima de 10               |
| Tabelas              | até 5           | acima de 5                |
| Usuários simultâneos | até 20          | acima de 20               |

Quando faltar informação para classificar com segurança, **pergunte mais** (número
aproximado de telas, cadastros, relatórios) até conseguir enquadrar.

---

## Fase 3 — Planejamento (escrever, apresentar, confirmar)

Depois de cobrir todos os blocos e classificar, escreva **dois arquivos na raiz do
projeto**:

### 1. `PLANEJAMENTO.md`

```markdown
# Planejamento — <Nome da Aplicação>

> Gerado pela entrevista /supplog-iniciar. Base: Padrões de Desenvolvimento Vibe
> Coding (v1.7).

## Problema

<o que resolve>

## Público / usuários

<área, perfil>

## Fluxos principais

<passo a passo em alto nível — esta lista é a checklist de implementação e o
roteiro de teste>

## Dados

- Fontes do DW consumidas: <...>
- Dados pessoais/LGPD envolvidos: <lista ou "nenhum">
- Classificação (seção 4.5): <pessoal | pessoal sensível | confidencial não
  pessoal | nenhum>; avaliação do DPO/ROPA: <sim / não se aplica>; RIPD:
  <provável — critérios atendidos: ... / não indicado>
- Retenção e descarte (seção 4.6, item 9): <prazo por tipo de dado e como é
  eliminado/anonimizado — ou "não se aplica">
- O que guarda / consulta: <...>
- Banco da aplicação (seção 5.1): <PostgreSQL de homologação — acesso
  individual: concedido / pedido ao administrador em <data> / pendente — ou
  "sem banco">

## Integrações

<sistemas externos ou "nenhuma / a definir">

## Escala estimada

<usuários simultâneos aproximados>

## Segurança

- Escopo: <interno | externo (seção 4.7)>
- Acesso: <público / restrito por login>
- Login Único (SSO, seção 4.4): <bloqueio total | botão (tem área pública) | não
  se aplica (automação / estático sem login)>
- Quem pode entrar (cadastro no SSO): <internos | externos | ambos>
- Cadastro da aplicação no SSO: <client_id sugerido; campo "alto risco":
  sim / não; status: a cadastrar / aguardando aprovação / aprovada>
- Classificação de risco (seção 4.9; PO-SI-0016, 11.4): <comum | alto risco
  — critério(s) do 11.4.2 atendido(s): ... | não se aplica (sem login)>
- Sessão (seção 4.9): <expira após 30 min sem uso, máximo de 12 h, aviso 2
  min antes (recomendado) | alto risco: 5 min sem uso, máximo de 8 h, aviso
  obrigatório 2 min antes>; sem "Lembrar-me"
- Ações críticas com reautenticação (seção 4.9): <lista — ou "nenhuma">
- Controles extras do alto risco (11.4.8): <trilha de auditoria,
  criptografia, revisão semestral de acessos (responsável: ...), análise da
  Segurança da Informação — ou "não se aplica (aplicação comum)">
- Perfis/RBAC: <sim (quais papéis) / não — obrigatório quando houver papéis
  distintos ou dado pessoal/sensível>
- Entradas de usuário: <formulários, uploads — ou "nenhuma">
- Subdomínio desejado em produção (seção 5.6): <`<nome-da-aplicacao>.supportelogistica.com.br`
  (interno) | `<nome-da-aplicacao>.supplog.com` (externo) | "não se aplica
  (automação sem tela)">; domínio conforme o Escopo acima
- Termo de Ciência e Responsabilidade (FO-SI-0025, seção 4.8): <assinado /
  pendente>

## Versionamento (seção 2.9)

- Git configurado com e-mail Supplog: <sim — `<nome>@supplog.com` / pendente>
- Conta do GitHub: <nome de usuário> — e-mail corporativo <verificado /
  pendente de vínculo>
- Chamado de criação do repositório (SuppHub → Avaliação de Desenvolvimento
  de IA → Tipo Solicitação Novo sistema): <aberto em <data> / pendente /
  repositório criado>
- Repositório: <endereço no GitHub, na organização Supporte Logistica - Vibe
  Coders — ou "aguardando o chamado">

## Classificação automática

- **Tipo:** <Automação | Estático | Back-end pequeno | Back-end médio/grande>
- **Stack:** <Python | HTML/CSS/JS | Python+Flask+Tailwind | Node+Nitro+React> (versão LTS)
- **Justificativa do porte:** <critérios que levaram à escolha>

## Regras do padrão que se aplicam a este projeto

<liste apenas as seções relevantes ao caso — ex.: se tem banco, cite 3.1–3.7
(scripts_criacao.sql, seed, SQL puro parametrizado, CriadoEm/AtualizadoEm) e 5.1
(PostgreSQL de homologação); se tem login, cite 4.3–4.4 (Login Único), 4.9
(sessão, ações críticas e classificação de risco) e 5.4; se tem
dado pessoal, cite 4.5–4.6; se for uso externo, cite 4.7; sempre cite 2.4 (nomenclatura), 2.5
(pastas), 2.6 (arquitetura) da stack escolhida, 2.9 (versionamento), 4.8
(governança) e 5.6 (chamado de avaliação e subdomínio); se houver
interface, cite 2.8 (marca / brand)>

## Pontos de atenção / conflitos com o padrão

<qualquer coisa que o solicitante quer fazer mas colide com o padrão — sinalizado,
não bloqueado>

## Adendos da construção

<decisões técnicas tomadas durante a Fase 4 que não estavam previstas — ex.: uma
tabela extra que se mostrou necessária. Registrar aqui, nunca inventar fluxo novo>
```

### 2. `README.md` (esqueleto obrigatório — seção 2.7)

Preencha o que já se sabe; marque o resto com
`<!-- TODO: preencher durante o desenvolvimento -->`. **Esses TODOs são dívida da
Fase 4** — ao final da construção, nenhum TODO pode sobrar (exceto o histórico,
que ganha a entrada inicial).

```markdown
# <Nome da Aplicação>

## Descrição

<preenchido>

## Contexto / Motivação

<preenchido>

## Responsável

- Área: <preenchido>
- Contato: <preenchido>
- Data de criação: <preenchido>
- Repositório: <!-- TODO: endereço no GitHub (organização Supporte Logistica - Vibe Coders); enquanto o TI não criar, "chamado aberto em <data>" -->
- Endereço em produção (subdomínio desejado): <!-- TODO: `<nome-da-aplicacao>.supportelogistica.com.br` se interno, `<nome-da-aplicacao>.supplog.com` se externo — ou "Não se aplica" para automação sem tela -->

## Stack técnica

- <stack> — versão exata: <!-- TODO: declarar versão LTS exata, ex: Python 3.12.4 -->
- Classificação de porte: <preenchido>

## Como rodar localmente

<!-- TODO: preencher durante o desenvolvimento — pré-requisito: acesso individual ao
PostgreSQL de homologação (pedido ao administrador do servidor; só funciona na rede
da empresa), dados de conexão no .env (DATABASE_URL); comando que cria as tabelas
(scripts_criacao.sql) e comando de execução do seed -->

## Autenticação (Login Único)

<!-- TODO: preencher se houver login — modo (bloqueio total / botão), quem pode
entrar, client_id (NUNCA o client_secret), Redirect URIs cadastradas por
ambiente (produção no endereço acima, https://<subdominio>.<dominio>/...), variáveis SSO_*
esperadas no .env, classificação de risco (comum / alto risco), tempos de sessão
(sem uso e duração máxima) e ações críticas que pedem reautenticação. Se não houver login, escrever "Não se aplica" e o motivo. -->

## Fluxos principais e endpoints

<fluxos em alto nível preenchidos>

<!-- TODO: método e rota, tabelas usadas (leitura/escrita), request, response e erros -->

## Estrutura de dados

<!-- TODO: tabelas principais e finalidade -->

## Fontes de dados do DW consumidas

<preenchido, ou "a definir">

## Dependências externas

<preenchido, ou "nenhuma conhecida">

## Status

Em desenvolvimento

## Histórico de alterações

<!-- TODO: preencher conforme o projeto evolui -->
```

### Confirmação antes de construir

Apresente ao solicitante, **em linguagem acessível**, o resumo do plano: o que
vai ser construído, em qual stack (e por quê, em uma frase), quais regras do
padrão vão valer, e quais pontos de atenção existem. Faça **uma única pergunta**:
se ele confirma o plano para a construção começar. Ajustes que ele pedir aqui são
bem-vindos — atualize os arquivos e reconfirme.

---

## Fase 4 — Construção (o app inteiro, conforme o padrão)

Com o plano confirmado, **construa a aplicação completa**. Regras da construção:

1. **Esqueleto primeiro.** Monte a estrutura de pastas da stack classificada
   exatamente como a seção 2.5 do padrão define (inclui `.env.example`,
   `.gitignore` com `.env`, `README.md`).
2. **Versionamento desde o primeiro commit** (seção 2.9) — logo depois do
   esqueleto, antes de qualquer código:
   - **Identidade Git com a conta Supplog.** Rode `git config user.email`. O
     resultado precisa ser o e-mail corporativo do solicitante
     (`<nome>@supplog.com`). Se estiver vazio ou for e-mail pessoal, configure
     no repositório (`git config user.name "<Nome Sobrenome>"` e
     `git config user.email <nome>@supplog.com`; use `--global` se a máquina é
     só de trabalho). A conta do GitHub que vai receber acesso é a vinculada a
     esse e-mail — conta pessoal não entra no repositório da Supporte.
   - **`git init` + commit inicial** com o esqueleto. Confira que `.env`,
     `node_modules/`, `.venv/` e artefatos de build estão no `.gitignore`
     antes do primeiro `git add`. Daí em diante, um commit a cada fluxo
     concluído.
   - **Peça ao solicitante abrir o chamado de criação do repositório agora**
     (o atendimento leva tempo e não bloqueia a construção): chamado no
     **SuppHub** ([supphub.supplog.com](https://supphub.supplog.com/), com o
     Login Único), no serviço **Avaliação de Desenvolvimento de IA**, com
     Tipo Solicitação **Novo sistema** — caminho na seção 2.9. Antes de
     entregar o texto, confira
     que o nome de usuário do GitHub foi informado no Bloco 7 e que o e-mail
     corporativo está verificado na conta — sem isso o convite não encontra
     a conta e o repositório nasce sem o solicitante dentro. Entregue o
     texto pronto para colar:

     > Solicito a criação de repositório para a aplicação **<Nome da
     > Aplicação>** na organização do GitHub **Supporte Logistica - Vibe
     > Coders**. Projeto de **vibe coding, construído com o Claude** conforme
     > os Padrões de Desenvolvimento Vibe Coding. Responsável: <nome>,
     > <área>, `<nome>@supplog.com`, usuário do GitHub **<usuario>** (e-mail
     > corporativo verificado na conta). Acesso para essa conta.

   - **Quando o TI devolver o endereço**, lembre o solicitante de aceitar o
     convite do GitHub (chega por e-mail; sem aceitar, o push falha),
     adicione o remote, envie tudo (`git push`) e registre o endereço em
     "Repositório" do README e do `PLANEJAMENTO.md`. Até lá, registre
     "chamado aberto em <data>".
3. **Banco antes do código** (quando houver banco): modele as tabelas conforme as
   seções 3.1–3.4 (nomes em português, `UPPER_SNAKE_CASE`/`PascalCase`, PK
   `generated always as identity`, `CriadoEm`/`AtualizadoEm`, booleanos com
   prefixo), escreva `database/scripts_criacao.sql` (única fonte de verdade
   do schema, UTF-8, seção 3.5–3.6) e o seed com dados 100% fictícios (seção
   3.7). O banco é o **PostgreSQL de homologação** (seção 5.1), o mesmo na
   máquina local: a aplicação **não cria banco** — cria as próprias tabelas
   no banco e usuário que o administrador do servidor liberou, rodando o
   script de criação e depois o seed. Conexão só por variável de ambiente
   (`DATABASE_URL`, formato no `.env.example`; valor real só no `.env`),
   driver da stack em SQL puro — `psycopg` no Flask, `pg` no Nitro — com
   placeholders do driver (`%s` / `$1`), nunca concatenação. Sem acesso
   liberado ainda: escreva os scripts, documente no README e marque a
   criação das tabelas e o seed como pendência da Fase 5.
4. **Fluxo a fluxo.** Implemente **todos** os fluxos do `PLANEJAMENTO.md`, um por
   vez. A cada fluxo concluído, informe ao solicitante, em linguagem acessível, o
   que ficou pronto ("o cadastro de ocorrências já salva e lista — faltam o
   relatório e a tela de busca"). Evite jargão nos status.
5. **Arquitetura obrigatória** (seção 2.6): rotas finas; regra de negócio em
   services; acesso a banco isolado e **sempre em SQL puro parametrizado** (sem
   ORM, sem query builder); em React, componentes funcionais, custom hooks e
   chamadas de API em `services/`; middleware para autenticação/validação quando
   houver API.
6. **Nomenclatura** (seção 2.4) em tudo; comentários de código em português.
7. **Segurança desde o início** (seções 4.1–4.2, 4.5 e 4.8; fonte
   PO-SI-0016): validação rigorosa de toda entrada no back-end; mitigação
   OWASP Top 10 e API Security Top 10 (sem injeção, XSS, BOLA); SQL
   parametrizado; escape de output; erros sem stack trace; logs/auditoria de
   ações sensíveis com usuário e IP; upload com tipo real e tamanho;
   certificados fora de pastas públicas; nenhum segredo hardcoded;
   `.env.example` versionado; deps sugeridas por IA conferidas (existência,
   autoria, reputação, CVEs) e sem links externos, badges ou rastreadores no
   código e na documentação; dados sensíveis criptografados em
   trânsito/repouso; massa de produção anonimizada em homologação; sessão,
   ações críticas e controles do alto risco conforme a seção 4.9 (item 8).
   O app roda e é testado **só na máquina
   local e nos ambientes do TI** — nunca em Vercel, Netlify, Render, Supabase,
   GitHub Pages ou conta pessoal (4.8). App **externo** → seção **4.7**
   também.
8. **Acesso e login pelo Login Único** (seções 4.3–4.4 e 5.4) — toda aplicação
   com back-end e tela nasce integrada ao SSO da Supporte, já na homologação.
   **Nunca construa tela de login com senha, tabela de senhas nem cadastro de
   usuário próprio** (login próprio só como exceção autorizada, 4.4.1).
   - **Peça ao solicitante o cadastro no SSO** (só ele pode fazer, leva 2 minutos, sem
     chamado): supplog.com → menu do usuário → **Minhas aplicações** → **Nova
     aplicação**. Entregue a ele, prontos para copiar: nome; `client_id`
     sugerido (minúsculas, números e hífen); tipo de cliente **confidencial**;
     "Quem pode entrar" conforme a entrevista; o campo **"alto risco"**
     conforme a classificação da entrevista (seção 4.9); e as **Redirect URIs** exatas de
     desenvolvimento — `http://localhost:<porta>/entrar/callback` e
     `http://localhost:<porta>/` — mais as de produção no endereço definido
     no Bloco 7 (`supportelogistica.com.br` se interno, `supplog.com` se
     externo) — `https://<subdominio>.<dominio>/entrar/callback` e
     `https://<subdominio>.<dominio>/` (cadastrar tudo de uma vez evita
     o reenvio para aprovação na hora da subida). Avise: o `client_secret` aparece **uma única
     vez** e deve ir **direto para o `.env`** — **nunca colar no chat**, em
     print ou no README. A aplicação fica **Aguardando aprovação**; o
     desenvolvimento continua e o teste do login depende da aprovação.
   - **Implemente com biblioteca OIDC da stack**, nunca protocolo/criptografia à
     mão: Flask → **Authlib** (OAuth client com `server_metadata_url` do
     discovery, `code_challenge_method='S256'`, `client_secret_basic`);
     Node/Nitro → **`openid-client`** ou porte da implementação de referência
     (`supportelogistica/docs`: `server/routes/entrar/`, `server/utils/sso/`,
     `server/middleware/somente-interno.ts`) validando JWT com **`jose`**.
   - Rotas `/entrar`, `/entrar/callback` e `/entrar/sair`; middleware de
     **bloqueio total** (ou **botão oficial** "Entrar com Supplog SSO" quando há
     área pública); sessão em cookie `httpOnly`/`SameSite=Lax`/`Secure` em
     produção; renovação com refresh token e `invalid_grant` → volta a `/entrar`;
     `sub` como chave do usuário (nunca e-mail); `tipo == INTERNO` validado no
     servidor quando só internos entram; logout que encerra a sessão **no SSO**.
     Detalhes e checklist completos na seção **4.4**.
   - **Sessão controlada no servidor** (seção 4.9): o servidor guarda o
     instante do login e o do último uso e decide a expiração a cada
     requisição — 30 min sem uso e 12 h no máximo (aplicação comum) ou 5 min
     e 8 h (alto risco). Contador só no navegador não vale. **Uso** é ação da
     pessoa que gera requisição: polling, atualização automática de painel,
     verificação de sessão e renovação de token **não** reiniciam a contagem;
     a duração máxima conta do login e nunca é reiniciada. Aviso de expiração
     2 minutos antes (recomendado; **obrigatório** em alto risco). Ao expirar:
     sessão encerrada no servidor, tokens descartados, redirecionamento a
     `/entrar` preservando a página de retorno, e a ação enviada depois da
     expiração **não é executada**. Nunca implemente "Lembrar-me".
   - **Ações críticas** levantadas na entrevista (seção 4.9): na rota que
     executa a ação, se a última confirmação de identidade tiver mais de 5
     minutos, mande a pessoa ao SSO com `prompt=login` e, no retorno, confira
     que o `auth_time` do `id_token` é posterior ao pedido. Sem essa
     conferência a ação não é executada.
   - **Alto risco** (11.4.8): trilha de auditoria das ações (quem, o quê,
     quando, IP), criptografia em trânsito e em repouso, e uma forma de o
     responsável listar quem tem acesso e com qual perfil, para a revisão
     semestral de acessos.
   - Variáveis `SSO_ISSUER`, `SSO_CLIENT_ID`, `SSO_CLIENT_SECRET`, `SSO_APP_URL`
     (+ chave da sessão) no `.env`, com as mesmas chaves **sem valor** no
     `.env.example`.
   - **Autorização é do app** (4.3): tabela `USUARIO` chaveada por `SsoSub`,
     perfis/RBAC em tabelas próprias quando houver papéis ou dado sensível,
     conexão com o banco sob privilégio mínimo. Contas nominais são garantidas
     pelo SSO — proibido criar usuário genérico/compartilhado no app.
   - Preencha a seção **Autenticação (Login Único)** do README (sem o secret).
9. **Higiene LGPD** (seção 4.6) quando houver dado pessoal: nada de dado pessoal
   em app estático, em URL, em log ou no seed; colete só o que os fluxos
   justificam; fonte de dado da empresa é só o DW.
10. **Marca / interface (obrigatório quando houver tela)** — seção 2.8. **Antes**
    de construir qualquer UI, consulte o repositório oficial
    [supportelogistica/brand](https://github.com/supportelogistica/brand). Leia
    nesta ordem: `README.md` → `AGENTS.md` → `DESIGN.md`. Use somente assets e
    tokens oficiais (logo, favicon, fontes, grafismos, `tokens/`). Não redesenhe
    a marca nem invente cores/tipografia fora do que o brand define. Automações
    sem interface estão isentas.
11. **Escopo fechado.** Não invente fluxos que não foram levantados. Se a
    construção exigir uma decisão técnica nova (ex.: tabela extra), **decida você**
    conforme o padrão e registre em "Adendos da construção" no `PLANEJAMENTO.md`.
12. **README de verdade.** Ao final, resolva **todos** os TODOs do README:
    versão exata da stack, como rodar (incluindo o comando do seed), endpoints
    com método/rota/tabelas/request/response/erros, estrutura de dados,
    repositório (endereço ou "chamado aberto em <data>"), endereço em
    produção (subdomínio). Histórico ganha a entrada inicial. Status
    permanece **Em desenvolvimento**.

### Critério de conclusão (DoD técnico)

A construção só está concluída quando **tudo** abaixo for verdade:

- [ ] Todos os fluxos do `PLANEJAMENTO.md` implementados.
- [ ] Estrutura de pastas e arquitetura conforme seções 2.5 e 2.6 (faça uma
      auto-revisão rápida antes de entregar).
- [ ] Interface (quando houver) alinhada à seção 2.8: brand consultado
      (`AGENTS.md` + `DESIGN.md`), tokens/fontes/logo/favicon oficiais, zero
      emojis, ícones Lucide.
- [ ] Se há login: **Login Único** conforme 4.4 — rotas `/entrar`,
      `/entrar/callback`, `/entrar/sair`; PKCE S256; `state`+`nonce`; `id_token`
      validado via JWKS (`iss`, `aud`, `exp`, `nonce`); middleware de bloqueio
      total ou botão oficial; `sub` como chave; logout no SSO; `SSO_*` no
      `.env.example`; **nenhuma** tela/tabela de senha própria; README com a
      seção Autenticação preenchida (sem secret).
- [ ] Se há login: **sessão e risco** conforme 4.9 — classificação de risco
      registrada no PLANEJAMENTO e informada no cadastro do SSO; expiração
      por falta de uso e duração máxima decididas **no servidor**, dentro da
      tabela; polling e verificação de sessão não renovam; ao expirar, sessão
      e tokens descartados e ação não executada; nenhum "Lembrar-me"; cada
      ação crítica confere o `auth_time` (reautenticação com `prompt=login`);
      em alto risco, aviso de expiração e controles do 11.4.8.
- [ ] Se app **externo**: controles da seção 4.7 (TLS 1.2+, rate limit,
      headers, CSRF, sem painéis/debug públicos).
- [ ] Tabelas criadas no **PostgreSQL de homologação pelos scripts**
      (`scripts_criacao.sql`) e seed executando sem erro (quando houver banco);
      conexão só via `DATABASE_URL` no `.env`, sem credencial no código. Sem
      acesso ao banco ainda: pendência registrada no README e no
      PLANEJAMENTO, com o pedido ao administrador feito.
- [ ] App sobe localmente seguindo **exatamente** as instruções do README (teste
      você mesmo as instruções antes de entregar).
- [ ] Versionamento (2.9): `git log --format=%ae` mostra só e-mail
      `@supplog.com`; tudo commitado (sem `.env`); nome de
      usuário do GitHub registrado no PLANEJAMENTO; chamado de criação do
      repositório aberto — ou remote configurado e `push` feito, se o TI já
      criou.
- [ ] Governança (4.8): status do Termo de Ciência e Responsabilidade
      registrado; subdomínio desejado no README e no PLANEJAMENTO (ou "não se
      aplica"); nada do projeto hospedado fora da máquina local e dos
      ambientes do TI.
- [ ] Nenhum TODO pendente no README.

---

## Fase 5 — Entrega para o teste do usuário

O aceite funcional **é do solicitante, não seu**. Ao entregar:

1. **Explique o que foi construído** em linguagem acessível, fluxo a fluxo.
2. **Oriente a execução local**: passo a passo literal (quais comandos usar, qual
   endereço abrir no navegador), sem pressupor conhecimento técnico. Com
   banco, lembre que a aplicação fala com o PostgreSQL de homologação, então
   o teste só funciona **na rede da empresa** e com o acesso individual
   liberado; o `.env` precisa ter a `DATABASE_URL` preenchida.
3. **Entregue um roteiro de teste**: para cada fluxo do `PLANEJAMENTO.md`, o que
   testar e o que deve acontecer ("cadastre uma ocorrência de teste; ela deve
   aparecer na lista; tente salvar sem preencher o campo X — deve dar aviso").
   Se há login, o **primeiro item** é o Login Único: abrir o app deve levar à
   tela do SSO ("Entrar com a Microsoft") e voltar já logado; "Sair" deve
   encerrar a sessão também no SSO. Inclua a **expiração**: deixar a tela
   parada além do tempo (30 min, ou 5 min em alto risco) e tentar salvar algo
   — a aplicação deve mandar para o login e **não** gravar o que foi enviado;
   uma tela que se atualiza sozinha não pode manter a sessão viva. Se há
   ação crítica: executá-la mais de 5 minutos depois de entrar deve pedir a
   confirmação de identidade no SSO antes de concluir. Lembre que esse teste **só funciona depois
   que o administrador do SSO aprovar a aplicação** — até lá, o SSO recusa o
   login (`invalid_client`); acompanhe o status em "Minhas aplicações".
4. **Indique o próximo passo**: quando todos os fluxos estiverem OK para ele,
   o próximo passo é rodar a `/supplog-check` (auditoria de conformidade) e a
   `/supplog-seguranca` (autoanálise de segurança exigida pela PO-SI-0016);
   com os dois relatórios limpos, o handoff ao TI com a `/supplog-handoff`,
   que prepara o chamado de avaliação no SuppHub — e esse chamado exige o
   subdomínio desejado. Antes do check, o código precisa estar no repositório
   do GitHub: se o chamado ainda não foi atendido, acompanhe-o; assim que o
   TI informar o endereço, peça ao Claude para configurar o remote e enviar
   (a auditoria e o handoff pressupõem o repositório).
5. **Relembre os pontos de atenção** registrados no `PLANEJAMENTO.md` (conflitos
   com o padrão sinalizados na entrevista) — eles vão pesar no crivo do TI.

Se o solicitante encontrar problema no teste, corrija dentro desta mesma missão:
o ciclo construir → testar → ajustar continua até o aceite funcional.

---

## Padrões de Desenvolvimento & Vibe Coding (v1.7)

> **Documento canônico** — fonte única de verdade dos Padrões de Desenvolvimento da
> Supporte Logística (Supplog) para aplicações criadas com apoio de IA.
> Mora neste `SKILL.md` da `supplog-iniciar`. Ao alterar os padrões aqui, atualize
> as referências embutidas em `supplog-check`, `supplog-handoff`, `supplog-sso` e
> `supplog-seguranca`.

### Controle de versão

| Versão | Data       | Autor              | Revisor                                        |
| ------ | ---------- | ------------------ | ---------------------------------------------- |
| 1.0    | 22/07/2026 | Edu Ferreira       | Henrique Fernandes                             |
| 1.1    | 23/07/2026 | Jhonatan Magalhães | _pendente — Edu Ferreira / Henrique Fernandes_ |
| 1.2    | 14/09/2026 | Ludmilla Quirino   | _pendente_                                     |
| 1.3    | 24/09/2026 | Ludmilla Quirino   | _pendente_                                     |
| 1.4    | 19/11/2026 | Ludmilla Quirino   | _pendente_                                     |
| 1.5    | 04/12/2026 | Ludmilla Quirino   | _pendente_                                     |
| 1.6    | 10/12/2026 | Ludmilla Quirino   | _pendente_                                     |
| 1.7    | 22/12/2026 | Ludmilla Quirino   | _pendente_                                     |

**Mudanças da v1.7 sobre a v1.6** _(alinhamento à revisão da PO-SI-0016 que
reestrutura os itens 11.2 — sessão — e 11.4 — classificação de risco)_:

1. **Nova seção 4.9 — Sessão, ações críticas e classificação de risco:**
   sessão controlada no servidor; tempos por classificação (comum: 30 min
   sem uso, 12 h no máximo; alto risco: 5 min e 8 h); o que conta como uso
   (polling não conta); o que fazer ao expirar; reautenticação com
   `prompt=login` e conferência do `auth_time` antes de ação crítica;
   critérios de alto risco e controles extras.
2. **Seção 4.1:** os itens de gestão de sessão, timeout e "Lembrar-me"
   passam a apontar para a 4.9. As faixas antigas (15–30 min e 2–5 min) e a
   renovação por mouse/teclado deixam de valer.
3. **Seção 4.4:** cadastro no SSO ganha o campo **"alto risco"**; claim
   `auth_time` e parâmetro `prompt=login`; checklist ampliada.
4. **Seções 2.7, 4.4.1 e 4.7** ajustadas (README registra a classificação e
   os tempos; exceção de login próprio aprovada pela SI; externas herdam a
   4.9).
5. Glossário: alto risco, ação crítica, `auth_time`, `prompt=login`.

**Mudanças da v1.6 sobre a v1.5** _(alinhamento a docs.supplog.com — "Passo a
passo do desenvolvimento", seção "O chamado no SuppHub")_:

1. **Chamados do vibe coding saem do Fluig e vão para o SuppHub**
   (`supphub.supplog.com`, com o Login Único). Criação do repositório,
   avaliação, manutenção e melhoria usam o mesmo serviço, **Avaliação de
   Desenvolvimento de IA** (Tecnologia da Informação → T.I. Geral); muda só
   o campo **Tipo Solicitação**: **Novo sistema** (repositório e avaliação)
   ou **Melhoria em solução já criada com IA** (manutenção e melhoria).
   Os campos Área / Subárea / Sistema / Serviços do Fluig deixam de existir.
2. Seções **2.9**, **4.8** (canal de comunicação), **5.6** e **5.10**
   atualizadas. O GED de políticas continua no Fluig.

**Mudanças da v1.5 sobre a v1.4** _(alinhamento a docs.supplog.com — "Padrões
de banco de dados" e "Ambiente: homologação e produção")_:

1. **Seção 5.1 reescrita:** o banco é **PostgreSQL nas duas fases**. Em
   homologação ele já existe no servidor, a aplicação cria nele as próprias
   tabelas pelos scripts, e a máquina local usa esse mesmo banco — acesso por
   usuário individual, pedido ao administrador do servidor, só na rede da
   empresa. SQLite deixa de existir no padrão.
2. **Seções 3.2, 3.3, 3.5 e 3.6** em sintaxe PostgreSQL: PK
   `generated always as identity`; `CriadoEm`/`AtualizadoEm` como
   `timestamp`; driver da stack (`psycopg` / `pg`); `SET client_encoding`.
3. **Seção 2.5:** `app.db` sai da estrutura de pastas. **Seção 5.3:**
   `DATABASE_URL` entre as variáveis de ambiente.
4. Glossário: PostgreSQL; SQLite removido.

**Mudanças da v1.4 sobre a v1.3** _(alinhamento à PO-SI-0016 rev. 01, à
PO-SI-0015, à PO-SI-0004, à PO-SI-0006 e ao caminho completo publicado em
docs.supplog.com)_:

1. **Seção 2.9:** o chamado de criação do repositório passa a exigir o **nome
   de usuário do GitHub** do responsável, com o e-mail corporativo vinculado
   e verificado na conta; campos do chamado no Fluig explicitados.
2. **Seção 2.7:** README ganha o item "Endereço em produção (subdomínio)".
3. **Seções 4.1, 4.2 e 4.5** ampliadas com requisitos da PO-SI-0016 rev. 01:
   OWASP API Security Top 10; logs com usuário e IP; definição de aplicação de
   alto risco; "Lembrar-me"; links externos, badges e rastreadores proibidos;
   verificação contínua de CVEs; protocolos inseguros; licenças;
   classificação da informação (pessoal / sensível / confidencial), avaliação
   do DPO, ROPA e critérios de RIPD.
4. **Seção 4.6:** novo item 9 — retenção e descarte (PO-SI-0006) e direitos
   do titular (PO-SI-0004).
5. **Nova seção 4.8 — Governança do desenvolvimento seguro:** Termo de Ciência
   e Responsabilidade, ferramentas de IA homologadas com conta corporativa
   (PO-SI-0015), hospedagem e teste só na máquina local e nos ambientes do TI,
   código só no repositório oficial, revisão humana do código gerado,
   autoanálise de segurança (`/supplog-seguranca`) e veto a vulnerabilidade
   Alta/Crítica em produção.
6. **Seção 5.6 reescrita:** chamado de avaliação no Fluig (Sustentação →
   Inovação → Desenvolvimento IA → Avaliação Desenvolvimento) com o `.zip`
   anexado e o **subdomínio obrigatório**, com o domínio definido pelo
   escopo: `<app>.supportelogistica.com.br` (interno) ou `<app>.supplog.com`
   (externo).
7. **Seção 5.7:** avaliação em duas frentes (Sustentação e Segurança da
   Informação, eventualmente Jurídico); a subida para produção é pedida como
   acompanhamento do mesmo chamado.
8. **Nova seção 5.10 — Depois da produção:** chamados de Manutenção e de
   Melhoria (branch + pull request).
9. Glossário: subdomínio, DPO, ROPA, RIPD, PO-SI-0015, FO-SI-0025.

**Mudanças da v1.3 sobre a v1.2:**

1. **Nova seção 2.9 — Versionamento e repositório (Git / GitHub):** commits
   com a conta Supplog (`@supplog.com`); repositório criado pelo TI via chamado
   no Fluig (Sustentação → Inovação → GitHub → Criação) na organização do
   GitHub **Supporte Logistica - Vibe Coders**, informando que é projeto de
   vibe coding com o Claude; versionamento
   desde o primeiro commit; aplicações existentes sem versionamento entram no
   mesmo fluxo antes da auditoria.
2. **Seção 2.7:** README ganha o item "Repositório".

**Mudanças da v1.2 sobre a v1.1:**

1. **Login Único (SSO) disponível.** A seção **4.4** deixa de descrever login
   próprio e passa a definir a integração obrigatória com o Login Único da
   Supporte (OpenID Connect em `https://supplog.com`), conforme a trilha oficial
   [Login Único](https://docs.supplog.com/vibe-coding/login-unico/o-que-e-o-login-unico).
   As regras de senha viram **4.4.1**, admitidas só como exceção autorizada.
2. **Seção 5.4 reescrita:** o SSO é integrado **desde a homologação** (o cadastro
   aceita `localhost`); em produção, aplicação aprovada no SSO com Redirect URIs
   de produção cadastradas.
3. **Seção 2.7:** README ganha a seção "Autenticação (Login Único)".
4. **Seção 4.7:** MFA do acesso humano passa a ser coberto pelo Login Único
   (conta Microsoft); a aplicação não implementa MFA próprio.
5. Glossário: termos do SSO (OIDC, PKCE, `client_id`/`client_secret`, Redirect
   URI, `id_token`, `sub`).

**Mudanças da v1.1 sobre o PDF v1.0** _(pendentes de ratificação pelos autores do PDF)_:

1. Conversão do PDF para markdown versionado (este arquivo).
2. **Seção 4.3 (senha):** mínimo elevado de 8 para **14 caracteres**, com política
   corporativa completa (categorias, histórico, rotação). O PDF v1.0 está
   desatualizado neste ponto.
3. **Nova seção 2.6 — Padrões de Arquitetura de Código** (a seção "README
   Obrigatório" foi renumerada de 2.6 para 2.7).
4. **Nova seção 4.4 — Dados Pessoais (Higiene LGPD).**
5. **Nova seção 2.8 — Identidade visual (marca Supporte / brand):** interfaces
   devem consultar e aplicar
   [supportelogistica/brand](https://github.com/supportelogistica/brand).
6. **Seção 4 reestruturada (segurança vigente, 29/07/2026):** 4.1–4.5 alinhadas
   à política atual (OWASP/BOLA, RBAC, login/senha, criptografia/anonimização);
   higiene LGPD renumerada de 4.4 para **4.6**.
7. **PO-SI-0016 mínimo útil (30/07/2026):** reframe (política vale para todos);
   senhas com bloqueio de dicionário/padrões e rotação NIST/90d; nova seção
   **4.7** com controles obrigatórios para apps externos.

---

### 1. Objetivo

Este documento define os padrões obrigatórios de desenvolvimento e banco de dados
para aplicações criadas com apoio de IA, visando previsibilidade, legibilidade e
agilidade de avaliação técnica antes da promoção para produção. O documento está
organizado em quatro grandes blocos: **Desenvolvimento**, **Dados**, **Segurança**
e **Ambiente**.

---

### 2. Desenvolvimento

#### 2.1 Planejamento da Aplicação

Antes de iniciar o desenvolvimento, o solicitante deve estruturar bem a ideia
respondendo às perguntas abaixo. A classificação técnica da aplicação (porte e
stack a ser utilizada, conforme seção 2.3) é **derivada automaticamente** a partir
dessas respostas — não é necessário que o solicitante calcule isso manualmente.

> Essas perguntas devem ser **discutidas diretamente com o Claude**, antes do
> início do desenvolvimento, e não apenas respondidas isoladamente pelo
> solicitante.

1. Qual problema essa aplicação resolve? (o "porquê" antes do "como")
2. Quem vai usar essa aplicação? (área/setor, perfil de usuário)
3. Quais são os principais fluxos/funcionalidades? (o passo a passo do que o
   usuário faz, do início ao fim)
4. Quais dados a aplicação precisa consultar ou guardar? (ex.: vai puxar algo do
   DW? vai salvar cadastro? vai gerar relatório?)
5. Existe alguma integração necessária com outro sistema? (mesmo que a resposta
   seja "não sei", vale registrar)
6. Estimativa de quantas pessoas usariam a aplicação ao mesmo tempo (mesmo que
   aproximada).

#### 2.2 Regras Gerais de Stack

- **Automações:** Python.
- **Aplicação estática** (ex.: landing page): HTML, CSS e JS puro.
- **Aplicação com back-end pequeno:** Python + Flask (front com Tailwind).
- **Aplicação com back-end médio/grande:** Node + Nitro (front em React).
- Toda stack deve estar em **versão LTS**.
- O README deve declarar a **versão exata** da stack principal utilizada
  (ex.: `Python 3.12.4`, `Node 20.15.0`).

**Exemplos de enquadramento:**

- **Automação (Python):** script executado via agendador (cron), sem interface,
  que lê um conjunto de arquivos de entrada, aplica uma transformação/regra de
  negócio e gera uma saída (arquivo ou notificação). Não possui banco de dados nem
  exposição de API.
- **Aplicação estática (HTML/CSS/JS puro):** página de consulta somente leitura,
  sem back-end e sem banco de dados, com conteúdo carregado de um arquivo estático
  (ex.: `.json` local). Sem autenticação, sem escrita de dados.
- **Aplicação pequena (Flask):** aplicação com poucas telas, até 3 tabelas no
  banco, até 10 endpoints (operações básicas de criar/listar/detalhar/atualizar um
  cadastro simples), uso concorrente estimado abaixo de 20 usuários.
- **Aplicação média/grande (Node/Nitro):** aplicação com múltiplos módulos, mais
  de 5 tabelas no banco, mais de 10 endpoints (podendo incluir dashboards,
  relatórios e regras de negócio mais complexas), uso concorrente estimado acima
  de 20 usuários.

#### 2.3 Critério de Classificação de Porte (Flask x Node/Nitro)

Aplica-se apenas quando houver back-end. Se a aplicação atingir **2 dos 3
critérios** abaixo na faixa "médio/grande", deve ser desenvolvida em Node/Nitro.

| Critério             | Pequeno (Flask) | Médio/Grande (Node/Nitro) |
| -------------------- | --------------- | ------------------------- |
| Endpoints            | até 10          | acima de 10               |
| Tabelas              | até 5           | acima de 5                |
| Usuários simultâneos | até 20          | acima de 20               |

#### 2.4 Nomenclatura de Código

**Flask / Python:**

- Arquivos e módulos: `snake_case` (ex.: `cliente_routes.py`)
- Classes: `PascalCase` (ex.: `ClienteModel`)
- Funções e variáveis: `snake_case` (ex.: `buscar_cliente_por_id`)
- Constantes: `UPPER_SNAKE_CASE`

**Node / Nitro / React:**

- Rotas Nitro: `nome-recurso.get.ts`, `nome-recurso.post.ts`
- Componentes React: `PascalCase.tsx` (ex.: `ClienteCard.tsx`)
- Hooks: `camelCase` prefixado com `use` (ex.: `useClientes.ts`)
- Funções e variáveis: `camelCase`
- Constantes: `UPPER_SNAKE_CASE`

**Geral:** comentários de código devem ser escritos em **português**.

#### 2.5 Estrutura de Pastas Padrão

##### 2.5.1 Flask (fullstack + Tailwind)

```
nome-da-aplicacao/
├── app/
│   ├── __init__.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── templates/
│   └── static/
│       ├── css/
│       ├── js/
│       └── img/
├── database/
│   ├── scripts_criacao.sql
│   └── seed.sql
├── tests/
├── migrations/
├── .env.example
├── requirements.txt
├── tailwind.config.js
├── package.json
├── README.md
└── .gitignore
```

##### 2.5.2 Node / Nitro (fullstack, front em React)

```
nome-da-aplicacao/
├── server/                  # Nitro (backend)
│   ├── api/
│   ├── routes/
│   ├── middleware/
│   ├── plugins/
│   ├── utils/
│   └── database/
│       ├── scripts_criacao.sql
│       └── seed.ts
├── client/                  # React (frontend)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── App.tsx
│   ├── public/
│   ├── index.html
│   ├── vite.config.ts
│   └── package.json
├── nitro.config.ts
├── package.json
├── tsconfig.json
├── .env.example
├── README.md
└── .gitignore
```

##### 2.5.3 Estático (HTML / CSS / JS puro)

```
nome-da-aplicacao/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── img/
└── README.md
```

#### 2.6 Padrões de Arquitetura de Código _(novo na v1.1)_

A estrutura de pastas (2.5) define **onde** o código vive; as regras abaixo definem
**o que** cada camada pode fazer. Cada camada tem responsabilidade única.

**Flask:**

- **Rotas** (`app/routes/`) são finas: recebem a requisição, validam/delegam,
  chamam o service e devolvem a resposta. **Proibido regra de negócio em rota.**
- **Regra de negócio** vive em `app/services/`.
- **Acesso a banco** isolado em `app/models/`, sempre em SQL puro parametrizado
  (seção 3.5). Rota não acessa banco diretamente.
- **Templates** (Jinja2) apenas exibem dados; proibido regra de negócio em
  template.
- Visual e tokens (Tailwind): seção **2.8** (brand).

**Node / Nitro (back-end):**

- **Rotas** (`server/api/`, `server/routes/`) são finas: validam/delegam e
  devolvem a resposta. **Proibido regra de negócio em rota.**
- **Middleware** (`server/middleware/`) concentra preocupações transversais:
  autenticação, validação de entrada, logging.
- **Regra de negócio** vive no servidor (`server/utils/` ou camada de serviço
  equivalente) — **nunca no cliente**.
- **Acesso a banco** isolado da camada de rota, sempre em SQL puro parametrizado.

**React (front-end):**

- **Componentes funcionais** obrigatórios — proibido class components.
- **Lógica de estado reutilizável** em custom hooks (`client/src/hooks/`,
  prefixo `use`).
- **Chamadas à API** isoladas em `client/src/services/` — componente não faz
  `fetch` direto.
- **Páginas** (`client/src/pages/`) compõem **componentes reutilizáveis**
  (`client/src/components/`).
- O front exibe e coleta dados; regra de negócio fica no back-end.
- Visual e tokens: seção **2.8** (brand).

**Estático:**

- JS puro, sem framework e sem etapa de build; separação de HTML, CSS e JS
  conforme 2.5.3.
- Visual e tokens: seção **2.8** (brand).

#### 2.7 README Obrigatório

Todo projeto deve conter um `README.md` completo, mesmo que extenso, contendo
obrigatoriamente:

- Descrição da aplicação
- Contexto / Motivação
- Responsável (área, contato, data de criação)
- Repositório: endereço no GitHub (2.9); enquanto o TI não o criar, "chamado
  aberto em <data>"
- Endereço em produção: subdomínio desejado (5.6) —
  `<nome-da-aplicacao>.supportelogistica.com.br` se interno,
  `<nome-da-aplicacao>.supplog.com` se externo; automação sem tela: "Não se
  aplica"
- Stack técnica, incluindo versão exata (ex.: `Python 3.12.4`) e classificação de
  porte
- Como rodar localmente (incluindo comando de execução do seed)
- Autenticação (Login Único), quando houver login: modo (bloqueio total /
  botão), quem pode entrar, `client_id`, Redirect URIs cadastradas por ambiente
  e variáveis `SSO_*` esperadas — **nunca** o `client_secret`; classificação
  de risco, tempos de sessão e ações críticas com reautenticação (4.9). Sem
  login: "Não se aplica" e o motivo
- Fluxos principais e endpoints, incluindo: método e rota, tabelas utilizadas
  (leitura/escrita), request, response e possíveis erros
- Estrutura de dados (tabelas principais e finalidade)
- Fontes de dados do DW consumidas
- Dependências externas
- Status (Em desenvolvimento / Em teste / Aguardando aprovação / Em produção)
- Histórico de alterações

#### 2.8 Identidade visual (marca Supporte / brand)

Toda aplicação **com interface** (estática, Flask+Tailwind ou Node/Nitro+React)
deve seguir a identidade visual oficial da Supporte. A fonte de verdade é o
repositório:

**https://github.com/supportelogistica/brand**

**Obrigatório na construção de telas:**

1. **Antes de desenhar ou codificar UI**, leia neste repositório, nesta ordem:
   - `README.md` — mapa de assets e por onde começar
   - `AGENTS.md` — regras de uso de logo, favicon, grafismos, ícones e checklist
   - `DESIGN.md` — tokens, cores, tipografia, componentes e diretrizes de UI
2. **Importe os tokens e fontes oficiais** do brand (não invente valores):
   - CSS: `tokens/supporte.css` + `fontes/fontes.css`
   - Tailwind v4: `tokens/tailwind.css`; Tailwind v3: `tokens/tailwind.preset.js`
3. **Use assets oficiais** de `logo/`, `favicon/`, `simbolo/` e `grafismos/` —
   copie do repositório brand para o projeto. **Proibido** redesenhar, recortar,
   recolorir ou reconstruir a marca.
4. **Regras rápidas (detalhe completo no brand):**
   - Cores base: Chumbo `#58595B`, Laranja `#F37021`, Branco `#FFFFFF` (laranja
     só como destaque)
   - Tipografia: Titillium Web (títulos), Fira Sans (texto/UI), Fira Code (só
     código)
   - Ícones: família [Lucide](https://lucide.dev/); logos de terceiros via
     Iconify/Simple Icons
   - **Emojis proibidos** em qualquer interface ou documento da marca
   - Favicon: regra comum vs. kit por ambiente (produção / homolog / localhost)
     conforme `AGENTS.md`
5. **Automações sem tela** (Python puro) estão **isentas** desta seção.

#### 2.9 Versionamento e repositório (Git / GitHub) _(novo na v1.3)_

Toda aplicação — nova **ou já existente e ainda sem versionamento** — vive em
repositório Git no GitHub da Supporte, criado pelo TI. Vale para todos os tipos
(automação, estático, Flask, Node/Nitro).

1. **Conta Supplog.** Os commits são assinados com o e-mail corporativo
   (`git config user.name` / `git config user.email <nome>@supplog.com`), e a
   conta do GitHub que recebe acesso ao repositório é a vinculada a esse
   e-mail. Commit com e-mail pessoal é não-conformidade — corrija a
   configuração antes do próximo commit.
2. **Conta do GitHub com o e-mail corporativo.** Conta pessoal serve, desde
   que o e-mail `@supplog.com` esteja adicionado e **verificado** nela
   (Settings → Emails, marca **Verified**) e a opção "Block command line
   pushes that expose my email" esteja desmarcada; quem não tem conta cria em
   `github.com/signup` com o e-mail corporativo. O **nome de usuário** é
   público e vai no chamado; conta que só tem e-mail pessoal não entra no
   repositório da Supporte. O convite do TI chega por e-mail e precisa ser
   aceito para o push funcionar. Passo a passo:
   [Passo a passo do desenvolvimento](https://docs.supplog.com/vibe-coding/comecando/passo-a-passo-do-desenvolvimento),
   seção "Sua conta do GitHub".
3. **Repositório via chamado.** Cada aplicação tem o próprio repositório na
   organização do GitHub **Supporte Logistica - Vibe Coders**, criado pelo TI.
   O responsável abre chamado no **SuppHub**
   ([supphub.supplog.com](https://supphub.supplog.com/), com o Login Único),
   no serviço **Avaliação de Desenvolvimento de IA**, com Tipo Solicitação
   **Novo sistema**, informando no texto: que é pedido de criação de
   repositório para projeto de **vibe coding, construído com o Claude**,
   conforme estes padrões; o nome da aplicação; o responsável (nome, área,
   e-mail Supplog e **nome de usuário do GitHub**); e a organização de
   destino. Abra o chamado no início da construção — a espera não bloqueia o
   desenvolvimento local.

   O mesmo serviço atende todos os chamados do vibe coding (2.9, 5.6, 5.10);
   muda só o **Tipo Solicitação**:

   | Tipo Solicitação                         | Quando usar                                      |
   | ---------------------------------------- | ------------------------------------------------ |
   | **Novo sistema**                         | Criação do repositório (2.9) e avaliação (5.6)   |
   | **Melhoria em solução já criada com IA** | Manutenção e melhoria de app em produção (5.10)  |

   Dois caminhos levam ao serviço: **Abrir com IA** → **Conversar com o
   assistente** (descreva o pedido e, antes de confirmar, veja se o serviço
   escolhido é o Avaliação de Desenvolvimento de IA) ou **Abertura manual** →
   **Ver os serviços** → **Tecnologia da Informação** → grupo **T.I. Geral**
   → **Avaliação de Desenvolvimento de IA**. O formulário aceita anexos (é
   por ele que o `.zip` da 5.6 entra). Detalhes:
   [O chamado no SuppHub](https://docs.supplog.com/vibe-coding/comecando/passo-a-passo-do-desenvolvimento#o-chamado-no-supphub).
4. **Desde o primeiro commit.** `git init` junto com o esqueleto (2.5); `.env`,
   `node_modules/`, `.venv/` e artefatos de build no `.gitignore` (4.2);
   commits pequenos a cada fluxo concluído. Quando o
   repositório existir, adicione o remote e envie tudo. A `/supplog-check` e o
   handoff pressupõem o código no repositório. O repositório oficial é o
   **único** lugar do código: nada em servidor de arquivos compartilhado,
   conta pessoal ou plataforma externa (4.8).
5. **Aplicação existente sem versionamento** segue os passos acima antes
   da auditoria: configura a conta, faz o primeiro commit com o estado atual
   (sem segredos — confira o `.gitignore` antes do `git add`) e abre o chamado.
   Não se reconstrói histórico.
6. **README** registra o endereço do repositório (2.7).

---

### 3. Dados

As convenções abaixo definem o padrão obrigatório de nomenclatura e modelagem
para bancos de dados de todas as aplicações.

#### 3.1 Convenções Gerais

- Nomes de tabelas e colunas **em português**.
- Tabelas em `UPPER_SNAKE_CASE` (ex.: `OCORRENCIA_TIPO`).
- Colunas em `PascalCase` (ex.: `ClienteNome`).
- Siglas seguem `PascalCase` (ex.: `ChaveNfe`, `CodigoIbge`, `XmlNfe`).
- Nomenclatura deve favorecer agrupamento lógico e ordenação alfabética.
- Tabelas relacionadas começam pelo mesmo domínio (ex.: `CLIENTE`,
  `CLIENTE_ENDERECO`).
- Colunas usam o contexto antes do atributo (ex.: `EnderecoUf`, `ClienteEmail`).

#### 3.2 Chave Primária

- Toda tabela deve ter chave primária. Exceções exigem justificativa técnica
  documentada.
- Chave natural estável pode ser usada como PK quando existir.
- Na ausência de chave natural, usar `Id int generated always as identity`
  como PK artificial.
- Para tabelas de grande volume, usar `Id bigint generated always as identity`.
- **Não usar `uuid`** como padrão de PK.

#### 3.3 Colunas Obrigatórias

- `CriadoEm timestamp not null` — preenchido automaticamente, em horário de
  Brasília.
- `AtualizadoEm timestamp null` — quando fizer sentido rastrear alteração, também
  em horário de Brasília.

#### 3.4 Colunas Booleanas

- Prefixos preferenciais: `Esta`, `Possui`, `Permite`, `Deve` (ex.: `EstaAtivo`,
  `PossuiComprovante`).
- Quando nenhum prefixo fizer sentido e o nome dependeria de Is/Eh, omitir o
  prefixo (ex.: `Vip`, `Paletizado`).

#### 3.5 Scripts de Criação (sem uso de ORM)

> O uso de **ORM não está aprovado**. Todo `CREATE TABLE` deve estar descrito
> corretamente em arquivo `.sql` versionado, servindo como **única fonte de
> verdade do schema** — é a partir dele que o TI recria o banco de produção, e
> ele viabiliza o reteste completo na migração do banco de homologação para o
> de produção.

- Arquivo: `database/scripts_criacao.sql`
- Todo acesso a banco deve usar **SQL puro** (sem query builder), pelo driver
  PostgreSQL da stack: `psycopg` (Flask) ou `pg` (Nitro).
- Uso obrigatório de **queries parametrizadas/prepared statements**. Proibida a
  concatenação direta de valores de input na string SQL (prevenção de SQL
  Injection).

#### 3.6 Encoding

Todo banco, arquivo e comunicação HTTP deve usar **UTF-8**.

```sql
SET client_encoding = 'UTF8'; -- no início de database/scripts_criacao.sql
```

#### 3.7 Dados de Teste (Seed)

Todo projeto com banco de dados deve conter script de seed com dados fictícios,
permitindo teste imediato sem depender de dado real.

- Arquivo: `database/seed.sql` (ou `seed.py` / `seed.ts` quando necessária lógica
  extra).
- Comando de execução deve constar na seção "Como Rodar Localmente" do README.

---

### 4. Segurança

Os requisitos das seções **4.1 a 4.6** são a tradução operacional, para o
desenvolvimento assistido por IA (Vibe Coding), da **PO-SI-0016 – Política de
Desenvolvimento Seguro** (revisão vigente, GED/FLUIG) e são
obrigatórios para **todas** as aplicações (uso interno e externo). Aplicações de
uso **externo** devem cumprir, além disso, a seção **4.7**. A seção **4.8**
reúne as obrigações de governança que cercam o desenvolvimento (termo,
ferramentas, hospedagem, revisão). A seção **4.9** traz as regras de sessão,
ações críticas e classificação de risco (itens 11.2 e 11.4 da política).
Estes itens cobrem a camada de aplicação;
infraestrutura e rede são de outra área.

A PO-SI-0016 completa (sanções, papéis, ROPA/RIPD detalhado etc.), a
**PO-SI-0015 – Uso Responsável de IA**, a **PO-SI-0004 – Privacidade de Dados
Pessoais** e a **PO-SI-0006 – Retenção e Descarte** permanecem a fonte
normativa no FLUIG — aqui ficam só os requisitos acionáveis na construção do
app. A verificação item a item contra a política é da `/supplog-seguranca`.

#### 4.1 Segurança em Desenvolvimento

- **Validação de entradas:** toda entrada de dados (formulário, query string,
  upload) deve ter tamanho, tipo, sintaxe e regras de negócio validados
  rigorosamente no back-end antes de ser processada ou armazenada — nunca somente
  no front-end.
- **Prevenção de vulnerabilidades (OWASP Top 10 e API Security Top 10):** o
  desenvolvimento deve mitigar as vulnerabilidades do OWASP Top 10 e, quando
  expõe API, do OWASP API Security Top 10; é expressamente proibida a
  publicação de códigos com falhas de injeção (SQL, NoSQL, comandos), XSS
  (Cross-Site Scripting) e BOLA (Broken Object Level Authorization).
- **Consultas a banco de dados:** uso obrigatório de consultas
  parametrizadas/prepared statements. É estritamente proibida a construção de
  consultas com concatenação direta de variáveis na instrução SQL.
- **Prevenção de XSS:** todo output renderizado em templates/HTML deve ser
  escapado corretamente (o padrão do Jinja2 e do React já ajuda, mas não deve ser
  desativado).
- **Tratamento de erros:** garantir o tratamento adequado de erros e exceções. É
  terminantemente proibida a exibição de mensagens de erro detalhadas (stack
  traces) ao usuário final.
- **Logs e auditoria:** implementar o registro contínuo de eventos de segurança e
  trilhas de auditoria para ações sensíveis (sucesso/falha de login, mudanças de
  privilégios, acesso a dado sensível), cada registro com **identificação do
  usuário** (`sub`) **e endereço IP**. Não é permitido gravar dados
  confidenciais ou senhas em texto claro nos arquivos de log.
- **Upload de arquivos:** quando aplicável, validar o tipo real do arquivo (não
  confiar apenas na extensão do nome) e limitar rigorosamente o tamanho máximo
  aceito.
- **Gestão de sessão:** a sessão é controlada **no servidor** e a ação de
  logout a invalida de forma definitiva no back-end (PO-SI-0016, 11.1.9), não
  se limitando a redirecionar a tela no front-end. Com o Login Único (4.4), o
  logout também encerra a sessão no SSO.
- **Expiração da sessão:** toda aplicação com login expira a sessão por falta
  de uso e tem duração máxima, com tempos definidos pela classificação de
  risco — regras completas na seção **4.9**.
- **"Lembrar-me":** não se implementa em aplicação comum e é **proibido** em
  alto risco (4.9). Só faz sentido em aplicação sem SSO, isto é, na exceção
  de login próprio (4.4.1).
- **Certificados digitais:** arquivos de certificados (`.pfx`, `.pem`, `.crt`,
  `.enc`) não devem ser armazenados em diretórios públicos da aplicação.

#### 4.2 Variáveis de Ambiente e Segredos

- **Proteção do `.env`:** arquivos com variáveis de ambiente e credenciais são
  estritamente confidenciais, nunca devem ser commitados e devem constar
  obrigatoriamente no `.gitignore`.
- **Arquivo de exemplo:** criar e versionar um arquivo de modelo (`.env.example`)
  preenchido exclusivamente com valores fictícios, didáticos ou vazios.
- **Sem hardcode:** é terminantemente proibida a inserção de senhas, chaves de
  API ou tokens embutidos diretamente no código-fonte. O autor da aplicação deve
  remover chaves geradas incorretamente por IA.
- **Carregamento dinâmico:** credenciais e variáveis devem ser carregadas
  dinamicamente em tempo de execução (`python-dotenv` no Flask; `process.env` no
  Node).
- **Segredos fora de artefatos:** nenhum segredo real em README, comentário de
  código ou mensagem de commit.
- **Validação de IA:** dependências sugeridas por IA devem ter sua existência,
  autoria e reputação confirmadas manualmente (mitigação de alucinação de
  pacote). É proibido o uso de pacotes obsoletos, descontinuados ou sem
  manutenção ativa, mesmo quando recomendados pelo assistente.
- **Verificação contínua:** toda dependência é verificada contra
  vulnerabilidades conhecidas (`npm audit` / `pip-audit` ou equivalente) e
  tem origem em repositório oficial com licença compatível. Vulnerabilidade
  Alta ou Crítica em dependência é corrigida antes de qualquer subida (4.8).
- **Sem links externos:** proibido inserir no código ou na documentação links
  externos desconhecidos, rastreadores, scripts de terceiros ou badges de
  status hospedados fora da empresa. Assets e fontes vêm do brand (2.8) ou
  ficam no próprio projeto.
- **Protocolos:** proibidos FTP, TFTP, Telnet, SMBv1 e e-mail sem TLS; use
  SFTP/FTPS, SSH e SMTP com STARTTLS/TLS.
- **Licenças:** nenhuma ferramenta, biblioteca ou componente sem licença
  corporativa regular ou licença open source validada.

#### 4.3 Autenticação e Controle de Acessos

- **Autenticação individual:** todo acesso é nominal e individual. Com o Login
  Único (4.4) isso vem da conta corporativa Microsoft de cada pessoa; é
  expressamente proibida a utilização de contas genéricas ou compartilhadas — e
  proibido criar no app qualquer usuário "coringa" que contorne o SSO.
- **Segregação (RBAC):** implementar segregação de acessos baseada em grupos ou
  perfis, garantindo que funcionalidades sensíveis sejam operáveis exclusivamente
  por pessoas autorizadas quando houver uso de dados pessoais, sensíveis e
  confidenciais — ou quando o projeto tiver papéis distintos. O SSO decide
  **quem entra**; perfis, bloqueio por usuário e permissão por tela/ação/dado
  ficam **no banco da própria aplicação**, chaveados pelo claim `sub` do SSO
  (nunca pelo e-mail, que pode mudar).
- **Privilégio mínimo (banco de dados):** as conexões do sistema com o banco de
  dados devem operar estritamente com os privilégios mínimos necessários, sendo
  proibido o uso de credenciais de administrador ou root.

#### 4.4 Autenticação — Login Único (SSO)

O **Login Único** (Single Sign-On) é o serviço de autenticação da Supporte,
disponível em `https://supplog.com` e baseado em **OpenID Connect** (o mesmo
padrão de Google e Microsoft). A pessoa entra com a conta corporativa Microsoft
na primeira aplicação; nas demais, o login é automático. Documentação oficial:
trilha [Login Único](https://docs.supplog.com/vibe-coding/login-unico/o-que-e-o-login-unico)
(páginas "O que é", "Cadastrando sua aplicação" e "Integrando no seu projeto");
guia técnico em `supportelogistica/supplog`, `docs/sso/06-guia-integracao.md`.

**Uso obrigatório** em toda aplicação nova com login — interna ou externa,
desde a homologação (5.4). A aplicação **não tem tela de login própria, não
armazena senha e não gerencia usuários**: ela redireciona a pessoa para o SSO e
recebe a identidade validada. O SSO cuida de senha, bloqueio por tentativas,
sessão central, logout e desativação (conta Microsoft desativada = perde acesso
a todas as aplicações). Automação sem tela e aplicação estática pública não têm
login e ficam fora desta seção.

**Fronteira de responsabilidade:**

- **O SSO decide quem entra.** No cadastro define-se se entram só usuários
  internos (colaboradores), só externos ou ambos; o SSO barra quem não
  corresponde antes de chegar ao app.
- **A aplicação decide o que a pessoa pode fazer** (4.3): perfis, bloqueio por
  usuário e permissão por tela/ação/dado ficam no banco do próprio app,
  chaveados pelo claim **`sub`** (identificador estável) — **nunca pelo e-mail**.

**Cadastro da aplicação** (feito pelo responsável, sem chamado, em
supplog.com → menu do usuário → **Minhas aplicações** → **Nova aplicação**):

- **Nome** exibido na tela de login e **`client_id`** (minúsculas, números e
  hífen; não muda depois).
- **Tipo de cliente:** **confidencial** quando há back-end (Flask, Node/Nitro);
  público só para front sem servidor. PKCE é exigido para ambos.
- **Quem pode entrar:** internos / externos / ambos.
- **Alto risco:** sim ou não, conforme a classificação de risco da aplicação
  (4.9). Marcado, o SSO pede a confirmação de identidade à Microsoft em
  **todo** login daquela aplicação.
- **Redirect URIs**, comparadas **byte a byte** (barra final, esquema e porta
  contam): por ambiente, `<SSO_APP_URL>/entrar/callback` (callback) e
  `<SSO_APP_URL>/` (retorno pós-logout), incluindo desenvolvimento
  (`http://localhost:<porta>/...`). Fora de `localhost`, só `https`.
- O **`client_secret` aparece uma única vez**: vai direto para o `.env`. Nunca em
  repositório, chat, print, README ou commit. Se perder ou suspeitar de
  vazamento, gere outro na página da aplicação (o anterior para na hora).
- A aplicação nasce **Aguardando aprovação** de um administrador do SSO; até lá
  o login é recusado (`invalid_client`) — o desenvolvimento continua. Alterar
  Redirect URI de aplicação aprovada reenvia o cadastro para aprovação.

**Dados de configuração:**

| Dado                           | Valor                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Issuer                         | `https://supplog.com`                                                                                              |
| Discovery                      | `https://supplog.com/.well-known/openid-configuration` — **todos** os endpoints saem daqui; proibido hardcode de path |
| Scopes                         | `openid profile email`                                                                                             |
| Fluxo                          | Authorization Code + **PKCE (S256)**, obrigatório mesmo com client secret                                          |
| Autenticação no token endpoint | `client_secret_basic` (confidencial) ou `none` (público)                                                           |
| Claims (no `id_token`)         | `sub`, `name`, `full_name`, `email`, `email_verified`, `tipo` (`INTERNO`/`EXTERNO`), `department`, `job_title`, `picture`, `auth_time` (instante da última confirmação de identidade). **Não existe endpoint userinfo.** |
| Reautenticação                 | `prompt=login` no authorization endpoint força nova confirmação de identidade; o `id_token` devolvido traz o `auth_time` atualizado (4.9) |
| Vida dos tokens                | `access_token` JWT RS256, 10 min; `id_token` 1 h; `refresh_token` opaco e **rotativo**                             |

**Variáveis de ambiente** (no `.env`; as mesmas chaves, sem valor, no
`.env.example`; carregadas em tempo de execução — 4.2):

```bash
SSO_ISSUER=https://supplog.com
SSO_CLIENT_ID=meu-app
SSO_CLIENT_SECRET=SEU_SECRET_AQUI
# Origem pública do app. Usada na redirect_uri (/entrar/callback) e no retorno pós-logout (/).
SSO_APP_URL=http://localhost:3000
```

Em produção, `SSO_APP_URL` é o endereço real (`https://meuapp.supplog.com`) e
precisa corresponder a uma Redirect URI cadastrada. Some-se a chave da sessão
(`SECRET_KEY` no Flask; `SSO_COOKIE_CHAVE` no Nitro, base64 de 32 bytes), também
fora do repositório.

**Dois modos de chamar o login** (mesmo fluxo OIDC; muda o gatilho):

- **Bloqueio total** — padrão para sistema 100% interno, sem área pública: um
  middleware **no servidor** protege a aplicação inteira. Sem sessão → página
  HTML redireciona para `/entrar` (guardando o destino para voltar); requisição
  de API/asset sem sessão → `401`. Libere só o próprio fluxo de login, assets do
  bundle, marca e favicon.
- **Botão** — quando há conteúdo aberto, landing page ou tela de entrada
  própria: o botão oficial **"Entrar com Supplog SSO"** aponta para `/entrar`.
  Texto fixo; ícone é o símbolo PP da marca (`https://supplog.com/brand/pp-laranja.svg`
  em botão branco/fundo claro; `https://supplog.com/brand/pp-branco.svg` em botão
  laranja ou chumbo escuro). Botão laranja usa texto e ícone brancos; botão
  branco usa símbolo laranja e texto chumbo (laranja sobre branco reprova no
  WCAG AA). Cor a critério do app entre as três.

**Implementação obrigatória** — use a biblioteca OIDC da stack (Flask:
**Authlib**, OAuth client com `server_metadata_url` do discovery,
`code_challenge_method='S256'` e `client_secret_basic`; Node/Nitro:
**`openid-client`** ou porte da implementação de referência em
`supportelogistica/docs` — `server/routes/entrar/`, `server/utils/sso/`,
`server/middleware/somente-interno.ts` — validando JWT com **`jose`**).
**Proibido implementar o protocolo ou a criptografia à mão.**

- **Rotas:**
  - `/entrar` — gera `state`, `nonce` e par PKCE (`code_verifier` /
    `code_challenge`), guarda-os em cookie **cifrado, httpOnly**, de vida curta
    (≈10 min) e redireciona ao authorization endpoint com `response_type=code`,
    scopes, `state`, `nonce`, `code_challenge` e `code_challenge_method=S256`.
    Aceita `?destino=` (rota que a pessoa tentou abrir) **saneado**: só caminho
    relativo à raiz, sem `//`, sem barra invertida — anti open-redirect.
  - `/entrar/callback` — confere o `state`; trata `error` do SSO com mensagem
    genérica; troca o `code` no token endpoint com `code_verifier` e
    `redirect_uri`; valida o `id_token` via **JWKS do discovery**: assinatura,
    `iss` = issuer, `aud` = `client_id`, `exp`, `nonce`. Abre a sessão e
    redireciona ao destino saneado (ou `/`).
  - `/entrar/sair` — apaga a sessão local **e** redireciona ao
    `end_session_endpoint` com `id_token_hint` e `post_logout_redirect_uri`
    cadastrada. Logout que só apaga cookie é não-conformidade (a pessoa
    voltaria logada na próxima visita).
- **Sessão:** cookie `httpOnly`, `SameSite=Lax`, `Secure` em produção, com
  conteúdo cifrado (ou sessão server-side). Guarde `sub`, nome, e-mail, `tipo`,
  `id_token` (para o logout), `refresh_token`, o instante de expiração do
  access token e os instantes do login, do último uso e da última
  confirmação de identidade (`auth_time`). Nunca exponha tokens ao front.
  Expiração por falta de uso, duração máxima e o que fazer ao expirar: **4.9**.
- **Renovação:** o access token dura 10 min — renove com o refresh token um
  pouco antes de vencer. Renovar token **não conta como uso** e não estende
  a sessão (4.9). O refresh é **rotativo**: guarde sempre o **último**;
  o reuso de um antigo revoga a cadeia inteira. `invalid_grant` (sessão SSO
  encerrada, usuário desativado, refresh revogado) → limpe a sessão e mande a
  pessoa para `/entrar` **sem erro na tela** (será silencioso se a sessão SSO
  estiver viva). Serialize renovações concorrentes do mesmo refresh (várias
  abas/requests em paralelo). Falha de rede/5xx com token ainda válido mantém a
  sessão atual.
- **Tipo de usuário:** se a aplicação aceita só internos, valide `tipo ==
  INTERNO` também **no servidor** (`403` caso contrário). Ausência de `tipo`
  trata-se como `EXTERNO` (menor privilégio).
- **Usuário no banco:** tabela `USUARIO` com **`SsoSub`** como chave natural
  única (3.2) e colunas como `Nome`, `Email`, `Tipo`, `EstaAtivo`, `CriadoEm`,
  `AtualizadoEm`; atualize nome/e-mail a partir do `id_token` a cada login.
  Perfis e permissões (RBAC, 4.3) em tabelas próprias (ex.: `PERFIL`,
  `USUARIO_PERFIL`). **Nenhuma coluna de senha.**
- **APIs próprias:** se o front chama a API do mesmo app, a sessão (cookie)
  autentica. Se a API é consumida por terceiros com `access_token` do SSO,
  valide-o localmente via JWKS (`iss`, `aud` = seu `client_id`, `exp`).
- **Proxy reverso:** atrás de nginx, o servidor repassa `X-Forwarded-Proto` e
  `X-Forwarded-Host`; o app precisa se enxergar como `https` em produção.
- **Auditoria (4.1):** registre login, logout e falhas com `sub`/horário; nunca
  registre tokens, `client_secret` ou dado pessoal em texto puro.
- **Configuração validada no boot:** falta de qualquer `SSO_*` derruba o
  processo com a causa no log (não só um 500 no `/entrar`).

**Checklist de conformidade** (auditado pela `/supplog-check`, exigido no
handoff):

- [ ] Nenhuma página protegida é acessível sem sessão, inclusive por requisição
      direta (API/asset de conteúdo).
- [ ] `client_secret` só no `.env`; `.env` no `.gitignore`; `.env.example` com
      as chaves `SSO_*` sem valor.
- [ ] `id_token` validado com `iss`, `aud`, `exp` e `nonce`; assinatura via JWKS
      do discovery; endpoints obtidos do discovery.
- [ ] PKCE S256 e `state` em toda autorização.
- [ ] Logout encerra a sessão **no SSO** (`end_session_endpoint` +
      `id_token_hint`), não só apaga o cookie.
- [ ] `invalid_grant` no refresh redireciona a `/entrar` sem erro na tela.
- [ ] `sub` é a chave do usuário; e-mail não é chave.
- [ ] Redirect URIs de produção cadastradas **exatamente** iguais às que o app
      monta; domínio com HTTPS e headers `X-Forwarded-*` no nginx.
- [ ] Nenhuma tela, rota, tabela ou coluna de senha própria.
- [ ] Sessão conforme 4.9: expiração decidida no servidor e dentro da tabela;
      polling não renova; ação crítica confere o `auth_time`; sem
      "Lembrar-me"; campo "alto risco" do cadastro coerente com o
      PLANEJAMENTO.

**Erros comuns:** `invalid_redirect_uri` → URI não cadastrada byte a byte
(barra final, `http`/`https`, porta). `invalid_client` → aplicação ainda não
aprovada, desativada ou `client_secret` errado. **Loop infinito de login** →
`SSO_APP_URL` difere do endereço do navegador (`localhost` × `127.0.0.1`,
`http` × `https`) e o cookie não casa. **Recusa só em produção com
`redirect_uri` em `http://`** → nginx sem HTTPS ou sem `X-Forwarded-Proto` /
`X-Forwarded-Host`. **"Seu usuário não tem acesso a esta aplicação"** → a pessoa
não corresponde ao "Quem pode entrar" do cadastro.

##### 4.4.1 Login próprio (exceção)

Login com usuário e senha **na própria aplicação não é permitido** para
aplicações novas. Admite-se **somente como exceção aprovada pela Segurança da
Informação** (PO-SI-0016, 11.2.1), registrada no `PLANEJAMENTO.md` e no README (ex.:
sistema legado em adaptação ao SSO). As regras de sessão e de classificação
de risco da 4.9 valem do mesmo jeito. Acesso machine-to-machine não é login
próprio: segue os mecanismos da seção 4.7. Nesses casos aplicam-se
integralmente as regras abaixo, além de 4.3:

- **Armazenamento seguro:** a senha do usuário nunca deve ser armazenada em texto
  puro — é obrigatória a aplicação de funções de hash seguras e modernas
  (**bcrypt** ou **argon2**).
- **Complexidade no back-end:** o sistema deve validar e forçar um comprimento
  mínimo de **14 caracteres**, incluindo combinação de letras maiúsculas,
  minúsculas, números **e** caracteres especiais.
- **Bloqueio de dicionário e padrões:** rejeitar senhas com palavras de
  dicionário genéricas, sequências óbvias (ex.: `123456`, `qwerty`), dados do
  próprio usuário (nome, e-mail, data de nascimento) ou termos da organização
  (ex.: `Supporte`, `Supp123`, `Logística`).
- **Histórico e senhas comprometidas:** impedir o reuso das **últimas 5** senhas.
  Quando viável, validar a nova credencial contra listas de senhas conhecidamente
  vazadas (sem expor a senha/hash completa — ex.: modelo k-anonymity).
- **Rotação (alinhada à PO-SI-0016 / NIST SP 800-63B):**
  - **Privilégios elevados** (admin, root, DBA, contas de serviço, automações,
    acesso a dados sensíveis/confidenciais): expiração obrigatória em no máximo
    **90 dias**, com aviso prévio e bloqueio até nova senha.
  - **Privilégios padrão** (usuário final sem acesso admin/sensível): dispensada
    a expiração fixa; em troca, checagem contra listas de vazamento na
    criação/alteração e de forma periódica (mínimo mensal). Indício de
    comprometimento → bloquear e forçar troca imediata.
- **Bloqueio por força bruta:** suspender temporariamente o acesso (por no mínimo
  **15 minutos**) após o limite máximo de **5** tentativas de autenticação
  inválidas consecutivas.
- **Mensagens de erro genéricas:** mensagens de login devem ser genéricas (ex.:
  "Usuário ou senha incorretos"). O processo de recuperação não deve confirmar,
  na interface, se a conta existe ou não.
- **Recuperação de credenciais:** deve ser feita exclusivamente via links com
  tokens criptográficos de uso único e tempo de expiração curto (**15 a 30
  minutos**). É expressamente proibido o envio de senhas em texto claro por
  e-mail ou SMS.

#### 4.5 Classificação e Proteção de Dados

- **Classificação antes do código (PO-SI-0016, item 8):** todo dado tratado
  pela aplicação é classificado no `PLANEJAMENTO.md` em uma categoria:
  **dado pessoal** (nome, e-mail, CPF, matrícula, telefone), **dado pessoal
  sensível** (origem racial/étnica, religião, opinião política, sindicato,
  saúde, vida sexual, genético, biométrico, criança/adolescente) ou **dado
  confidencial não pessoal** (segredo de negócio, precificação, arquitetura).
- **Dado pessoal → DPO e ROPA:** aplicação que trata dado pessoal é submetida
  à avaliação do Encarregado (DPO) e tem o tratamento registrado no ROPA. A
  skill registra a necessidade; a avaliação acontece no chamado de avaliação
  (5.6) e pode estender o prazo.
- **RIPD (relatório de impacto):** exigido quando **dois ou mais** critérios
  estão presentes — (a) dado sensível ou de criança/adolescente; (b) volume:
  1.000 titulares ou mais em 12 meses **ou** uso recorrente em produção;
  (c) finalidade: decisão automatizada sem revisão humana, perfilamento ou
  monitoramento contínuo de pessoas; (d) compartilhamento com terceiro
  externo à Supporte (API, integração, exportação, nuvem de terceiro). Dado
  sensível de criança/adolescente exige RIPD sempre.
- **Criptografia:** o código-fonte deve garantir que dados confidenciais ou
  sensíveis recebam tratamento restrito, implementando criptografia adequada em
  trânsito e em repouso; proibido armazenar, exibir ou logar dado pessoal
  identificável ou confidencial em texto claro.
- **Anonimização:** massas de dados reais de produção não podem ser usadas em
  ambientes de desenvolvimento ou homologação sem a devida anonimização ou
  mascaramento. Dado da empresa só entra em homologação, via DW; na máquina
  local roda só o seed fictício.
- **Nada de teste para produção:** entre ambientes transita só código,
  scripts e pacotes validados — nunca dado.

#### 4.6 Dados Pessoais — Higiene LGPD

Regras de **higiene técnica** no trato de dados pessoais (nome, CPF, e-mail,
telefone, endereço etc.). Elas **não substituem avaliação jurídica** de
conformidade com a LGPD — o que se verifica aqui é a disciplina técnica mínima
esperada de qualquer aplicação que toque dado de pessoa.

1. **Inventário:** todo dado pessoal tratado deve estar listado no
   `PLANEJAMENTO.md` e/ou `README.md` (qual dado, de onde vem, para quê).
2. **Exige back-end:** proibido tratar dado pessoal em aplicação estática; o
   front-end recebe apenas o necessário para exibição.
3. **Acesso restrito:** aplicação que trata dado pessoal exige login —
   obrigatório em produção, recomendado já em homologação; aplicar RBAC (seção
   4.3) quando houver dado sensível/confidencial.
4. **Seed 100% fictício:** proibido dado pessoal real em scripts de seed
   (alinhar com anonimização da seção 4.5).
5. **Nunca em URL:** dado pessoal não trafega em query string/parâmetros de URL.
6. **Logs:** não registrar dado pessoal em texto puro (reforço da seção 4.1).
7. **Minimização:** coletar/armazenar apenas os dados que os fluxos documentados
   justificam.
8. **Fonte:** dado pessoal da empresa é consumido exclusivamente via DW (única
   fonte permitida).
9. **Retenção e descarte (PO-SI-0006) e direitos do titular (PO-SI-0004):**
   todo dado pessoal guardado pela aplicação tem **prazo de retenção** e
   **forma de descarte** documentados no `PLANEJAMENTO.md`/README (ex.:
   recrutamento 90 dias após reprovação; dado de acesso enquanto durar o
   contrato; comercial 10 anos após o término). A aplicação precisa permitir
   eliminar ou anonimizar o dado ao fim do prazo ou a pedido do titular —
   pedidos chegam por `privacidade@supplog.com` e são respondidos em até 15
   dias úteis, então o responsável precisa saber localizar e apagar o dado.
   Dado pessoal sem prazo é não-conformidade.

#### 4.7 Aplicações de uso externo

Aplica-se quando a aplicação é acessível **fora da rede corporativa** ou por
usuários que **não** são colaboradores. Além de 4.1–4.6, é obrigatório:

- **MFA/2FA** para todo acesso humano — coberto pelo **Login Único** (4.4):
  a autenticação, inclusive o fator adicional, é do SSO/conta Microsoft; a
  aplicação **não implementa MFA próprio**. No cadastro do SSO, "Quem pode
  entrar" deve refletir o público externo (externos ou ambos). Acessos
  machine-to-machine (APIs, integrações, automações): OAuth 2.0 client
  credentials, certificados mTLS ou chaves de API **rotacionáveis**.
- **HTTPS com TLS 1.2+** em todas as rotas e APIs — HTTP em texto claro proibido.
- **Rate limiting** e proteção contra credential stuffing nos endpoints expostos.
- **Cabeçalhos de segurança HTTP:** no mínimo CSP, HSTS e X-Frame-Options.
- **CSRF:** defesas ativas com tokens criptográficos únicos e transitórios.
- **Certificados** emitidos por AC confiável — autoassinados proibidos em
  produção.
- **Superfície mínima:** só portas necessárias (ex.: 443); sem SSH, RDP ou banco
  expostos à internet; sem painéis administrativos, de infraestrutura ou de
  debug públicos.
- **Herança do interno (PO-SI-0016, 11.3.8):** contas nominais (4.3), Login
  Único com validação de `tipo` no servidor (4.4), sessão, ações críticas e
  classificação de risco (4.9) e privilégio mínimo no banco (4.3) continuam
  obrigatórios.

#### 4.8 Governança do desenvolvimento seguro _(novo na v1.4)_

Obrigações que cercam o código, vindas da **PO-SI-0016** e da
**PO-SI-0015 – Uso Responsável de IA**. Valem para todo tipo de aplicação.

1. **Termo de Ciência e Responsabilidade (FO-SI-0025):** o responsável pela
   aplicação assina o termo **antes de iniciar o desenvolvimento** e antes de
   submeter qualquer aplicação à validação, use ou não ferramenta de IA. A
   Segurança da Informação envia o termo junto com a licença da ferramenta;
   ele é reassinado a cada revisão relevante da PO-SI-0015 ou da PO-SI-0016.
2. **Ferramenta homologada, conta corporativa:** o desenvolvimento usa só
   ferramentas de IA homologadas (inventário no FLUIG), acessadas com conta
   corporativa. Conta pessoal, versão gratuita ou plataforma pública não
   homologada para inserir, analisar ou refatorar código da empresa é
   proibida (Shadow IA). Dado pessoal, credencial, segredo de negócio ou
   código proprietário nunca entra em ferramenta não homologada; em
   ferramenta homologada, dado confidencial entra mascarado.
3. **Responsabilidade é humana:** a IA não transfere responsabilidade. Todo
   código gerado é revisado criticamente pelo responsável antes de ser
   submetido (validação de entradas, erros, autenticação, ausência de
   "alucinações" — função, lógica ou pacote inexistente) e depois pela
   Sustentação e pela Segurança da Informação antes de produção.
4. **Hospedagem e teste só nos ambientes da empresa:** a aplicação roda na
   máquina local do responsável e nos ambientes disponibilizados pelo TI.
   É vedado hospedar, testar ou publicar artefatos da empresa em plataforma
   externa (Vercel, Netlify, Render, Supabase, GitHub Pages e similares) ou
   em conta pessoal, mesmo protótipo com dado fictício. Protótipo ou prova
   de conceito disponibilizado fora do ambiente corporativo passa pelo mesmo
   fluxo de validação (5.6).
5. **Código só no repositório oficial (2.9):** proibido desenvolver, testar
   ou guardar código, scripts ou pastas de projeto em servidor de arquivos
   compartilhado. Proibido publicar prints, vídeos ou trechos de código da
   aplicação em redes sociais, fóruns ou aplicativos de mensagem sem
   validação da Segurança da Informação.
6. **Canais oficiais:** aprovações, passagens de ambiente e validações de
   deploy tramitam só por e-mail corporativo, Teams e o sistema de chamados
   — com preferência pelo chamado no SuppHub (5.6). A PO-SI-0016 rev. 01 cita
   o Fluig como sistema de chamados; os chamados do vibe coding passaram ao
   SuppHub.
7. **Autoanálise de segurança antes de submeter:** o responsável roda a
   `/supplog-seguranca` (checklist item a item da PO-SI-0016 + varredura de
   dependências) e corrige o apontado antes do handoff. O `.zip` entregue
   leva o `RELATORIO-SEGURANCA.md`.
8. **Sem vulnerabilidade Alta ou Crítica em produção:** o código é escaneado
   antes de qualquer subida; deploy com vulnerabilidade Alta/Crítica só com
   aceite de risco formal da Alta Gestão e da Segurança da Informação.
   Zero-day em dependência tem prioridade máxima de correção. A Segurança da
   Informação pode retirar do ar qualquer aplicação com falha não corrigida.
9. **Autor sem acesso à produção:** quem desenvolve não tem credencial
   administrativa nem acesso direto ao ambiente de produção; alterações após
   a publicação seguem a 5.10.
10. **Incidente:** vazamento de dado ou credencial em ferramenta de IA,
    comportamento anômalo de agente ou uso de ferramenta não homologada é
    incidente de segurança — reporte imediatamente à Segurança da
    Informação.

> Detalhes normativos, sanções e fluxo formal de aprovação: **PO-SI-0016**,
> **PO-SI-0015** e **PGP-SI-0015** no GED (FLUIG).

#### 4.9 Sessão, ações críticas e classificação de risco _(novo na v1.7)_

Tradução dos itens **11.2** (sessão) e **11.4** (classificação de risco) da
PO-SI-0016. Vale para toda aplicação com login, interna ou externa — as
externas herdam os mesmos controles (11.3.8). Automação sem tela e estático
público, sem login, ficam fora.

**Classificação de risco (11.4.1 a 11.4.7).** Toda aplicação é classificada
como **comum** ou de **alto risco** antes da construção. É de alto risco a
que atende a **pelo menos um** critério do item 11.4.2:

1. processa **dados financeiros** — pagamentos, faturamento, cobrança,
   contas bancárias, valores de fretes e de contratos;
2. processa dados de **recursos humanos ou departamento pessoal** — folha de
   pagamento, avaliações, dados funcionais, documentos de colaboradores;
3. processa **dados pessoais sensíveis** (LGPD) ou dados pessoais de
   clientes, parceiros ou colaboradores **além da identificação do próprio
   usuário logado**;
4. processa informações classificadas como **confidenciais** (4.5);
5. permite **acesso administrativo** — gestão de usuários e permissões,
   configuração de sistemas ou de infraestrutura.

**Na dúvida, alto risco.** A classificação e o critério que a motivou são
registrados no `PLANEJAMENTO.md` (e no README, 2.7) e informados no pedido de
cadastro no SSO, no campo **"alto risco"** (4.4). Mudou o escopo da aplicação
(passou a tratar um desses dados), reclassifique e atualize o cadastro.

**Tempos de sessão (tabela do 11.2.4).** Os valores são **limites máximos**:
tempo acima da tabela é não-conformidade; tempo menor é permitido.

| Controle                                        | Aplicação comum                    | Alto risco                                        |
| ----------------------------------------------- | ---------------------------------- | ------------------------------------------------- |
| Expiração sem uso                               | 30 minutos                         | 5 minutos                                         |
| Duração máxima, contada do login                | 12 horas                           | 8 horas                                           |
| Aviso de expiração                              | recomendado, 2 minutos antes       | **obrigatório**, 2 minutos antes                  |
| "Lembrar-me"                                    | não implementar                    | **proibido**                                      |
| Confirmação de identidade no login              | pelo Login Único                   | o SSO pede a confirmação à Microsoft em todo login |
| Confirmação de identidade antes de ação crítica | no máximo 5 minutos antes da ação  | no máximo 5 minutos antes da ação                 |

**Regras da sessão:**

1. **Login pelo SSO corporativo (11.2.1).** Login próprio só como exceção
   aprovada pela Segurança da Informação (4.4.1).
2. **Sessão controlada no servidor (11.2.3).** O servidor guarda o instante
   do login e o do último uso (sessão server-side, ou cookie cifrado que o
   navegador não lê nem altera) e decide, **a cada requisição**, se a sessão
   ainda vale. Contador só no navegador (`setTimeout`, relógio em
   `localStorage`) **não vale** como controle: o JavaScript serve apenas
   para mostrar o aviso. O logout invalida a sessão no servidor (11.1.9) e
   no SSO (4.4).
3. **O que conta como uso (11.2.5).** Uso é **ação do usuário que gera
   requisição ao servidor** (abrir tela, salvar, buscar, clicar em
   "Continuar" no aviso). **Não reiniciam a contagem:** polling, atualização
   automática de painel, verificação de sessão e a renovação de tokens feita
   pelo servidor. Na prática: o middleware só atualiza o último uso nas
   requisições disparadas pela pessoa; as rotas automáticas ficam numa lista
   **no servidor** (ou são marcadas pelo front e tratadas pelo middleware) e
   passam sem renovar. Movimento de mouse ou teclado sem requisição também
   não conta.
4. **Duração máxima (11.2.6).** Conta **a partir do login** e não é
   reiniciada pelo uso nem pela renovação de tokens. Atingido o limite, a
   sessão expira mesmo com a pessoa trabalhando.
5. **Aviso de expiração.** Dois minutos antes de expirar, a tela avisa e
   oferece continuar (o que gera uma requisição de uso) ou sair. O tempo
   restante vem do servidor, por rota que **não** renova a sessão.
   Recomendado em aplicação comum; obrigatório em alto risco.
6. **Ao expirar (11.2.7).** (a) Encerrar a sessão **no servidor** e
   descartar os tokens (`id_token`, `refresh_token`, access token); (b)
   redirecionar ao SSO — `/entrar?destino=<página>` — preservando a página
   de retorno; requisição de API devolve `401` e o front faz o
   redirecionamento; (c) **não executar** a ação enviada depois da
   expiração: o servidor confere a validade antes de processar e nunca
   reenvia sozinho, após o novo login, o que tinha sido submetido.
7. **"Lembrar-me" (12.6).** Não se implementa em aplicação comum e é
   proibido em alto risco. Só faz sentido em aplicação sem SSO (exceção
   4.4.1).

**Ações críticas e reautenticação (11.2.8 e 11.2.9).** São ações críticas:
**aprovação**; **transação financeira**; **alteração salarial ou de
pagamento**; **exportação em massa de dados pessoais ou confidenciais**; e
**gestão de usuários e permissões**. Antes de executar qualquer uma delas, em
aplicação comum ou de alto risco:

1. A rota que executa a ação confere, **no servidor**, quando a identidade
   foi confirmada pela última vez (o `auth_time` do `id_token`, guardado na
   sessão).
2. Se faz **mais de 5 minutos**, a ação não é executada: o servidor registra
   o instante do pedido e manda a pessoa ao SSO com **`prompt=login`**
   (pelo `/entrar`, com o destino de volta para a tela da ação).
3. No retorno (`/entrar/callback`), além das validações de sempre (4.4), o
   servidor confere que o **`auth_time` do novo `id_token` é posterior ao
   instante do pedido**. Token sem `auth_time`, ou com `auth_time` anterior
   ao pedido, é recusado.
4. Só então a pessoa conclui a ação. **Sem essa conferência, a ação não pode
   ser executada** — esconder o botão ou pedir "tem certeza?" na tela não
   substitui a verificação no servidor.

Use a biblioteca OIDC para acrescentar o parâmetro (Authlib:
`authorize_redirect(redirect_uri, prompt="login")`; `openid-client`:
`prompt: 'login'` nos parâmetros da autorização) e para ler o claim já
validado. Registre a reautenticação e a ação na trilha de auditoria (4.1).

**Controles extras do alto risco (11.4.8).** Além dos tempos da tabela:

- **Trilha de auditoria:** registro das ações relevantes (quem — `sub` —,
  o quê, quando, IP, resultado), consultável pelo responsável e sem dado
  confidencial em texto claro.
- **Criptografia** dos dados em trânsito e em repouso (4.5).
- **Revisão semestral de acessos:** o responsável revisa a cada seis meses
  quem tem acesso e com qual perfil; a aplicação precisa permitir listar
  usuários, perfis e último acesso, e o PLANEJAMENTO registra quem faz a
  revisão.
- **Análise da Segurança da Informação:** a aplicação passa por análise da
  SI, que a identifica pelo campo "alto risco" do cadastro no SSO.

**Não-conformidades** (apontadas pela `/supplog-check` e pela
`/supplog-seguranca`): timeout só no front-end; polling ou atualização
automática renovando a sessão; tempos acima da tabela; ação crítica sem
conferência do `auth_time`; "Lembrar-me" em aplicação de alto risco.

---

### 5. Ambiente (Homologação x Produção)

Esta seção descreve o que é livre durante o desenvolvimento em homologação e quais
regras passam a valer quando a aplicação é promovida para produção.

#### 5.1 Banco de Dados _(reescrito na v1.5)_

O banco é **PostgreSQL nas duas fases**. O que muda é quem cria:

| Fase                          | Banco      | Quem cria                                                                                                                         |
| ----------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Desenvolvimento (homologação) | PostgreSQL | Já existe no servidor de homologação, com as permissões dadas pelo administrador. A aplicação cria **as suas tabelas** nele pelos scripts (3.5) |
| Produção                      | PostgreSQL | O TI, somente depois da aprovação do projeto                                                                                      |

- Ninguém cria banco manualmente: em homologação, cada aplicação cria as
  próprias tabelas no banco disponibilizado, rodando `scripts_criacao.sql` e
  depois o seed (3.7).
- **A máquina local usa esse mesmo banco.** O acesso é por **usuário
  individual**, um por dev, pedido ao **administrador do servidor**, e só
  funciona pela **rede da empresa**. Peça o acesso no início do projeto
  (passo a passo em docs.supplog.com).
- A conexão fica só em variável de ambiente — `DATABASE_URL`
  (`postgresql://<usuario>:<senha>@<host>:5432/<banco>`) no `.env`, com o
  formato e valores fictícios no `.env.example` (5.3). Senha nunca no código,
  no commit ou no prompt.
- O banco é o **da própria aplicação**: dado da empresa não mora nele — vem
  do DW, e só no ambiente de homologação ou em produção (4.6, item 8).
- Produção: o TI recria o schema a partir de `scripts_criacao.sql` e aplica
  a `DATABASE_URL` real com as demais variáveis (5.3).

#### 5.2 Dados de Teste (Seed)

- **Homologação:** script de seed deve existir e ser executado para testes.
- **Produção:** o script **não pode continuar existindo** no projeto.

#### 5.3 Variáveis de Ambiente e Configuração

- **Homologação:** valores ficam só no `.env`, fora do repositório, sob
  responsabilidade do solicitante — inclui a `DATABASE_URL` com o usuário
  individual do PostgreSQL de homologação (5.1) e os `SSO_*` (5.4).
- **Produção:** o solicitante repassa os valores reais para o TI aplicar; a
  `DATABASE_URL` de produção é do TI.

#### 5.4 Autenticação

- **Homologação:** a aplicação já nasce integrada ao **Login Único** (4.4) — o
  cadastro no SSO aceita Redirect URIs de `localhost`, então o login funciona
  local e em homologação com o mesmo código. Enquanto o administrador do SSO
  não aprova a aplicação, o login é recusado e o desenvolvimento segue; o teste
  do fluxo de login depende da aprovação.
- **Produção:** obrigatório **Login Único** com a aplicação **aprovada** no SSO
  e as Redirect URIs de produção no subdomínio do chamado (5.6) —
  `https://<subdominio>.<dominio>/entrar/callback` e
  `https://<subdominio>.<dominio>/`, com `<dominio>` =
  `supportelogistica.com.br` (interno) ou `supplog.com` (externo) —
  cadastradas byte a byte.
  `SSO_APP_URL` e `SSO_CLIENT_SECRET` reais são repassados ao TI junto com as
  demais variáveis (5.3), por canal seguro. Incluir Redirect URI nova em
  aplicação aprovada reenvia o cadastro para aprovação — faça isso antes de
  solicitar a subida.

> Aplicações em produção com login próprio (anteriores ao Login Único) devem ser
> adaptadas ao SSO (skill `/supplog-sso`); até a adaptação, seguem a **4.4.1**.

#### 5.5 Responsabilidade de Manutenção

- **Homologação:** responsabilidade do solicitante/área que criou a aplicação.
- **Produção:** responsabilidade passa a ser do TI.

#### 5.6 Chamado de avaliação e subdomínio _(atualizado na v1.6)_

A entrega é formalizada por **chamado no SuppHub**
([supphub.supplog.com](https://supphub.supplog.com/)), no serviço
**Avaliação de Desenvolvimento de IA** (Tecnologia da Informação → T.I.
Geral), com Tipo Solicitação **Novo sistema** — o mesmo serviço e o mesmo
tipo do chamado de criação do repositório (2.9), mas um chamado distinto: o
texto diz que é pedido de avaliação para subida à produção. O `.zip` do
projeto vai anexado (gerado pela `/supplog-handoff`, sem segredos). É esse
chamado que coloca a aplicação na fila de avaliação e a leva à homologação e
à produção.

**Subdomínio obrigatório.** O texto do chamado informa o **subdomínio
desejado** para a aplicação em produção: nome curto, minúsculas, sem acento
e sem espaço, hífen entre palavras — o mesmo valor usado como `client_id` no
SSO (4.4). O **domínio depende do escopo** da aplicação (4.7):

| Escopo                                           | Endereço em produção                       |
| ------------------------------------------------ | ------------------------------------------ |
| **Interno** (rede corporativa, só colaboradores) | `nome-da-aplicacao.supportelogistica.com.br` |
| **Externo** (fora da rede ou usuários externos)  | `nome-da-aplicacao.supplog.com`            |

Chamado sem subdomínio **não segue para o deploy**. É nesse endereço
que ficam as Redirect URIs de produção no SSO e o valor de produção de
`SSO_APP_URL`; decida o subdomínio antes de cadastrá-las, para o endereço
cadastrado e o publicado serem o mesmo. Automação sem tela nem API não tem
subdomínio ("Não se aplica").

O texto do chamado traz ainda: nome e descrição da aplicação; responsável
(nome, área, e-mail corporativo); stack e porte; repositório; fontes do DW;
dados do Login Único (`client_id`, status, Redirect URIs de produção — nunca
o secret); classificação dos dados (4.5) e se há dado pessoal (DPO/ROPA/RIPD);
e os relatórios `RELATORIO-CHECK.md` e `RELATORIO-SEGURANCA.md` no pacote.

- **Homologação:** solicitação simples, com permanência de até 10 dias úteis.
- **Produção:** sujeito ao SLA de avaliação descrito a seguir.

#### 5.7 SLA de Avaliação e Subida para Produção

1. A aplicação permanece em homologação por até **10 dias úteis**.
2. Dentro desse prazo (ou ao final dele), o solicitante pede a subida para
   produção **como acompanhamento do mesmo chamado** de avaliação (5.6) — não
   há um segundo chamado; é por ele que se respondem as pendências.
3. O TI tem SLA de **10 dias úteis** para avaliar desenvolvimento e segurança, e
   realizar os ajustes necessários. A avaliação corre em **duas frentes**,
   cada uma com parecer próprio: **Sustentação** (desenvolvimento,
   sustentabilidade, clean code) e, aprovada essa, **Segurança da Informação**
   (requisitos da seção 4, varredura de vulnerabilidades, governança de
   acessos). Aplicação com dado sensível pode ainda ir ao **Jurídico**/DPO,
   o que pode estender o prazo (PO-SI-0016, item 15).

- **Se aprovado:** a aplicação sobe para produção.
- **Se reprovado:** a aplicação sai da homologação; o solicitante corrige
  localmente e solicita nova homologação.
- **Se os 10 dias de homologação terminarem sem solicitação de produção:** o TI
  contata o solicitante para decidir entre avaliar ou remover. Se em até **2 dias
  úteis** não houver resposta do solicitante ou de seu gestor, a aplicação é
  **removida
  automaticamente**.

#### 5.8 Restrição de Ambiente de Produção

> É **proibido** publicar, mesmo que aprovada, qualquer aplicação que consome
> dados do DW da empresa em ambiente de produção que não seja o ambiente de
> produção interno da própria empresa. Infraestrutura externa ou de terceiros não
> é permitida para esse fim.

#### 5.9 Critério de Recusa por Redundância

O TI pode recusar uma proposta de aplicação, **em qualquer etapa** (homologação ou
produção), caso já exista solução equivalente entre as aplicações já consolidadas
da empresa. A decisão é registrada com justificativa e é final.

#### 5.10 Depois da produção _(atualizado na v1.6)_

Publicada, a aplicação entra na sustentação do TI (5.5) e o autor deixa de
ter acesso direto à produção (4.8). Toda alteração começa por chamado no
SuppHub, no mesmo serviço **Avaliação de Desenvolvimento de IA** da 5.6, com
Tipo Solicitação **Melhoria em solução já criada com IA**. A opção é a mesma
para os dois pedidos abaixo; o texto do chamado diz se é Manutenção ou
Melhoria:

| Pedido         | Quando usar                                                      | Quem implementa                                   |
| -------------- | ---------------------------------------------------------------- | ------------------------------------------------- |
| **Manutenção** | Bugs, falhas e inconsistências — a aplicação não faz o que deveria | O TI, a partir do comportamento esperado descrito |
| **Melhoria**   | Novos desenvolvimentos, mudanças de interface, qualquer evolução | O responsável, em branch e pull request           |

Na melhoria: abra o chamado, crie uma branch no repositório da aplicação,
abra a pull request e, pelo chamado, solicite à Sustentação o merge e o
deploy. Padrão de branch e PR:
[Branch e pull request](https://docs.supplog.com/vibe-coding/boas-praticas/branch-e-pull-request).

---

### 6. Glossário

- **DW (Data Warehouse):** base de dados centralizada da empresa, **única fonte
  permitida** de consumo de dados pelas aplicações.
- **LTS (Long Term Support):** versão de uma linguagem/tecnologia com suporte
  estendido e maior estabilidade, recomendada para uso em produção.
- **ORM (Object-Relational Mapping):** camada de software que traduz código
  orientado a objetos em comandos de banco de dados. **Não aprovado** neste
  padrão — o acesso ao banco deve ser feito via SQL puro.
- **PostgreSQL:** banco de dados relacional usado nas duas fases (seção 5.1).
  Em homologação já existe no servidor e a aplicação cria nele as próprias
  tabelas — é o mesmo banco que a máquina local usa, pela rede da empresa,
  com usuário individual. Em produção é criado pelo TI após a aprovação.
- **Seed:** script que popula o banco de dados com dados fictícios, permitindo
  testar a aplicação sem depender de dado real.
- **Prepared Statements / Queries Parametrizadas:** forma segura de executar
  comandos SQL passando valores de entrada como parâmetros, e não concatenados na
  string da query. Principal proteção contra SQL Injection.
- **SQL Injection:** vulnerabilidade em que um invasor insere comandos SQL
  maliciosos através de campos de entrada não validados.
- **XSS (Cross-Site Scripting):** vulnerabilidade que permite a injeção de scripts
  maliciosos em páginas visualizadas por outros usuários, geralmente por falta de
  escape de conteúdo dinâmico.
- **BOLA (Broken Object Level Authorization):** falha em que o sistema não
  verifica se o usuário autenticado tem permissão sobre o objeto/recurso
  solicitado (ex.: acessar registro de outro usuário só mudando o id na URL).
- **RBAC (Role-Based Access Control):** controle de acesso por grupos ou perfis,
  restringindo funcionalidades sensíveis a quem está autorizado.
- **SSO (Single Sign-On) / Login Único:** serviço de autenticação centralizada
  da Supporte em `https://supplog.com` (seção 4.4). O usuário faz login uma única
  vez com a conta Microsoft e passa a ter acesso às aplicações permitidas, sem
  autenticar de novo em cada uma.
- **OIDC (OpenID Connect):** padrão aberto de autenticação sobre OAuth 2.0 usado
  pelo Login Único; a aplicação redireciona a pessoa ao provedor e recebe um
  `id_token` com a identidade validada.
- **PKCE (S256):** extensão do OAuth que protege a troca do código de
  autorização com um par `code_verifier`/`code_challenge`; obrigatório no Login
  Único, mesmo com `client_secret`.
- **`client_id` / `client_secret`:** identificador público e senha da aplicação
  cadastrada no SSO. O secret aparece uma vez no cadastro e vive só no `.env`.
- **Redirect URI:** endereço da aplicação para onde o SSO devolve a pessoa após
  o login (`/entrar/callback`) ou o logout (`/`); precisa estar cadastrado
  exatamente igual.
- **`id_token`:** JWT assinado pelo SSO com as claims da pessoa (`sub`, nome,
  e-mail, `tipo`, departamento, cargo, foto); validado via JWKS.
- **`sub`:** identificador estável do usuário no SSO — a chave do usuário no
  banco da aplicação (nunca o e-mail).
- **`auth_time`:** claim do `id_token` com o instante em que a pessoa
  confirmou a identidade pela última vez; conferido antes de ação crítica
  (seção 4.9).
- **`prompt=login`:** parâmetro da autorização OIDC que obriga o SSO a pedir
  a confirmação de identidade de novo, mesmo com sessão central viva.
- **Alto risco:** classificação da aplicação que atende a algum critério do
  item 11.4.2 da PO-SI-0016 (dado financeiro, RH, dado pessoal sensível ou
  de terceiros, informação confidencial, acesso administrativo). Encurta a
  sessão e exige controles extras (seção 4.9).
- **Ação crítica:** aprovação, transação financeira, alteração salarial ou
  de pagamento, exportação em massa de dado pessoal ou confidencial, gestão
  de usuários e permissões — exige confirmação de identidade recente (seção
  4.9).
- **Endpoint:** uma rota/URL específica de uma API que executa uma ação (ex.:
  criar, listar, atualizar um registro).
- **Hash (bcrypt / argon2):** algoritmo que transforma uma senha em um valor
  irreversível, usado para armazenar senhas com segurança, sem guardar o texto
  original. Relevante apenas no login próprio de exceção (4.4.1).
- **SLA (Service Level Agreement):** prazo/acordo de nível de serviço, usado neste
  documento para definir o tempo de resposta do TI na avaliação de aplicações.
- **LGPD (Lei Geral de Proteção de Dados):** lei brasileira que disciplina o
  tratamento de dados pessoais. Neste padrão, a seção **4.6** define a **higiene
  técnica** mínima — a conformidade jurídica é avaliada fora do escopo das skills.
- **PO-SI-0016:** Política de Desenvolvimento Seguro da empresa (GED/FLUIG). As
  seções **4.1–4.9** deste padrão são a tradução operacional para o
  desenvolvimento assistido por IA (Vibe Coding);
  a política completa no FLUIG permanece a fonte normativa.
- **PO-SI-0015:** Política de Uso Responsável de Inteligência Artificial —
  ferramentas homologadas, conta corporativa, mascaramento de dado
  confidencial, revisão humana e declaração de uso de IA (seção 4.8).
- **FO-SI-0025:** Termo de Ciência e Responsabilidade para uso de IA, assinado
  pelo responsável antes de iniciar o desenvolvimento (seção 4.8).
- **DPO (Encarregado):** pessoa que responde pelo tratamento de dados pessoais
  na empresa; avalia toda aplicação que trata dado pessoal (seção 4.5).
- **ROPA:** Registro de Operações de Tratamento de Dados Pessoais — inventário
  formal onde a aplicação que trata dado pessoal é registrada (seção 4.5).
- **RIPD:** Relatório de Impacto à Proteção de Dados Pessoais — exigido em
  tratamento de alto risco, pelos critérios da seção 4.5.
- **Subdomínio:** a parte que vem antes do domínio no endereço da aplicação
  em produção — `nome-da-aplicacao.supportelogistica.com.br` para app
  interno, `nome-da-aplicacao.supplog.com` para app externo; obrigatório no
  chamado de avaliação (seção 5.6) e base das Redirect URIs de produção.
- **SuppHub:** sistema de chamados da Supporte (`supphub.supplog.com`, com o
  Login Único). Os chamados do vibe coding — repositório (2.9), avaliação
  (5.6), manutenção e melhoria (5.10) — são abertos no serviço **Avaliação de
  Desenvolvimento de IA**. O GED de políticas continua no Fluig.
- **MFA / 2FA:** autenticação multifator — obrigatória para acesso humano em
  aplicações de uso externo (seção 4.7); com o Login Único, é provida pelo
  SSO/conta Microsoft, não pela aplicação.
