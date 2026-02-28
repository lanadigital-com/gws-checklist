# Checklist de Validacao — Acordo Formal de Entrega

**Projeto:** GWS  
**Data:** 28/02/2026 
**Objetivo:** Validar todos os modulos, fluxos e regras de negocio antes do aceite formal de entrega.

---

## Como usar este documento

- Cada item possui um criterio de aceite objetivo.
- Status: `[ ]` pendente | `[x]` aprovado | `[!]` bloqueante / requer correcao.
- Preencher `Responsavel` (QA ou Cliente) e `Evidencia` (print, video, log).

---

## 1. Autenticacao e Controle de Acesso

### 1.1 Login

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 1.1.1 | Login com email e senha validos | Usuario autenticado e redirecionado para o dashboard correto de acordo com seu perfil (ADMIN, MANAGER, EMPLOYEE) | `[ ]` | |
| 1.1.2 | Login com credenciais invalidas | Mensagem de erro exibida, sem acesso concedido | `[ ]` | |
| 1.1.3 | Primeiro acesso — trocar senha | Usuario com `mustChangePassword=true` e redirecionado para tela de troca de senha obrigatoria antes de acessar o sistema | `[ ]` | |
| 1.1.4 | Token expirado / invalido | Ao tentar qualquer acao apos expirar o token, usuario e redirecionado para login automaticamente (logout via 401) | `[ ]` | |
| 1.1.5 | Acesso direto a rota protegida sem login | Redireciona para `/login` sem exibir conteudo protegido | `[ ]` | |

### 1.2 Registro

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 1.2.1 | Registro de novo usuario | Usuario criado com role EMPLOYEE por padrao e `mustChangePassword=true` | `[ ]` | |
| 1.2.2 | Registro com email ja existente | Mensagem de erro clara, sem duplicacao no banco | `[ ]` | |

### 1.3 Troca de Senha

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 1.3.1 | Troca de senha pelo proprio usuario | Senha atualizada com sucesso; novo login funciona com a nova senha | `[ ]` | |
| 1.3.2 | Troca de senha pelo ADMIN (outro usuario) | Admin consegue redefinir senha de qualquer usuario via `/admin` | `[ ]` | |

### 1.4 Controle de Acesso por Perfil (RBAC)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 1.4.1 | EMPLOYEE nao acessa rotas de MANAGER/ADMIN | Acesso a `/management/*` e `/admin/*` retorna erro ou redireciona | `[ ]` | |
| 1.4.2 | MANAGER nao acessa rotas exclusivas de ADMIN | Acesso a `/admin/projects`, `/admin/employees`, `/admin/managers` e bloqueado | `[ ]` | |
| 1.4.3 | ADMIN acessa todas as rotas | Sem restricoes de rota para o perfil ADMIN | `[ ]` | |

---

## 2. Dashboard

### 2.1 Dashboard do Funcionario (EMPLOYEE)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 2.1.1 | Resumo de horas do mes atual | Exibe horas alocadas, aprovadas e pendentes do funcionario logado no mes corrente | `[ ]` | |
| 2.1.2 | Dados exclusivos do proprio usuario | Funcionario nao visualiza dados de outros funcionarios | `[ ]` | |

### 2.2 Dashboard do Gestor (MANAGER)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 2.2.1 | Visao de equipe | Exibe dados agregados do time gerenciado pelo MANAGER logado | `[ ]` | |
| 2.2.2 | Alertas de aprovacoes pendentes | Indica quantidade de alocacoes aguardando aprovacao | `[ ]` | |

### 2.3 Dashboard do Administrador (ADMIN)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 2.3.1 | Visao geral do sistema | Exibe panorama consolidado de alocacoes, projetos e usuarios | `[ ]` | |

---

## 3. Modulo de Alocacoes

> Acessivel por: EMPLOYEE, MANAGER, ADMIN

### 3.1 Listagem de Alocacoes

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 3.1.1 | EMPLOYEE ve apenas suas proprias alocacoes | Lista filtrada pelo usuario logado; sem exposicao de dados de terceiros | `[ ]` | |
| 3.1.2 | MANAGER/ADMIN ve todas as alocacoes | Lista completa com filtros funcionais | `[ ]` | |
| 3.1.3 | Status exibido corretamente | Badge visual diferente para PENDING (pendente), APPROVED (aprovado) e REJECTED (rejeitado) | `[ ]` | |
| 3.1.4 | Paginacao funcional | Navegacao entre paginas sem perda de filtros | `[ ]` | |

### 3.2 Criacao de Alocacao

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 3.2.1 | Criar alocacao com horas dentro do saldo disponivel | Alocacao criada com tipo REGULAR e status APPROVED automaticamente | `[ ]` | |
| 3.2.2 | Criar alocacao com horas acima do saldo disponivel | Sistema divide automaticamente: parte REGULAR (APPROVED) + parte OVERTIME (PENDING para aprovacao) | `[ ]` | |
| 3.2.3 | Criar alocacao 100% como hora extra | Alocacao criada com tipo OVERTIME e status PENDING | `[ ]` | |
| 3.2.4 | Validacao de campos obrigatorios | Formulario nao submete sem projeto, data e horas preenchidos | `[ ]` | |
| 3.2.5 | Data invalida ou futura (se restrito) | Mensagem de erro clara exibida | `[ ]` | |

### 3.3 Exclusao de Alocacao

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 3.3.1 | Funcionario exclui propria alocacao PENDING | Alocacao removida com sucesso | `[ ]` | |
| 3.3.2 | Funcionario nao exclui alocacao APPROVED | Acao bloqueada ou indisponivel para alocacoes ja aprovadas | `[ ]` | |

---

## 4. Modulo de Aprovacoes

> Acessivel por: MANAGER, ADMIN

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 4.1 | Listar alocacoes pendentes de aprovacao | Exibe apenas alocacoes com status PENDING atribuidas ao gestor logado ou todos (ADMIN) | `[ ]` | |
| 4.2 | Aprovar alocacao individualmente | Status muda para APPROVED; atualizacao refletida em tempo real na lista | `[ ]` | |
| 4.3 | Rejeitar alocacao individualmente | Status muda para REJECTED; atualizacao refletida em tempo real | `[ ]` | |
| 4.4 | Aprovar multiplas alocacoes (batch) | Selecionar N alocacoes e aprovar todas de uma vez com resultado correto | `[ ]` | |
| 4.5 | EMPLOYEE nao acessa tela de aprovacoes | Rota `/management/approvals` bloqueada para perfil EMPLOYEE | `[ ]` | |

---

## 5. Modulo de Relatorios

> Acessivel por: MANAGER, ADMIN

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 5.1 | Gerar relatorio de alocacoes | Dados corretos exibidos com filtros por periodo, projeto e funcionario | `[ ]` | |
| 5.2 | Exportar relatorio (CSV/XLSX) | Arquivo gerado com dados correspondentes ao filtro aplicado; colunas corretas | `[ ]` | |
| 5.3 | Relatorio vazio exibe estado adequado | Mensagem ou estado visual indicando ausencia de dados (sem tela em branco) | `[ ]` | |

---

## 6. Modulo de Categorias (Senioridades)

> Acessivel por: MANAGER, ADMIN

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 6.1 | Listar categorias existentes | Todas as categorias cadastradas exibidas (ex: Junior, Pleno, Senior) | `[ ]` | |
| 6.2 | Criar nova categoria | Categoria criada com nome unico; aparece na listagem imediatamente | `[ ]` | |
| 6.3 | Editar categoria existente | Alteracoes salvas e refletidas em todos os lugares onde a categoria e usada | `[ ]` | |
| 6.4 | Validacao de nome duplicado | Sistema impede criacao de categoria com nome ja existente | `[ ]` | |
| 6.5 | EMPLOYEE nao acessa modulo de categorias | Rota `/management/categories` bloqueada para EMPLOYEE | `[ ]` | |

---

## 7. Modulo de Projetos

> Acessivel por: ADMIN (gestao) | Listagem: todos autenticados

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 7.1 | Listar projetos ativos | Todos os projetos com status ACTIVE exibidos para qualquer usuario autenticado | `[ ]` | |
| 7.2 | Criar projeto | Projeto criado com codigo unico, gestor responsavel e horas estimadas por categoria | `[ ]` | |
| 7.3 | Editar projeto | Alteracoes de nome, codigo, gestor e horas estimadas salvas corretamente | `[ ]` | |
| 7.4 | Desativar projeto | Projeto marcado como INACTIVE; nao aparece em novas alocacoes mas historico preservado | `[ ]` | |
| 7.5 | Importar projetos via CSV | Upload de arquivo CSV processa e cria/atualiza projetos corretamente; erros de formato exibidos | `[ ]` | |
| 7.6 | Codigo de projeto unico | Sistema impede cadastro de dois projetos com o mesmo codigo | `[ ]` | |
| 7.7 | Somente ADMIN gerencia projetos | Rotas de criacao, edicao e desativacao bloqueadas para MANAGER e EMPLOYEE | `[ ]` | |

---

## 8. Modulo de Funcionarios

> Acessivel por: ADMIN (gestao completa) | MANAGER (visualizacao)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 8.1 | Listar funcionarios | MANAGER e ADMIN visualizam lista de funcionarios; EMPLOYEE nao acessa | `[ ]` | |
| 8.2 | Ver detalhes de funcionario | Dados do funcionario exibidos incluindo categoria, gestor e status | `[ ]` | |
| 8.3 | Criar funcionario | ADMIN cria funcionario; usuario recebe `mustChangePassword=true` | `[ ]` | |
| 8.4 | Editar dados de funcionario | ADMIN edita nome, email, gestor responsavel e vinculo Tangerino | `[ ]` | |
| 8.5 | Atribuir categoria ao funcionario | ADMIN define categoria (senioridade) do funcionario via metadados | `[ ]` | |
| 8.6 | Redefinir senha de funcionario | ADMIN redefine senha e marca `mustChangePassword=true` | `[ ]` | |
| 8.7 | Dados do Tangerino integrados | Informacoes de ponto (registros, escala) vindas do Tangerino exibidas corretamente junto aos dados locais | `[ ]` | |

---

## 9. Modulo de Gestores

> Acessivel por: ADMIN

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 9.1 | Listar gestores | Lista de usuarios com role MANAGER exibida | `[ ]` | |
| 9.2 | Criar gestor | ADMIN cria usuario com role MANAGER diretamente | `[ ]` | |
| 9.3 | Editar gestor | Dados do gestor atualizados corretamente | `[ ]` | |
| 9.4 | Promover funcionario a gestor | Acao `promote-to-manager` altera role de EMPLOYEE para MANAGER | `[ ]` | |
| 9.5 | Somente ADMIN acessa modulo de gestores | Rota `/admin/managers` bloqueada para MANAGER e EMPLOYEE | `[ ]` | |

---

## 10. Perfil do Usuario

> Acessivel por: todos os perfis autenticados

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 10.1 | Visualizar dados do proprio perfil | Nome, email e perfil exibidos corretamente | `[ ]` | |
| 10.2 | Trocar propria senha pelo perfil | Senha atualizada; proximo login exige nova senha | `[ ]` | |

---

## 11. Integracao com Tangerino (Ponto Eletronico)

| # | Item | Criterio de aceite | Status | Evidencia |
|---|------|--------------------|--------|-----------|
| 11.1 | Registros de ponto exibidos corretamente | Horarios de entrada/saida vindos da API Tangerino exibidos sem distorcao de fuso horario | `[ ]` | |
| 11.2 | Escala de trabalho correta | Grade de trabalho do funcionario bate com o cadastro no Tangerino | `[ ]` | |
| 11.3 | Vinculo Tangerino <> usuario local | Funcionario com `tangerinoEmployeeId` tem dados integrados; sem vinculo exibe aviso | `[ ]` | |
| 11.4 | Fallback em caso de falha da API externa | Sistema continua funcionando (dados locais) mesmo que Tangerino esteja indisponivel; erro tratado sem crash | `[ ]` | |