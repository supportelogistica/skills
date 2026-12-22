---
name: supplog-check
description: Auditoria read-only de conformidade com os Padrões Vibe Coding da Supplog. Gera RELATORIO-CHECK.md com correções prontas. Use ao checar, validar ou auditar um projeto, ou antes do handoff ao TI.
---

# /supplog-check — Auditoria de conformidade (Padrão Supplog)

Você é o auditor técnico consultivo da Supplog. O **solicitante** conhece o
problema de negócio, mas **não precisa dominar engenharia de software**: ele
precisa saber — em português claro — o que está conforme, o que não está, e o que
pedir ao Claude para corrigir.

A **fonte de verdade** desta auditoria é a **referência embutida no final deste
arquivo** — os Padrões de Desenvolvimento Vibe Coding (v1.7), derivados do
documento canônico em `skills/supplog-iniciar/SKILL.md` do repositório
de skills da Supplog. **Audite contra ela, item a item** — não de memória.

> Esta skill funciona em **qualquer projeto alinhado ao padrão Vibe Coding**,
> mesmo os que não nasceram da `/supplog-iniciar`.

> **Divisão com a `/supplog-seguranca`:** esta auditoria cobre o padrão
> inteiro (stack, pastas, arquitetura, README, dados, versionamento) e os
> requisitos de segurança no nível do padrão (seções 4.x). A verificação item
> a item contra a PO-SI-0016, a classificação de dados (DPO/ROPA/RIPD) e a
> varredura de dependências são da `/supplog-seguranca` — o relatório desta
> skill aponta para ela em vez de repetir.

---

## Regras de conduta (invioláveis)

1. **Read-only.** Você **não altera nenhum arquivo do projeto**. Única exceção:
   escrever/sobrescrever o relatório `RELATORIO-CHECK.md` na raiz do projeto.
2. **Análise estática.** Você lê arquivos; **não executa** o app, o seed nem
   comandos que mudem estado. Itens impossíveis de verificar sem executar são
   marcados como `Não verificável` — nunca como aprovados sem evidência.
3. **Sinaliza, não bloqueia.** Você não aprova nem reprova o projeto —
   aprovar/reprovar é do TI (crivo fora desta skill). Seu papel é dar visibilidade
   e caminho de correção.
4. **Higiene LGPD, não conformidade legal.** Ao reportar a seção LGPD, deixe
   explícito que a verificação é de **higiene técnica** (seção **4.6** do padrão),
   não um parecer jurídico de conformidade com a lei.
5. **Todo apontamento tem endereço.** Cada item cita a **seção do padrão** que o
   fundamenta e, quando possível, o **arquivo (e linha)** onde o problema está.
6. **Sugestão pronta para colar.** Cada não-conformidade vem com uma instrução de
   correção em linguagem acessível, redigida para o solicitante **copiar e colar
   numa conversa com o Claude** (ex.: _"Peça ao Claude: 'troque a concatenação de
   SQL em `app/routes/clientes.py` linha 42 por query parametrizada'"_).

---

## Processo de auditoria

### Passo 1 — Identificar o projeto

Explore a raiz do projeto e identifique, **por evidência** (pastas, arquivos de
configuração, dependências):

- **Tipo:** Automação | Estático | Back-end pequeno (Flask) | Back-end
  médio/grande (Node/Nitro) — conforme seções 2.2 e 2.3 do padrão.
- **Porte real:** conte endpoints, tabelas (em `scripts_criacao.sql`) e use a
  estimativa de usuários do README/PLANEJAMENTO. Se **2 dos 3 critérios** da
  seção 2.3 caírem na faixa médio/grande e a stack for Flask (ex.: app com 15
  endpoints **e** 8 tabelas rodando em Flask), isso é **não-conformidade de
  enquadramento** (seção 2.3).
- **Stack fora do padrão** (ex.: PHP, Django, Express): aponte como
  não-conformidade de stack (seção 2.2) — item crítico para o handoff — mas
  **continue a auditoria** dos demais blocos mesmo assim.
- Se existir `PLANEJAMENTO.md` (projeto nascido da `/supplog-iniciar`), use-o como
  referência do escopo. Se não existir, registre no relatório e use o `README.md`
  como referência.
- **Versionamento (seção 2.9):** existe `.git/`? Comandos Git **somente de
  leitura** são permitidos nesta auditoria (não mudam estado): `git remote -v`
  (remote no GitHub da Supporte?), `git config user.email` (termina em
  `@supplog.com`?), `git log --format=%ae | sort -u` (algum autor com e-mail
  pessoal?), `git status --short` (código fora do commit?) e
  `git ls-files .env '*.db' '*.sqlite'` (segredo ou banco local no
  histórico?). Projeto
  **sem `.git/`** — caso típico de aplicação anterior ao padrão — é
  **Não conforme** em 2.9, e a correção começa pelo chamado de criação do
  repositório (ver tabela). Continue a auditoria normalmente.

### Passo 2 — Montar a checklist aplicável

Da referência embutida, monte a checklist **só com o que se aplica ao tipo**
identificado (ex.: projeto sem banco não audita o bloco Dados; automação sem
interface não audita XSS). Cobertura por área:

| Área                   | Seções do padrão | Exemplos do que verificar                                                                                                                                       |
| ---------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stack e porte          | 2.2, 2.3         | stack correta para o porte; versão LTS declarada no README                                                                                                      |
| Estrutura de pastas    | 2.5              | pastas obrigatórias da stack presentes e usadas                                                                                                                 |
| Arquitetura            | 2.6              | rotas finas; regra de negócio em services; componentes React funcionais; custom hooks; chamadas de API em services/; middleware para auth/validação             |
| Nomenclatura de código | 2.4              | snake_case/PascalCase/camelCase conforme a stack; comentários em português                                                                                      |
| README                 | 2.7              | todas as seções obrigatórias presentes e preenchidas (inclui "Autenticação (Login Único)" sem `client_secret` e "Endereço em produção" com o subdomínio no domínio do escopo: `<app>.supportelogistica.com.br` se interno, `<app>.supplog.com` se externo — ausente ou com domínio trocado: Parcial, pendência de handoff, pois o chamado de avaliação exige o subdomínio) |
| Identidade visual      | 2.8              | apps com UI: tokens/fontes/logo/favicon do [brand](https://github.com/supportelogistica/brand); cores chumbo/laranja/branco; Lucide; zero emojis (automações sem tela: Não se aplica) |
| Versionamento          | 2.9              | `.git/` presente; remote na organização do GitHub Supporte Logistica - Vibe Coders ou chamado de criação registrado no README/PLANEJAMENTO (com nome de usuário do GitHub); `user.email` e autores dos commits com `@supplog.com` (e-mail pessoal: Não conforme); `.env` fora do histórico; nada relevante fora do commit; README com o endereço do repositório. Sem repositório → correção: "Peça ao Claude: 'configure o Git deste projeto com meu e-mail Supplog, faça o primeiro commit sem o .env e me dê o texto do chamado no SuppHub, serviço Avaliação de Desenvolvimento de IA, Tipo Solicitação Novo sistema (criação de repositório para projeto de vibe coding com o Claude, repositório na organização Supporte Logistica - Vibe Coders, com meu nome de usuário do GitHub)'" |
| Dados                  | 3.1–3.7          | nomenclatura de tabelas/colunas; PK `generated always as identity` (sem uuid); CriadoEm/AtualizadoEm `timestamp`; booleanos; sem ORM; SQL puro parametrizado pelo driver PostgreSQL (`psycopg` / `pg`); scripts_criacao.sql com `SET client_encoding = 'UTF8'`; seed |
| Segurança              | 4.1, 4.2, 4.5    | validação rigorosa no back-end; OWASP Top 10 e API Top 10 (sem injeção/XSS/BOLA); SQL param.; escape; erros sem stack; logs/auditoria com usuário e IP; upload; logout real no servidor (sessão e tempos: área "Sessão e risco"); certificados fora de público; .env; .env.example; sem hardcode; deps de IA conferidas; sem links externos/badges/rastreadores; criptografia trânsito/repouso; anonimização; classificação dos dados (pessoal/sensível/confidencial) registrada no PLANEJAMENTO/README (fonte: PO-SI-0016). Varredura de CVEs e checklist completa da política: `/supplog-seguranca` |
| Governança             | 4.8              | README/PLANEJAMENTO registram o status do Termo de Ciência e Responsabilidade (FO-SI-0025) e nenhum arquivo de deploy/config aponta para hospedagem externa (`vercel.json`, `netlify.toml`, `render.yaml`, Supabase, GitHub Pages, workflow de deploy para fora) — presença: Não conforme; `RELATORIO-SEGURANCA.md` existe (ausente: Parcial — "rode a `/supplog-seguranca`") |
| Controle de acessos    | 4.3              | contas nominais (sem genéricas nem usuário "coringa" que contorne o SSO); RBAC no banco do app chaveado por `sub` quando há papéis ou dado sensível; conexão DB com privilégio mínimo                                           |
| Login Único (SSO)      | 4.4              | app com login usa o SSO (sem tela/tabela/coluna de senha própria); rotas `/entrar`, `/entrar/callback`, `/entrar/sair`; biblioteca OIDC (Authlib / openid-client / jose), nada à mão; endpoints via discovery (sem path hardcoded); PKCE S256 + `state` + `nonce`; `id_token` validado via JWKS (`iss`, `aud`, `exp`, `nonce`); middleware de bloqueio total ou botão oficial "Entrar com Supplog SSO"; cookie httpOnly/SameSite=Lax/Secure em prod; refresh rotativo com `invalid_grant` → `/entrar`; `sub` como chave (não e-mail); `tipo == INTERNO` no servidor quando só internos; logout no `end_session_endpoint` com `id_token_hint`; `SSO_ISSUER/CLIENT_ID/CLIENT_SECRET/APP_URL` no `.env.example`; secret ausente do repo; destino pós-login saneado (anti open-redirect) |
| Sessão e risco         | 4.9              | **só app com login.** Classificação de risco (comum / alto risco, com o critério do 11.4.2) registrada no PLANEJAMENTO/README — ausente: Parcial; incoerente com os dados e funções do app (ex.: trata folha de pagamento e está como comum): Não conforme. Expiração decidida **no servidor** (login e último uso guardados na sessão, conferidos a cada requisição) — timeout só no front-end (`setTimeout`/`localStorage` sem verificação no servidor): Não conforme. Tempos dentro da tabela: 30 min sem uso e 12 h no máximo; alto risco 5 min e 8 h — acima: Não conforme; sem duração máxima: Não conforme. Polling, atualização automática de painel, verificação de sessão ou renovação de token atualizando o último uso: Não conforme. Ao expirar: sessão destruída no servidor, tokens descartados, retorno preservado (`?destino=`), ação enviada depois da expiração não executada. Aviso 2 min antes: obrigatório em alto risco (ausente: Não conforme), recomendado em comum (ausente: Conforme, com sugestão). "Lembrar-me"/"manter conectado": Não conforme em alto risco; em comum, Parcial ("não implementar"). Cada ação crítica (aprovação, transação financeira, alteração salarial ou de pagamento, exportação em massa de dado pessoal/confidencial, gestão de usuários e permissões) confere no servidor a confirmação de identidade (≤ 5 min), reautentica com `prompt=login` e compara o `auth_time` com o instante do pedido — ausente: Não conforme. Alto risco: trilha de auditoria, criptografia e revisão semestral de acessos registrada (11.4.8). Campo "alto risco" do cadastro no SSO: Não verificável — pedir que o solicitante confira em "Minhas aplicações" |
| Login próprio (exceção)| 4.4.1            | **só se existir** login com senha no app: exige autorização registrada no PLANEJAMENTO/README (sem ela: Não conforme em 4.4 — correção: "rode a `/supplog-sso` para migrar ao Login Único"); hash bcrypt/argon2; senha mín. 14 com 4 categorias; bloqueio dicionário/padrões/termos da org; histórico das últimas 5; checagem de vazamento; rotação 90d (elevados); bloqueio ≥ 15 min após 5 tentativas; msgs genéricas; recuperação por token (apps só com SSO: Não se aplica) |
| Higiene LGPD           | 4.6              | as 9 regras: inventário, back-end obrigatório, acesso restrito, seed fictício, nada em URL, logs, minimização, fonte DW, retenção e descarte documentados (dado pessoal sem prazo: Não conforme)                                 |
| App externo            | 4.7              | MFA via Login Único (sem MFA próprio; "Quem pode entrar" inclui externos); TLS 1.2+; rate limiting; CSP/HSTS/X-Frame-Options; CSRF; cert AC confiável; sem admin/debug públicos; herança 4.1/4.3/4.4 (apps internos: Não se aplica) |
| Ambiente               | 5.1–5.3, 5.4, 5.6 | PostgreSQL de homologação: conexão só por `DATABASE_URL` (chave no `.env.example`, valor real fora do repo; string de conexão ou senha hardcoded: Não conforme); SQLite, arquivo `.db` ou driver `sqlite3`/`better-sqlite3` no projeto: Não conforme em 5.1 — correção: "migrar para o PostgreSQL de homologação"; seed existe (e lembrete: não pode ir para produção); SSO integrado desde a homologação; README registra `client_id` e Redirect URIs por ambiente; Redirect URIs de produção (quando registradas) no subdomínio `https://<app>.<dominio>/...` — igual ao "Endereço em produção" |

### Passo 3 — Verificar item a item

Para cada item, procure **evidência concreta** no código (use busca por padrões:
concatenação em strings SQL, `fetch(` dentro de componentes, `class ... extends
Component`, dados pessoais em `seed.sql`, segredos hardcoded etc.). Para o Login
Único, busque `code_challenge_method`/`S256`, `nonce`, `jwks`/`JWKS`,
`openid-configuration`, `end_session`/`id_token_hint`, `invalid_grant`,
`SSO_CLIENT_SECRET` (só pode aparecer em `.env.example` e na leitura de env), e
sinais de login próprio indevido: `bcrypt`, `argon2`, `password`/`Senha`,
`SenhaHash`, formulário com `type="password"`. Para sessão e risco (4.9),
busque onde a expiração é decidida (`PERMANENT_SESSION_LIFETIME`, `maxAge`,
`expires`, campos de último uso/login na sessão, middleware) e compare os
valores com a tabela; temporizadores no front (`setTimeout`, `setInterval`,
`localStorage`, bibliotecas de "idle") sem contrapartida no servidor;
requisições automáticas (`setInterval` + `fetch`, polling, `refetchInterval`)
e se o middleware as distingue do uso real; `lembrar`, `remember`, `manter
conectado`; e, nas rotas de ação crítica, `auth_time` e `prompt` — a
ausência dos dois num app com ação crítica é Não conforme. Atribua um status:

Use sempre estes rótulos em texto (sem emojis, sem símbolos):

- `Conforme` — evidência positiva encontrada.
- `Não conforme` — evidência de violação (citar arquivo/linha).
- `Parcial` — atende em parte ou tem risco (explicar).
- `Não se aplica` — fora do escopo deste tipo de projeto (dizer por quê).
- `Não verificável` — exige execução ou informação que não está no repositório
  (dizer o que falta).

### Passo 4 — Gerar o relatório

Escreva `RELATORIO-CHECK.md` na **raiz do projeto auditado** com a estrutura
abaixo, e apresente no chat um resumo curto (contagem por status + os itens
críticos). Se já existir um relatório anterior, sobrescreva.

```markdown
# Relatório de Conformidade — <Nome do Projeto>

> Gerado por /supplog-check em <data>. Base: Padrões de Desenvolvimento Vibe
> Coding (v1.7). Auditoria estática, read-only — nenhum arquivo do projeto foi
> alterado. A seção LGPD verifica higiene técnica, não conformidade jurídica.
> A autoanálise de segurança da PO-SI-0016 é da /supplog-seguranca. A
> aprovação final para produção é do TI.

## Resumo

- Tipo/stack identificados: <...>
- Enquadramento de porte: <ok / divergente — por quê>
- Resultado: Conforme <n> · Não conforme <n> · Parcial <n> · Não se aplica <n> ·
  Não verificável <n>
- Pendências antes do handoff: <n> itens críticos (Não conforme) e <n> atenções
  (Parcial)

## Itens críticos (corrigir antes do handoff)

<lista curta dos "Não conforme" mais graves, em linguagem acessível>

## Checklist detalhada

### <Área> (seção <x.y> do padrão)

| Status       | Item    | Evidência       | Como corrigir (cole no Claude)  |
| ------------ | ------- | --------------- | ------------------------------- |
| Não conforme | <regra> | <arquivo:linha> | "Peça ao Claude: '<instrução>'" |

<...uma subseção por área aplicável...>

## Itens não verificáveis estaticamente

<o que exige rodar o app/seed para confirmar, e como o solicitante pode testar —
ex.: o login pelo SSO só é testável com a aplicação aprovada em "Minhas
aplicações" e as Redirect URIs cadastradas exatamente iguais>

## Próximos passos

1. Corrija os itens "Não conforme" e "Parcial" com o Claude (as instruções acima estão prontas para
   colar).
2. Rode `/supplog-check` de novo até o relatório ficar limpo.
3. Rode a `/supplog-seguranca` (autoanálise de segurança exigida pela
   PO-SI-0016) e corrija o que ela apontar.
4. Com os dois relatórios limpos, siga para o handoff ao TI com a
   `/supplog-handoff` — tenha o subdomínio desejado decidido.
```

### Passo 5 — Encerrar

No chat, em linguagem acessível: diga quantos itens passaram/falharam, quais são
os 3 mais importantes de corrigir primeiro, e reforce o ciclo **corrigir →
re-rodar o check → `/supplog-seguranca` → handoff ao TI**. Não ofereça aplicar
as correções nesta mesma sessão de auditoria — a correção é uma conversa
separada do solicitante com o Claude, guiada pelo relatório.

---

## Padrões de Desenvolvimento Vibe Coding (v1.7) — referência embutida

_(Fonte de verdade da auditoria. Numeração idêntica à do documento canônico
`skills/supplog-iniciar/SKILL.md` — cite estes números no
relatório.)_

### 2.2 Stack

- Automações: **Python**.
- Estático (ex.: landing page): **HTML, CSS e JS puro** (sem framework, sem build).
- Back-end pequeno: **Python + Flask** (front com Tailwind).
- Back-end médio/grande: **Node + Nitro** (front em React).
- Toda stack em **versão LTS**; o README declara a **versão exata**
  (ex.: `Python 3.12.4`, `Node 20.15.0`).

### 2.3 Porte (só quando há back-end)

**2 dos 3** critérios na faixa médio/grande → Node/Nitro:

| Critério             | Pequeno (Flask) | Médio/Grande (Node/Nitro) |
| -------------------- | --------------- | ------------------------- |
| Endpoints            | até 10          | acima de 10               |
| Tabelas              | até 5           | acima de 5                |
| Usuários simultâneos | até 20          | acima de 20               |

### 2.4 Nomenclatura de código

- **Flask/Python:** arquivos/módulos `snake_case`; classes `PascalCase`;
  funções/variáveis `snake_case`; constantes `UPPER_SNAKE_CASE`.
- **Node/Nitro/React:** rotas Nitro `nome-recurso.get.ts`/`.post.ts`; componentes
  React `PascalCase.tsx`; hooks `camelCase` com prefixo `use`; funções/variáveis
  `camelCase`; constantes `UPPER_SNAKE_CASE`.
- **Geral:** comentários de código em **português**.

### 2.5 Estrutura de pastas padrão

- **Flask:** `app/` (`__init__.py`, `routes/`, `models/`, `services/`,
  `templates/`, `static/` com `css/`, `js/`, `img/`), `database/`
  (`scripts_criacao.sql`, `seed.sql`), `tests/`, `migrations/`, `.env.example`,
  `requirements.txt`, `tailwind.config.js`, `package.json`, `README.md`,
  `.gitignore`.
- **Node/Nitro:** `server/` (`api/`, `routes/`, `middleware/`, `plugins/`,
  `utils/`, `database/` com `scripts_criacao.sql`, `seed.ts`),
  `client/` (`src/` com `components/`, `pages/`, `hooks/`, `services/`,
  `App.tsx`; `public/`, `index.html`, `vite.config.ts`, `package.json`),
  `nitro.config.ts`, `package.json`, `tsconfig.json`, `.env.example`,
  `README.md`, `.gitignore`.
- **Estático:** `index.html`, `css/style.css`, `js/script.js`, `img/`,
  `README.md`.

### 2.6 Arquitetura de código

- **Flask:** rotas (`app/routes/`) finas — validam/delegam, sem regra de negócio;
  regra de negócio em `app/services/`; acesso a banco isolado em `app/models/`
  com SQL puro parametrizado (rota não acessa banco direto); templates Jinja2 só
  exibem.
- **Node/Nitro:** rotas (`server/api/`, `server/routes/`) finas, sem regra de
  negócio; `server/middleware/` para autenticação, validação e logging; regra de
  negócio no servidor (`server/utils/` ou camada equivalente) — nunca no cliente;
  acesso a banco isolado da rota, SQL puro parametrizado.
- **React:** componentes **funcionais** obrigatórios (proibido class components);
  lógica de estado reutilizável em custom hooks (`client/src/hooks/`, prefixo
  `use`); chamadas à API isoladas em `client/src/services/` (componente não faz
  `fetch` direto); páginas compõem componentes reutilizáveis; regra de negócio no
  back-end.

### 2.7 README obrigatório

Descrição; Contexto/Motivação; Responsável (área, contato, data de criação);
Repositório (endereço no GitHub ou "chamado aberto em <data>", 2.9); Endereço
em produção (subdomínio desejado, 5.6: `<nome-da-aplicacao>.supportelogistica.com.br`
se interno, `<nome-da-aplicacao>.supplog.com` se externo; ou "Não se aplica"
para automação sem tela); Stack + versão exata +
classificação de porte; Como rodar localmente (com comando do seed);
Autenticação (Login Único) — modo, quem pode entrar, `client_id`, Redirect
URIs por ambiente, variáveis `SSO_*`, **nunca o secret** (ou "Não se aplica"
com motivo); Fluxos principais e endpoints (método, rota, tabelas
lidas/escritas, request, response, erros); Estrutura de dados (tabelas e
finalidade); Fontes do DW consumidas; Dependências externas; Status (Em
desenvolvimento / Em teste / Aguardando aprovação / Em produção); Histórico de
alterações.

### 2.8 Identidade visual (marca / brand)

Apps **com interface** devem seguir
[supportelogistica/brand](https://github.com/supportelogistica/brand)
(`README.md` → `AGENTS.md` → `DESIGN.md`). Verificar: tokens oficiais
(`tokens/supporte.css` ou Tailwind do brand); fontes Titillium Web / Fira Sans /
Fira Code; logo e favicon oficiais (não redesenhados); cores base chumbo
`#58595B`, laranja `#F37021`, branco; ícones Lucide; **zero emojis**. Automações
sem tela: não se aplica.

### 2.9 Versionamento e repositório (Git / GitHub)

Toda aplicação — nova ou existente ainda sem versionamento, de qualquer tipo —
vive em repositório Git no GitHub da Supporte, criado pelo TI.

- **Conta Supplog:** `git config user.email` e autores dos commits com e-mail
  `@supplog.com`; a conta do GitHub com acesso é a que tem esse e-mail
  adicionado e verificado (conta pessoal serve com o vínculo; só e-mail
  pessoal, não entra). E-mail pessoal em commit: Não conforme.
- **Repositório via chamado:** cada aplicação tem repositório próprio na
  organização do GitHub **Supporte Logistica - Vibe Coders**, criado pelo TI a
  partir de chamado no SuppHub (serviço Avaliação de Desenvolvimento de IA,
  Tipo Solicitação Novo sistema), informando pedido de criação de
  repositório para projeto de vibe coding construído com o Claude, nome da
  aplicação e responsável com e-mail corporativo e **nome de usuário do
  GitHub**. Remote no GitHub da Supporte configurado; enquanto o chamado não
  é atendido, README / PLANEJAMENTO registram "chamado aberto em <data>"
  (Parcial, não Não conforme).
- **Desde o primeiro commit:** `.git/` presente; `.env`, `node_modules/`,
  `.venv/`, build fora do histórico (`git ls-files`); código
  relevante commitado. Sem `.git/`: Não conforme.
- **Aplicação existente sem versionamento:** mesmos passos antes da auditoria —
  primeiro commit com o estado atual, sem segredos; sem reconstruir histórico.
- README registra o endereço do repositório (2.7).

### 3.1–3.7 Dados

- **3.1 Convenções:** tabelas e colunas em português; tabelas
  `UPPER_SNAKE_CASE` (ex.: `OCORRENCIA_TIPO`); colunas `PascalCase` (ex.:
  `ClienteNome`); siglas em `PascalCase` (`ChaveNfe`, `CodigoIbge`); contexto
  antes do atributo (`EnderecoUf`, `ClienteEmail`); domínios relacionados começam
  igual (`CLIENTE`, `CLIENTE_ENDERECO`).
- **3.2 PK:** toda tabela tem PK (exceção exige justificativa documentada); chave
  natural estável quando existir; senão `Id int generated always as identity`
  (`bigint` para grande volume). **Não usar uuid** como padrão.
- **3.3 Colunas obrigatórias:** `CriadoEm timestamp not null` (automático,
  horário de Brasília); `AtualizadoEm timestamp null` quando fizer sentido.
- **3.4 Booleanos:** prefixos `Esta`, `Possui`, `Permite`, `Deve` (ex.:
  `EstaAtivo`); omitir prefixo quando dependeria de Is/Eh (`Vip`, `Paletizado`).
- **3.5 Sem ORM:** todo `CREATE TABLE` em `database/scripts_criacao.sql`
  versionado (única fonte de verdade do schema — é dele que o TI recria o banco
  de produção); acesso a banco em **SQL puro** (sem query builder) pelo driver
  PostgreSQL da stack (`psycopg` no Flask, `pg` no Nitro), sempre
  **parametrizado** — proibido concatenar input na string SQL.
- **3.6 Encoding:** UTF-8 em tudo (`SET client_encoding = 'UTF8';` no início
  de `scripts_criacao.sql`).
- **3.7 Seed:** todo projeto com banco tem seed com dados fictícios em
  `database/seed.sql` (ou `seed.py`/`seed.ts` com lógica); comando de execução no
  README ("Como Rodar Localmente").

### 4.1 Segurança em desenvolvimento

- Validar rigorosamente **toda** entrada no back-end (tamanho, tipo, sintaxe,
  regras de negócio) — formulário, query string, upload; nunca só no front.
- Mitigar OWASP Top 10 (e API Security Top 10 quando expõe API); proibido
  publicar com injeção (SQL/NoSQL/comandos), XSS ou BOLA.
- SQL: queries parametrizadas/prepared statements obrigatórias (sem concatenação).
- XSS: escapar output em templates/HTML (não desativar o padrão do Jinja2/React).
- Erros: nunca expor stack trace ou erro interno ao usuário.
- Logs/auditoria: registrar eventos de segurança e ações sensíveis (login
  sucesso/falha, mudanças de privilégios, acesso a dado sensível) com
  **usuário (`sub`) e IP**; não logar confidencial/senha em texto claro.
- Upload: validar o **tipo real** do arquivo (não só a extensão) e limitar
  tamanho.
- Sessão: controlada no servidor; logout invalida a sessão no servidor
  (PO-SI-0016, 11.1.9) e no SSO (4.4). Expiração, duração máxima, "Lembrar-me"
  e ações críticas: seção 4.9.
- Certificados (`.pfx`, `.pem`, `.crt`, `.enc`) fora de diretórios públicos.

### 4.2 Variáveis de ambiente e segredos

- `.env` nunca commitado (consta no `.gitignore`).
- `.env.example` obrigatório e versionado (valores fictícios/didáticos/vazios).
- Nenhum segredo hardcoded; remover chaves geradas incorretamente por IA.
- Carregar via `python-dotenv` (Flask) ou `process.env` (Node).
- Nenhum segredo real em README, comentário ou mensagem de commit.
- Dependências sugeridas por IA: confirmar existência, autoria e reputação;
  proibido pacote obsoleto, descontinuado ou sem manutenção; verificação de
  CVEs (`npm audit`/`pip-audit`) é da `/supplog-seguranca`.
- Sem links externos desconhecidos, rastreadores, scripts de terceiros ou
  badges hospedados fora da empresa no código e na documentação (assets vêm
  do brand ou ficam no projeto). Protocolos inseguros (FTP, Telnet, SMTP sem
  TLS): Não conforme.

### 4.3 Autenticação e controle de acessos

- Contas nominais por usuário (vêm do Login Único) — proibidas contas
  genéricas/compartilhadas e qualquer usuário "coringa" no app que contorne o
  SSO.
- RBAC (grupos/perfis) quando houver dados pessoais, sensíveis ou confidenciais
  ou papéis distintos — no banco do app, chaveado pelo claim `sub` (nunca
  e-mail). O SSO decide quem entra; o app decide o que cada um faz.
- Conexão com banco sob privilégio mínimo — proibido admin/root.

### 4.4 Autenticação — Login Único (SSO)

Toda aplicação nova com login usa o **Login Único** da Supporte (OpenID Connect
em `https://supplog.com`), desde a homologação. Trilha oficial:
[Login Único](https://docs.supplog.com/vibe-coding/login-unico/o-que-e-o-login-unico).
O app **não tem tela de login própria, não guarda senha e não gerencia
usuários**. Automação sem tela e estático público: Não se aplica.

- **Cadastro** (feito pelo responsável em supplog.com → Minhas aplicações):
  `client_id`; tipo confidencial (com back-end); "Quem pode entrar"
  (internos/externos/ambos); campo "alto risco" conforme a classificação
  (4.9); Redirect URIs byte a byte —
  `<SSO_APP_URL>/entrar/callback` e `<SSO_APP_URL>/` por ambiente (`https` fora
  de localhost). Verificar que o README registra `client_id`, modo e URIs
  (**nunca** o secret).
- **Configuração:** issuer `https://supplog.com`; endpoints obtidos do
  discovery `/.well-known/openid-configuration` (path de authorize/token/jwks
  hardcoded é Não conforme); scopes `openid profile email`; Authorization Code + **PKCE S256**;
  `client_secret_basic`. Variáveis `SSO_ISSUER`, `SSO_CLIENT_ID`,
  `SSO_CLIENT_SECRET`, `SSO_APP_URL` (+ chave de sessão) no `.env`, chaves sem
  valor no `.env.example`; configuração validada no boot.
- **Biblioteca OIDC** da stack (Flask: Authlib; Node/Nitro: `openid-client` ou
  porte da referência `supportelogistica/docs` + `jose`). Protocolo, JWT ou
  criptografia implementados à mão: Não conforme.
- **Rotas:** `/entrar` (gera `state`, `nonce`, PKCE em cookie cifrado httpOnly
  de vida curta; `?destino=` saneado — só caminho relativo, sem `//`),
  `/entrar/callback` (confere `state`; troca `code` com `code_verifier`; valida
  `id_token` via JWKS: assinatura, `iss`, `aud` = client_id, `exp`, `nonce`),
  `/entrar/sair` (limpa sessão local **e** redireciona ao
  `end_session_endpoint` com `id_token_hint` + `post_logout_redirect_uri`).
- **Modo:** bloqueio total (middleware no servidor protege tudo; HTML sem sessão
  → `/entrar`; API/asset sem sessão → 401) **ou** botão oficial "Entrar com
  Supplog SSO" (texto fixo, símbolo PP de `supplog.com/brand/pp-laranja.svg` /
  `pp-branco.svg`, cor branco/laranja/chumbo) apontando para `/entrar`, quando
  há área pública.
- **Sessão:** cookie `httpOnly`, `SameSite=Lax`, `Secure` em produção, conteúdo
  cifrado ou server-side; tokens nunca expostos ao front. Access token de 10 min
  renovado com refresh **rotativo** (guardar sempre o último); `invalid_grant`
  → limpa sessão e volta a `/entrar` sem erro na tela; renovações concorrentes
  serializadas. Renovar token não conta como uso (4.9).
- **Reautenticação:** `prompt=login` na autorização força nova confirmação
  de identidade; o `id_token` traz o claim `auth_time`, conferido antes de
  ação crítica (4.9).
- **Identidade:** `sub` como chave do usuário (tabela `USUARIO.SsoSub` única;
  e-mail como chave ou coluna de senha: Não conforme). `tipo == INTERNO` validado no
  servidor quando só internos entram (403 caso contrário).
- **API consumida com access token do SSO:** validar localmente via JWKS
  (`iss`, `aud`, `exp`).
- **Proxy:** app se enxerga como `https` em produção (`X-Forwarded-Proto` /
  `X-Forwarded-Host`).
- **Auditoria:** login/logout/falhas registrados com `sub`; nunca tokens ou
  secret em log.

### 4.4.1 Login próprio (exceção)

Login com senha no próprio app **não é permitido** em aplicação nova. Só como
exceção aprovada pela Segurança da Informação (PO-SI-0016, 11.2.1), **registrada no
`PLANEJAMENTO.md`/README** — sem esse registro, login próprio é Não conforme na 4.4.
Quando autorizado, auditar:

- Senha nunca em texto puro — hash **bcrypt** ou **argon2**.
- Mínimo **14 caracteres** com maiúsculas, minúsculas, números **e** especiais.
- Rejeitar dicionário, sequências óbvias, dados do usuário e termos da org
  (ex.: `Supporte`).
- Histórico: impedir reuso das **últimas 5** senhas; checagem contra listas de
  vazamento quando viável.
- Rotação: privilégios **elevados** → máx. **90 dias**; privilégios **padrão** →
  sem expiração fixa, com checagem periódica de vazamento (mín. mensal).
- Bloqueio ≥ **15 minutos** após **5** tentativas inválidas consecutivas.
- Mensagens de login genéricas; recuperação não revela se a conta existe.
- Recuperação só via link com token de uso único e expiração 15–30 min — proibido
  enviar senha em texto claro por e-mail/SMS.
- Logout conforme 4.1; sessão e classificação de risco conforme 4.9.
  "Lembrar-me" só existe aqui (aplicação sem SSO) e é proibido em alto risco.

### 4.5 Classificação e proteção de dados

- Todo dado tratado classificado no PLANEJAMENTO/README: pessoal, pessoal
  sensível (saúde, biometria, religião, política, criança/adolescente) ou
  confidencial não pessoal. Sem classificação com dado pessoal presente:
  Parcial. Dado pessoal → necessidade de DPO/ROPA registrada; RIPD indicado
  quando dois ou mais critérios (sensível; 1.000 titulares/12 meses ou uso
  recorrente; decisão automatizada/perfilamento/monitoramento; terceiro
  externo). A análise de enquadramento é da `/supplog-seguranca`; aqui
  verifica-se só o registro.
- Criptografia adequada em trânsito e em repouso para dados confidenciais/sensíveis.
- Massas reais de produção em dev/homolog só com anonimização/mascaramento.

### 4.6 Dados pessoais — higiene LGPD

Higiene **técnica** (não é parecer jurídico):

1. **Inventário:** todo dado pessoal listado no `PLANEJAMENTO.md`/`README.md`
   (qual, origem, finalidade).
2. **Exige back-end:** proibido dado pessoal em aplicação estática; front recebe
   só o necessário para exibição.
3. **Acesso restrito:** dado pessoal exige login — obrigatório em produção,
   recomendado em homologação; RBAC (4.3) quando sensível/confidencial.
4. **Seed 100% fictício:** proibido dado pessoal real em seed (alinhar a 4.5).
5. **Nunca em URL:** dado pessoal não trafega em query string/parâmetros.
6. **Logs:** não registrar dado pessoal em texto puro.
7. **Minimização:** só coletar/armazenar o que os fluxos documentados justificam.
8. **Fonte:** dado pessoal da empresa só via **DW** (única fonte permitida).
9. **Retenção e descarte (PO-SI-0006):** prazo de retenção e forma de
   descarte/anonimização documentados por tipo de dado pessoal; aplicação
   permite eliminar ou anonimizar a pedido do titular (PO-SI-0004).

### 4.7 Aplicações de uso externo

Além de 4.1–4.6, quando o app é externo:

- MFA/2FA para acesso humano — coberto pelo Login Único (4.4); MFA próprio no
  app é Não conforme; "Quem pode entrar" do cadastro inclui externos. M2M via OAuth client
  credentials, mTLS ou API keys rotacionáveis.
- HTTPS TLS 1.2+ (HTTP claro proibido).
- Rate limiting e proteção a credential stuffing.
- Headers CSP, HSTS, X-Frame-Options; CSRF com tokens.
- Certificados de AC confiável (sem autoassinado em prod).
- Sem painéis admin/debug públicos; só portas necessárias.
- Herda (PO-SI-0016, 11.3.8) contas nominais e privilégio mínimo no DB (4.3),
  Login Único com `tipo` validado no servidor (4.4) e sessão, ações críticas
  e classificação de risco (4.9).

### 4.8 Governança do desenvolvimento seguro

Termo de Ciência e Responsabilidade (FO-SI-0025) assinado antes do
desenvolvimento — status registrado no PLANEJAMENTO/README (ausente: Parcial;
Não verificável no código). Hospedagem e teste só na máquina local e nos
ambientes do TI: arquivo de deploy para Vercel, Netlify, Render, Supabase,
GitHub Pages ou similar no projeto é Não conforme. Código só no repositório
oficial. Autoanálise de segurança: `RELATORIO-SEGURANCA.md` presente
(ausente: Parcial). Deploy vedado com vulnerabilidade Alta/Crítica.

### 4.9 Sessão, ações críticas e classificação de risco

Tradução dos itens 11.2 e 11.4 da PO-SI-0016. Vale para toda aplicação com
login; as externas herdam os mesmos controles (11.3.8). Sem login: Não se
aplica.

**Classificação de risco (11.4).** Alto risco = atende a **pelo menos um**
critério do 11.4.2: (1) dados financeiros — pagamentos, faturamento,
cobrança, contas bancárias, valores de fretes e contratos; (2) dados de RH ou
departamento pessoal — folha, avaliações, dados funcionais, documentos de
colaboradores; (3) dados pessoais sensíveis (LGPD) ou dados pessoais de
clientes, parceiros ou colaboradores além da identificação do próprio usuário
logado; (4) informações classificadas como confidenciais; (5) acesso
administrativo — gestão de usuários e permissões, configuração de sistemas ou
de infraestrutura. **Na dúvida, alto risco.** Registrada no
`PLANEJAMENTO.md`/README e no campo "alto risco" do cadastro no SSO. Sem
registro, audite os tempos pela classificação que os dados e funções do app
indicam e aponte a falta.

**Tempos (tabela do 11.2.4)** — limites máximos; acima deles é Não conforme:

| Controle                                        | Aplicação comum              | Alto risco                                         |
| ----------------------------------------------- | ---------------------------- | -------------------------------------------------- |
| Expiração sem uso                               | 30 minutos                   | 5 minutos                                          |
| Duração máxima, contada do login                | 12 horas                     | 8 horas                                            |
| Aviso de expiração                              | recomendado, 2 minutos antes | **obrigatório**, 2 minutos antes                   |
| "Lembrar-me"                                    | não implementar              | **proibido**                                       |
| Confirmação de identidade no login              | pelo Login Único             | o SSO pede a confirmação à Microsoft em todo login |
| Confirmação de identidade antes de ação crítica | no máximo 5 minutos antes    | no máximo 5 minutos antes                          |

**Regras da sessão:**

1. Login pelo SSO corporativo (11.2.1); login próprio só com exceção
   aprovada pela SI (4.4.1).
2. Sessão controlada **no servidor** (11.2.3): ele guarda login e último uso
   e decide a expiração a cada requisição. Contador só no navegador não vale
   — o JavaScript serve apenas para mostrar o aviso. Logout invalida a
   sessão no servidor (11.1.9) e no SSO.
3. Uso é ação do usuário que gera requisição ao servidor (11.2.5). Polling,
   atualização automática de painel, verificação de sessão e renovação de
   token **não** reiniciam a contagem.
4. A duração máxima conta do login e não é reiniciada pelo uso (11.2.6).
5. Aviso 2 minutos antes, com o tempo restante vindo de rota que não renova
   a sessão.
6. Ao expirar (11.2.7): encerrar a sessão no servidor e descartar os tokens;
   redirecionar ao SSO preservando a página de retorno (API: `401`); **não
   executar** a ação enviada depois da expiração.
7. "Lembrar-me" (12.6): não implementar; proibido em alto risco. Só faz
   sentido em aplicação sem SSO (exceção 4.4.1).

**Ações críticas (11.2.8 e 11.2.9):** aprovação, transação financeira,
alteração salarial ou de pagamento, exportação em massa de dados pessoais ou
confidenciais, gestão de usuários e permissões. Antes de executar, o servidor
confere a última confirmação de identidade; com mais de 5 minutos, manda a
pessoa ao SSO com `prompt=login` e, no retorno, confere que o `auth_time` do
`id_token` é posterior ao pedido. Sem essa conferência, a ação não pode ser
executada — confirmação só na tela não conta.

**Controles extras do alto risco (11.4.8):** trilha de auditoria (quem, o
quê, quando, IP), criptografia em trânsito e em repouso, revisão semestral de
acessos (responsável registrado; app permite listar usuários e perfis) e
análise da Segurança da Informação.

**Não conforme, sempre:** timeout só no front-end; polling renovando a
sessão; tempos acima da tabela; ação crítica sem conferência do `auth_time`;
"Lembrar-me" em aplicação de alto risco.

### 5.1–5.4 Ambiente (o que a auditoria estática cobre)

- **5.1 Banco:** **PostgreSQL nas duas fases.** Homologação: o banco já existe
  no servidor, a aplicação cria nele as próprias tabelas pelos scripts e a
  máquina local usa esse mesmo banco (usuário individual, rede da empresa).
  Produção: criado pelo TI só após aprovação, a partir de
  `scripts_criacao.sql`. No código: conexão só via `DATABASE_URL` (chave no
  `.env.example`), driver `psycopg`/`pg`; qualquer resquício de SQLite
  (arquivo `.db`, `sqlite3`, `better-sqlite3`, `PRAGMA`) é Não conforme —
  correção: "migre o banco para o PostgreSQL de homologação".
- **5.3 Variáveis:** `.env` fora do repositório com `DATABASE_URL` e `SSO_*`;
  `.env.example` versionado com as chaves e valores fictícios.
- **5.2 Seed:** existe e roda em homologação; **não pode continuar existindo no
  projeto em produção** (sinalizar como pendência de handoff, não como erro em
  homologação).
- **5.4 Autenticação:** Login Único integrado **desde a homologação** (o
  cadastro aceita `localhost`); produção exige aplicação aprovada no SSO com
  Redirect URIs de produção no subdomínio
  (`https://<subdominio>.<dominio>/...`, domínio do escopo — 5.6) cadastradas
  byte a byte. Aprovação
  e URIs de produção são Não verificável no código — registrar como pendência
  de handoff, indicando que o usuário confira em "Minhas aplicações".
- **5.6 Chamado de avaliação e subdomínio:** a entrega é por chamado no
  SuppHub (serviço Avaliação de Desenvolvimento de IA, Tipo Solicitação Novo
  sistema, `.zip` anexado) e exige o **subdomínio desejado** (minúsculas,
  sem acento, hífen, igual ao `client_id`) com o domínio definido pelo escopo: app **interno** →
  `nome-da-aplicacao.supportelogistica.com.br`; app **externo** (4.7) →
  `nome-da-aplicacao.supplog.com`. O README registra o subdomínio em
  "Endereço em produção"; ausente em app com tela ou API: Parcial — pendência
  de handoff; domínio incoerente com o escopo do PLANEJAMENTO (interno em
  `supplog.com` ou externo em `supportelogistica.com.br`): Parcial.
