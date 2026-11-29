# **Businexp**: Business Experience

> Plataforma de simulação empresarial gamificada para o ensino de gestão
> - **[businexp.onrender.com](https://businexp.onrender.com/)**

Este repositório contém a plataforma funcional, sua documentação de produto e os
motores auditáveis dos modos **Turma** e **Mundo Livre**. A versão atual é a **RC5**, uma
**release candidate para piloto institucional**: possui experiência completa de
aluno e professor, implantação reproduzível, testes automatizados e ferramentas
de demonstração, mas ainda exige validação de carga e operação em infraestrutura
gerenciada antes de uma abertura nacional.

## Rodar

Requer apenas Node 20+. Sem dependências obrigatórias e sem build step — o
driver de PostgreSQL é opcional e só entra se você usar banco.

```bash
npm start        # plataforma completa em http://localhost:4173
                 #   apresentação:       /   (leva a todas as áreas)
                 #   conta:              /conta.html
                 #   aluno e treino:     /simulacao.html
                 #   instrutor:          /instrutor.html
                 #   Mundo Livre:        /mundo.html
                 #   observatório:       /mundo-observatorio.html
                 #   moderação do mundo: /mundo-moderacao.html
npm test         # suíte completa: motores, APIs, LTI, persistência, cidade e Mundo Livre
npm run sim      # roda uma simulação completa no terminal (calibragem)
npm run custo-llm  # mede o custo computacional do coach com LLM
npm run demo:cliente     # prepara um ecossistema fictício rico em .dados-demo
npm run validar:cliente  # smoke test institucional da distribuição
npm run auditar:ui       # consistência tipográfica, espaçamento, tokens e acessibilidade estática
```


### Consistência visual e release RC5

As superfícies de aluno, instrutor, Mundo Livre, observatório e moderação usam
a mesma fundação tipográfica e de espaçamento. A camada
`web/ui-consistency.css` reconcilia componentes legados com o sistema canônico,
e `npm run auditar:ui` impede o retorno de pesos fora da escala, tokens ausentes,
estilos estruturais inline e controles sem nome acessível. A auditoria visual completa está em
[docs/29-auditoria-uiux-final-rc4.md](./docs/29-auditoria-uiux-final-rc4.md), e a
checagem final de distribuição, cache e funcionamento offline está em
[docs/30-checagem-final-rc5.md](./docs/30-checagem-final-rc5.md).

### Demonstração com a turma na mesma rede

`npm start` já escuta na rede local e o banner de inicialização lista os
endereços que os alunos digitam no celular, além de um **PIN de instrutor**
sorteado a cada boot — sem ele qualquer aluno na sala entraria como professor e
fecharia rodadas. O roteiro completo, com o que fazer quando o Wi-Fi da
instituição isola os clientes, está em
[docs/12-demonstracao-local.md](./docs/12-demonstracao-local.md).

### Demonstração institucional pronta

Para apresentar a plataforma sem começar com um mundo vazio:

```bash
npm run demo:cliente
BUSINEXP_DADOS=.dados-demo BUSINEXP_LOGIN_DEV=1 npm start
```

O cenário demonstrativo cria empresas em quatro setores, histórico de ciclos,
portfólios, equipes, metas auditáveis e presença territorial. Ele nunca escreve
no diretório padrão de produção.

Para uma implantação local reproduzível com PostgreSQL:

```bash
docker compose up --build
```

Use `.env.example` como inventário das variáveis e substitua todos os segredos
antes de uma instalação institucional.

Para o beta fechado pela internet, não use o `compose.yaml` de demonstração.
Siga [docs/34-beta-contas-seguranca.md](./docs/34-beta-contas-seguranca.md) e o
`compose.beta.yaml`, que prende a porta em `127.0.0.1`, desliga os atalhos
administrativos e roda a aplicação em container sem acesso ao diretório pessoal.

### Sala de Conselho e evidência de aprendizagem

A estratégia do Mundo Livre agora possui projeção operacional e cinco cenários
de estresse. A prévia não promete participação nem tenta adivinhar concorrentes:
ela mostra capacidade executável, custo estimado, ponto de equilíbrio, necessidade
de vendas para preservar caixa e fragilidade diante de demanda, custos, juros e
insumos.

Equipes também registram metas antes do fechamento, recebem evidências do motor e
produzem uma reflexão posterior. O professor acompanha volume de metas e reflexões
no observatório, sem transformar essas atividades em dinheiro ou vantagem no jogo.

### Com PostgreSQL

O padrão é um repositório em arquivo, que roda em **um processo só**. Para
produção — ou qualquer cenário com mais de uma instância — use PostgreSQL:

```bash
npm install pg                                    # dependência opcional
export BUSINEXP_DATABASE_URL=postgresql://...
npm run db:migrar                                 # cria o esquema
npm start
```

Para rodar os testes contra um banco real (liga a bateria de contrato dos três
backends e o teste de multiprocesso):

```bash
BUSINEXP_TEST_DATABASE_URL=postgresql://... node --test   # inclui a bateria de banco e multiprocesso
```

Sem essa variável, os testes de banco são **pulados explicitamente** e a suíte
avisa — não passam despercebidos como se tivessem rodado.

Sem LMS, alunos e professores podem criar uma conta local simples com
`@usuário`, nome de exibição e senha. A identidade estável recupera turmas,
Mundo Livre e o treino individual depois de um novo login. O treino continua
funcionando sem servidor; nesse caso, fica apenas em `localStorage`. O antigo
login de desenvolvimento permanece somente para testes em HTTP e deve ficar
desligado no beta exposto.

O Mundo Livre RC5 também possui uma camada social e institucional: empresas
disputam um estoque regional finito de talentos, administram política de
pessoas e segurança, pesquisam consumidores, respondem a eventos sociais,
contratam seguros, formam organizações e participam de desafios de extensão
publicados por professores.

Configuração do Mundo Livre:

```bash
export BUSINEXP_MUNDO_ID=brasil-1
export BUSINEXP_MUNDO_CICLO_MINUTOS=720
export BUSINEXP_MUNDO_CICLOS_TEMPORADA=60
export BUSINEXP_MUNDO_AGENDADOR=1
```

Opções da simulação por terminal:

```bash
npm run sim -- --estrategia=custo     # custo | premium | equilibrada
npm run sim -- --seed=turma-b --detalhe
```

## O que está implementado

**Hipóteses individuais da Turma:** antes do envio das decisões da equipe, cada
aluno pode registrar uma hipótese, sua justificativa e confiança. As revisões
ficam preservadas para consulta do autor e dos instrutores da turma, inclusive
após o fechamento. O registro é opcional e não altera a nota. Veja o
[guia de uso e integridade](./docs/33-hipoteses-individuais.md).

| Área                                   | Detalhe                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Modelo econômico**             | Demanda disputada por atratividade (preço, qualidade, marca e, nos casos que a ligam, atendimento ao canal), curva de aprendizado, prêmio de qualidade, melhorias operacionais, restrições de capacidade e mão de obra, estoque a custo médio ponderado                                                                                                                                                                                                                                         |
| **Contabilidade**                 | DRE, balanço patrimonial e fluxo de caixa por rodada. O balanço fecha por identidade algébrica, verificada em teste para todas as rodadas e equipes                                                                                                                                                                                                                                                                         |
| **Finanças**                     | Juros, imposto sobre lucro positivo, capex com lead time de uma rodada, dividendos e socorro automático de caixa com encargo                                                                                                                                                                                                                                                                                                  |
| **Mercado**                       | Seis eventos macro sorteados por semente (recessão, câmbio, regulação, logística…)                                                                                                                                                                                                                                                                                                                                       |
| **Concorrentes**                  | Três arquétipos controlados pela plataforma: liderança em custo, diferenciação premium, equilibrada                                                                                                                                                                                                                                                                                                                       |
| **Gamificação**                 | XP com piso por rodada, níveis progressivos, 10 conquistas ligadas a competências                                                                                                                                                                                                                                                                                                                                            |
| **Coach**                         | Debriefing por regras: diagnóstico da causa mecânica + pergunta reflexiva (nunca a resposta)                                                                                                                                                                                                                                                                                                                                 |
| **Placar**                        | Ranking multicritério: valor ao acionista, participação, rentabilidade, intangíveis, penalidade por socorro de caixa                                                                                                                                                                                                                                                                                                       |
| **Aplicação web**                | 5 telas, incluindo distrito top-down com interiores, missões, mundo reativo e presença multiplayer, mobile-first, tema claro/escuro, alternativa acessível ao Canvas e gráficos SVG sem biblioteca                                                                                                                                                                                                                                                                                                                               |
| **Cidade jogável**               | Distrito top-down com operações, NPCs, trânsito, interiores e multiplayer. Campanhas de quatro capítulos, revelação de resultados, 20 provas de maestria, contratos, previsão rival, sala de conselho, diretor de ritmo, trilha adaptativa, rotas A*, transporte e pulso econômico transformam exploração em decisões explícitas — sem bônus econômicos ocultos |
| **Modo Mundo Livre**             | Economia persistente 24/7 separada das turmas: ciclos e temporadas, território procedural expansível, rede física, cadeias e logística, mercado B2B, talentos regionais finitos, política de pessoas, consumidores, eventos sociais, seguros, organizações, desafios docentes, recuperação, legado, distrito compartilhado e moderação. Ver [docs/20](./docs/20-modo-mundo-livre.md), [docs/21](./docs/21-mundo-territorial-cadeias-instituicoes.md) e [docs/23](./docs/23-sociedade-trabalho-instituicoes.md) |
| **Contexto para o aluno**         | Dossiê do caso (que empresa, que produto, contra quem), situação da rodada anterior com o movimento dos rivais, orientação dispensável na primeira rodada e glossário dos termos (CPV, EBITDA, capex, elasticidade)                                                                                                                                                                                                     |
| **Consequência ao vivo**         | Cada controle mostra o que a decisão causa antes de fechar a rodada — margem, marca, qualidade, capacidade, caixa e juros — calculado por`engine/projecao.js`. Participação de mercado continua **não** projetada: depende dos rivais, e prevê-la mataria a incerteza que a simulação ensina                                                                                                                  |
| **Sistema de design**             | Sistema próprio (`design-system/businexp/MASTER.md`): neutros quentes, ação primária em tinta, marca ameixa usada com parcimônia, tipografia Geist (interface) com Libertinus serifada nos títulos de tela, auto-hospedadas; 73 ícones Lucide; trilho lateral recolhível, tokens de cor/espaço/tipo/raio/sombra/z-index. Temas claro e escuro projetados à parte; contraste auditado em navegador, sem violações |
| **SSO / LTI 1.3**                 | Launch OIDC com validação completa de`id_token` (RS256 via JWKS, `nonce`/`state` de uso único, claims LTI), papéis do LMS, turma provisionada pelo contexto e **notas devolvidas ao boletim via AGS**                                                                                                                                                                                                          |
| **Contas locais do beta**          | Cadastro simples de aluno ou professor com `@usuário`, nome e senha protegida por `scrypt`; cookie assinado por 24 h, login com identidade estável, quotas defensivas e treino individual sincronizado e isolado por conta                                                                                                                                                                                    |
| **Camada de turma**               | Curso multiusuário: equipes, membros, rodadas abertas e fechadas pelo instrutor (ou sozinhas, num prazo que ele define — útil para turmas com uma aula por semana), decisões pendentes, log de atividade, CSV. Entrada por código ou link direto (`/entrar/CODIGO`), com matrícula opcional por turma                                                                                                                                                                                                       |
| **Decisão em equipe**            | Rascunho compartilhado: todos os integrantes editam o mesmo formulário, veem quem alterou cada campo e qualquer um confirma o envio da rodada — a equipe inteira vê quem confirmou. Rascunho e envio são passos separados, para mexer num controle não fechar a rodada sem querer                                                                                                                                         |
| **Formação de equipes**         | O professor decide se os alunos escolhem a própria equipe ou se só ele distribui, e pode fechar a escolha no meio da aula. Limite opcional por equipe. Com a turma em andamento o aluno ainda entra numa equipe, mas não troca sozinho — trocar abandonaria decisões que contam para a nota do grupo                                                                                                                      |
| **Lista de participantes (NRPS)** | Turma sincronizada direto do LMS antes da aula começar, com conciliação de quem entra e sai — o professor monta as equipes sem depender de cada aluno abrir a atividade                                                                                                                                                                                                                                                    |
| **Persistência**                 | Três backends sobre o mesmo contrato (memória, arquivo, PostgreSQL), com a mesma bateria de testes rodando contra os três. Em PostgreSQL a atomicidade é do banco:`SELECT ... FOR UPDATE` e `DELETE ... RETURNING`                                                                                                                                                                                                     |
| **Presença multiplayer**         | Avatares por turma, interpolação, emotes e prontidão; estado efêmero com TTL e identidade derivada da sessão. BroadcastChannel cobre treino local; Redis é a evolução para múltiplas instâncias |
| **Painel do instrutor**           | Tela inicial com os prazos a vencer de todas as turmas e as decisões já salvas por equipe; configuração do cenário, composição e distribuição de equipes, seleção de universo, cronograma, materiais, submissões ao vivo, ranking, trajetória comparada, notas, log, arquivamento de turmas encerradas e exclusão pelo criador                                                                                                                                                                                                                                         |
| **Gestão de casos**              | **Quatro casos oficiais** — eletrônicos de consumo, brinquedos de madeira, embalagens para o agronegócio e energia solar residencial — mais os personalizados, reutilizáveis entre turmas: narrativa estruturada + calibragem pela mesma lista fechada de parâmetros. Personalizado é privado a quem criou. Ver[docs/14](./docs/14-gestao-de-casos.md)                                                                                                                                                                                                     |
| **Alavancas por caso**           | O caso declara quais decisões existem nele (`scenario.alavancas`), então casos diferentes são jogos diferentes e não os mesmos oito controles com outros números. Além das oito fixas: **atendimento ao canal** (estoque que decide espaço na prateleira) e **melhorias operacionais** (derruba o custo unitário, invisível ao cliente). Cada caso recompensa uma estratégia distinta — diferenciação nos brinquedos, custo nas embalagens, capacidade no solar |
| **Rodadas de prática**           | 0 a 3 rodadas de treino antes das valendo. Ao fim delas o estado das empresas volta ao ponto de partida — caixa, marca, dívida, nada atravessa — e o histórico do treino fica guardado para o debriefing                                                                                                                                                                                                                     |
| **Cronograma**                    | Prazo por rodada gerado de uma data inicial e um intervalo em dias, editável rodada a rodada depois. Cada abertura de rodada puxa dali o seu prazo, e o fechamento automático que já existia deixa de exigir que o professor remarque toda semana                                                                                                                                                                            |
| **Universos**                     | Mercados paralelos dentro da mesma turma, cada um uma simulação independente com semente, eventos macro e ranking próprios. O teto de 12 equipes passa a ser por universo. Todos avançam de rodada juntos, e a nota é normalizada dentro de cada mercado — comparar pontos entre simulações diferentes não significaria nada                                                                                                 |
| **Materiais**                     | Descrição do caso, manual e guia de aula distribuídos pela turma: arquivo (até ~6 MB, em coleção própria para não inflar o documento do curso) ou link, opcionalmente restritos a uma rodada ou só aos docentes                                                                                                                                                                                                              |

## O que ainda não existe

- **Operação pública do Mundo Livre** — o piloto está implementado, mas uma
  abertura nacional 24/7 ainda exige IdP/cadastro verificado, PostgreSQL
  gerenciado, Redis/pub-sub para presença, observabilidade, backup, teste de
  carga e equipe de moderação. Ver [docs/20](./docs/20-modo-mundo-livre.md).
- **Deep Linking** — o professor escolher o caso e calibrar o cenário de
  dentro do LMS ao criar a atividade (hoje isso só acontece dentro do
  Businexp).
- **Coach com LLM** — o prompt, o orçamento de tokens e os guardrails estão
  prontos e medidos (`engine/coach-llm.js`, `npm run custo-llm`); falta o
  cliente de inferência e o botão "explicar melhor". Ver
  [docs/13](./docs/13-custo-do-coach-llm.md).
- **Fórum e mensageria** — não existe canal de comunicação dentro do produto,
  nem por equipe nem por turma. É uma lacuna real frente ao concorrente, e a
  turma hoje conversa fora da plataforma.
- **Provas e avaliação por pares** — a nota combina ranking e participação
  medida por acesso; não há quiz conceitual nem avaliação entre colegas.
- **Rejogar uma rodada fechada** — o motor é determinístico e o estado anterior
  está no histórico, então é viável; falta decidir o que acontece com as notas
  já enviadas ao LMS.
- **Armazenamento de objetos para materiais** — arquivo didático vai em base64
  num documento, com teto de ~6 MB. Cobre descrição de caso, manual e
  apresentação; vídeo precisa entrar como link. Ver
  [docs/31](./docs/31-operacao-de-turma.md).
- **Operação** — observabilidade (métricas, log estruturado, alerta), backup e
  cifragem em repouso ainda são pendências antes de um piloto real. A política
  de retenção de dados de aluno passou a existir: anonimização a pedido e por
  prazo, descrita em [docs/15](./docs/15-lgpd-e-retencao.md).

### Fora de escopo, por decisão

- **Multi-idioma** — interface fixa em pt-BR. O mercado-alvo é o Brasil, e o
  custo não é só traduzir strings: DRE e balanço estão no formato brasileiro. O
  motor não tem texto acoplado, então a porta segue aberta sem custo. Ver
  [docs/07](./docs/07-roadmap.md#multi-idioma-fora-de-escopo-por-decisão-de-mercado).
- **SAML** — deliberadamente **não** implementado à mão: verificar XML-DSig é uma
  fonte clássica de bypass de autenticação. Se um cliente exigir, delegue a um
  provedor estabelecido. Ver [docs/11](./docs/11-sso-lti.md).
- **Papel institucional ("master")** — hoje cada instrutor só enxerga as
  próprias turmas; não existe visão entre professores. Adiado até haver um
  caso real de mais de um professor na mesma instituição, porque quem vai
  usar esse papel muda o desenho de permissão. Ver
  [docs/07](./docs/07-roadmap.md#papel-institucional-master-adiado-por-falta-de-caso-real).

Ver [docs/07-roadmap.md](./docs/07-roadmap.md) para o quadro completo.

## Estrutura

```
engine/     motor de simulação (sem dependências, sem DOM)
  model.js        cenário e parâmetros calibráveis
  engine.js       resolução da rodada
  projecao.js     consequência de uma decisão antes de fechar a rodada
  financials.js   DRE, balanço, fluxo de caixa, indicadores
  scoring.js      pontuação e ranking
  gamification.js XP, níveis, conquistas
  coach.js        debriefing por regras
  coach-llm.js    prompt, orçamento de tokens e guardrails do coach com LLM
  bots.js         concorrentes controlados pela plataforma
  rng.js          aleatoriedade determinística por semente
  index.js        API pública (classe Simulacao)
  mundo-livre.js  economia persistente, temporadas, contratos e recuperação
  mundo-expansao.js território procedural, instalações, cadeias, remessas e instituições
server/     plataforma (sem dependências)
  index.js        servidor HTTP: estáticos + LTI + API
  api.js          rotas e autorização
  config.js       ambiente e chaves RSA da ferramenta
  store.js        contrato de persistência + backends memória e arquivo
  store-postgres.js  backend de produção (atomicidade do banco)
  domain/curso.js agregado Curso: equipes, membros, rodadas, notas
  domain/contas.js validação e normalização das identidades locais
  domain/casos.js casos oficiais e personalizados, reutilizáveis entre turmas
  domain/mundo-livre.js empresas, contratos, estratégia, moderação e ciclos
  domain/mundo-expansao.js exploração, rede física, mercado e observatório
  economia-brasil.js indicadores oficiais, cache e contingência macro
  auth/lti.js     LTI 1.3: iniciação OIDC e validação do launch
  auth/jwks.js    chaves da plataforma, com cache e rotação
  auth/ags.js     notas de volta no LMS
  auth/nrps.js    lista de participantes vinda do LMS
  auth/token.js   token de serviço (client_credentials) compartilhado
  auth/sessao.js  cookie assinado e valores de uso único
  auth/senha.js   hash e verificação de senha por scrypt
  auth/papeis.js  papéis LTI -> instrutor/aluno
  lib/            cripto (JWT/JWK/HMAC) e HTTP (roteador, cookies)
web/        interfaces (ESM puro)
  app.js          app do aluno: treino individual e modo turma
  autenticacao.js cadastro, login e retorno seguro à área de origem
  contexto.js     dossiê do caso, situação da rodada, consequências, glossário
  instrutor.js    painel do instrutor
  mundo.js         portal persistente e distrito compartilhado
  mundo-expansao-ui.js mapa procedural, cadeias, instalações e licitações
  mundo-observatorio.js painel institucional e laboratórios espelho
  mundo-moderacao.js fila institucional de integridade
  api-cliente.js  cliente da API
  icons.js        ícones Lucide vendorizados (contorno 24x24, sem emoji)
  shell.js        trilho de navegação, compartilhado pelos dois apps
  fontes/         Geist, Geist Mono e Libertinus em WOFF2 (OFL-1.1)
  charts.js       gráficos SVG com alternativa em tabela
  styles.css      tokens do sistema de design
design-system/  sistema de design (fonte de verdade das regras de UI)
tests/      suíte de testes (node:test), com plataforma LTI falsa em tests/ajuda
scripts/    servidor estático, calibragem de cenário e medição de custo do LLM
docs/       plano de produto, modelo de simulação e integração com LMS
```

O motor não conhece navegador, framework nem banco de dados: recebe estado e
decisões, devolve resultado. Trocar o frontend por React não toca a lógica
econômica.

## Documentação

Comece por [docs/README.md](./docs/README.md). Destaques:

- [Modelo de simulação](./docs/10-modelo-de-simulacao.md) — a matemática
  implementada, as simplificações assumidas e como recalibrar um cenário;
- [Visão de produto](./docs/04-visao-produto.md) — diferenciais, e por que o
  coach é baseado em regras antes de ser IA;
- [Análise da concorrência](./docs/02-analise-concorrencia.md) — o que é requisito
  de entrada e onde a concorrência é fraca;
- [UX e game design](./docs/06-ux-game-design.md) — o sistema de design, os
  desvios deliberados em relação à recomendação e a checklist de acessibilidade
  auditada;
- [SSO, LTI 1.3 e painel do instrutor](./docs/11-sso-lti.md) — como registrar a
  ferramenta no LMS, o que o launch valida, como as notas voltam ao boletim, e a
  checklist antes de produção;
- [Demonstração em rede local](./docs/12-demonstracao-local.md) — o roteiro para
  mostrar ao cliente com a turma jogando pelo Wi-Fi;
- [Custo do coach com LLM](./docs/13-custo-do-coach-llm.md) — os números medidos
  e por que o coach é sob demanda, não automático;
- [Gestão de casos](./docs/14-gestao-de-casos.md) — casos oficiais e
  personalizados, por que a calibragem reaproveita a lista fechada de
  parâmetros, e por que casos personalizados são privados a quem os criou.
- [Beta com contas e segurança](./docs/34-beta-contas-seguranca.md) — como
  publicar por ngrok com Docker isolado, quotas, coleta mínima, monitoramento,
  a cota do plano gratuito do ngrok (o que o polling consome) e encerramento do
  teste.

### Sistema de design

As regras de UI vêm de `design-system/businexp/MASTER.md` — escrito à mão e
versionado, implementado em `web/styles.css` e `web/icons.js`. Ele define
princípios, paleta dos dois temas, escala tipográfica, componentes, checklist
de pré-entrega e a lista de erros a evitar.

A versão anterior era gerada pela skill
[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) a
partir de um estilo de catálogo, e o resultado tinha os vícios de interface
sem direção de arte: azul como identidade, tema escuro azul-marinho por
inversão, cartão com sombra dentro de cartão, ícones desenhados "no idioma do
Lucide" sem serem Lucide, e uma tipografia que nunca carregava porque a fonte
era declarada só por nome. O inventário completo do que mudou está na seção
final do `MASTER.md`.

> **Nota sobre dados de mercado:** os números sobre concorrentes citados nos
> documentos vieram do briefing de pesquisa de origem e **não foram verificados**.
> Estão marcados como **[não verificado]** e precisam de confirmação na fonte primária antes de uso
> externo.
