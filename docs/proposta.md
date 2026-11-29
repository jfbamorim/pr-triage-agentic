# Proposta: PR Triage Agentic

Jorge Amorim · Agentic AI: Da Arquitetura à Implementação (EDIT, Curso 2) · Prof. Luís Noronha

Projeto próprio, como continuação do projeto do Curso 1 (triagem de requisições com RAG).

## 1. Problema

Numa empresa, um pedido de compra (Purchase Requisition) chega em texto livre: "preciso de 5 monitores, 1 445 euros, centro de custo CC-TI-100". Quem o trata tem de perceber o pedido, ver se o centro de custo existe e tem orçamento, procurar contratos-quadro, pedir cotações quando a política o exige, saber quem tem de aprovar, decidir e avisar. Cada um desses passos exige consultar uma fonte diferente (ERP, política, pessoas), e erros custam dinheiro: aprovar sem a pessoa certa, aprovar duas vezes, ou aprovar um valor que já não é o que foi pedido.

O Curso 1 resolveu a parte de interpretação: um workflow que deteta manipulação, extrai e valida os dados, determina o escalão e recupera as cláusulas de política relevantes. Não age: no fim, uma pessoa tem de fazer tudo o resto. Este projeto acrescenta a ação, com as responsabilidades que ela traz.

## 2. Utilizadores

| Quem | O que faz no sistema |
|---|---|
| **Requerente** | Escreve o pedido, responde a perguntas, regista cotações |
| **Chefia (responsável do departamento)** | Aprova ou rejeita pedidos de 1 000 a 5 000 €; justifica por escrito as compras urgentes |
| **Direção** | Aprova ou rejeita pedidos acima de 5 000 € |
| **Compras** | Valida as aprovações acima de 5 000 € |
| **Controlo de gestão** | Recebe os pedidos sem orçamento no centro de custo |

O sistema decide sozinho apenas abaixo de 1 000 €. Em tudo o resto prepara o dossiê e espera pela pessoa com o papel certo.

## 3. Fluxo

```mermaid
flowchart TD
    A[Pedido em texto livre] --> B{Triagem}
    B -->|manipulação| X[Recusa, sem tocar no ERP]
    B -->|faltam dados| Q[Pergunta ao requerente]
    Q --> B
    B -->|pedido válido| R[Registar requisição no ERP]
    R --> I[Investigação: factos do ERP em código, política pelo modelo]
    I -->|sem orçamento| C[Encaminha para o controlo de gestão]
    I -->|faltam cotações ou justificação| Q
    I -->|< 1 000 €| D[Decisão do agente]
    I -->|1 000 a 5 000 €| H[Dossiê à chefia]
    I -->|> 5 000 €| M[Dossiê à direção]
    H -->|aprova ou rejeita| D
    M -->|aprova + Compras valida, ou rejeita| D
    D --> V{Verificar no ERP: estado, campos, ações}
    V -->|confere| E[Email ao requerente]
    V -->|diverge| S[Escala para tratamento manual]
```

**Princípio: o modelo propõe, o Python decide.** O orçamento, os contratos, as cotações, os escalões e as permissões são código. O modelo interpreta o texto, lê a política, escolhe as cláusulas e escreve os emails; tudo o que produz é validado em código antes de ser usado. O Supervisor só escolhe entre as jogadas que o código permite no estado atual, e as ações com efeitos passam por tools autorizadas, idempotentes e verificadas depois.

## 4. Correspondência com os requisitos mínimos

| Requisito | Como o projeto o cumpre | Onde ver |
|---|---|---|
| **Fluxo principal** | Do pedido ao efeito verificado no ERP, com contexto selecionado (política recuperada) e resposta controlada a informação em falta, saída inválida do modelo e falha do ERP | Casos `auto-600`, `cotacoes-em-falta`, `erp-indisponivel-na-aprovacao` |
| **Tools e MCP** | 16 tools com contrato (entrada em Pydantic, envelope de erro); servidor MCP com dois perfis que selecionam as capacidades expostas (`agent`: 16, `readonly`: 11); saídas dos especialistas validadas em código | `src/pr_triage/tools/`, `src/pr_triage/toolserver/`, `tests/test_toolserver.py` |
| **Memória** | Memória por requerente (centro de custo habitual) com origem, validade, correção e esquecimento, isolada por pessoa | `src/pr_triage/memory/`, `scripts/agentic.py memory` |
| **Coordenação** | Supervisor e três especialistas (Triagem, Investigador, Comunicador) com contratos e resultados integrados pelo orquestrador | `src/pr_triage/agents/`, `src/pr_triage/supervisor/` |
| **Efeitos verificáveis** | Cada escrita é confirmada contra o ERP antes de concluir: estado, campos aceites, ações registadas uma só vez | `verify_decision`; casos `correcoes-a-b-a-b`, `erp-alterado-durante-a-espera` |
| **Permissões** | Autorização dentro das tools, por papel, valor, validade e pessoa; pedidos de aprovação ao papel certo | `src/pr_triage/authz.py`; casos `papel-errado-escalao-medio`, `acima-limite-so-direcao` |
| **Retoma** | Estado persistido após cada passo; ao retomar, reconcilia com o ERP e revalida permissões sem repetir efeitos | `src/pr_triage/supervisor/reconcile.py`; casos `retoma-sem-repetir-efeitos`, `resposta-perdida-na-aprovacao` |
| **Dados e ambiente** | ERP simulado em SQLite com dados sintéticos e injeção local de falhas (indisponibilidade, resposta perdida); chave só em `.env` | `src/pr_triage/erp/`, `.env.example` |

## 5. Progressão pelos três marcos

O projeto próprio evolui como a proposta comum: o mesmo sistema, a ganhar responsabilidades. A correspondência é a seguinte.

| Marco | Capacidades da proposta comum | Neste projeto | Versão e testes |
|---|---|---|---|
| **First-Line** (sessões 1 a 3) | Investigar, usar tools/MCP e agir dentro de limites | A triagem com RAG do Curso 1 serve de base. Acrescenta-se a camada de tools com autorização em código, o Investigador e o Comunicador, e a ligação por MCP. Evidência: fontes consultadas (cláusulas citadas), decisões e efeitos verificados no ERP | `marco1-first-line` (231 testes) |
| **Production On-Call** (sessões 4 a 6) | Memória entre execuções, segurança e avaliação repetida | Memória por requerente com origem, validade e correção; factos do ERP em código (o modelo só raciocina sobre a política); recusa de manipulação; avaliação do Curso 1 mantida, com variantes medidas | `marco2-on-call` (250 testes) |
| **24/7 Response Center** (sessões 7 a 9) | Correções técnicas, coordenação multiagente e retoma | Coordenação e retoma consolidadas: correção de pedidos já registados (`update_pr`) com uma revisão por correção, aprovações por papel (chefia no escalão intermédio; direção e Compras acima de 5 000 €), encaminhamento por falta de orçamento, verificação de todos os campos aceites contra o ERP. Evidência: 19 casos de ponta a ponta, comparados com a versão anterior à revisão | `marco3-response-center` (296 testes) |

A tabela de equivalência do enunciado (decisão e ação, coordenação, estado e retoma, avaliação) fica assim: decidir e agir passa por pedir, aprovar ou rejeitar uma requisição com a aprovação necessária; coordenar é separar a triagem, a investigação e a comunicação; guardar decisões e aprovações e retomar após interrupção revalida o ERP atual; avaliar testa evidência em falta, instruções adversariais, recusas e recuperação, mantendo os casos anteriores.

## 6. Avaliação

- **Baseline:** o workflow do Curso 1 (`v1-curso1`), que acerta a triagem e não tem efeitos.
- **Versões:** a versão anterior à revisão externa (`051d9b9`) e a atual, nos mesmos 19 casos e no mesmo estado inicial do ERP.
- **Casos novos e regressões:** duas falhas encontradas em revisão, `update_pr` com valores repetidos e centro de custo alterado no ERP durante a espera, entram como casos de regressão.
- **Modelo real:** subconjunto de casos repetido três vezes, para medir a variação.
- **Resultados:** `docs/casos-e-resultados.md`.

## 7. Fora do âmbito

O ERP, as pessoas e as aprovações são simulados. A interface é um chat simples para demonstrar o comportamento dos agentes. Não há autenticação real nem integração com um ERP verdadeiro.
