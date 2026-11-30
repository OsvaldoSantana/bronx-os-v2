# 🏗️ Bronx OS v2 — frentes e produção

![HTML e JavaScript](https://img.shields.io/badge/linguagens-HTML_%2B_JavaScript-e34f26?labelColor=30363d)
![Supabase](https://img.shields.io/badge/dados-Supabase-3ecf8e?labelColor=30363d)
![Manutenção a definir](https://img.shields.io/badge/manuten%C3%A7%C3%A3o-a_definir-facc15?labelColor=30363d)

**Registre uma frente de serviço, vincule os profissionais e acompanhe produção, medição e conclusão.** OS significa **Ordem de Serviço**. Nesta versão, a interface organiza o trabalho por frente, localização, equipe e modalidade de remuneração.

| Público | Perguntas que o sistema ajuda a responder | Estado |
|---|---|---|
| Equipes de obra, responsáveis pela produção e medição | O que está em andamento? Quem executou? O que foi concluído e quanto foi produzido? | 🟢 Cliente implementado; 🟡 manutenção e contrato completo do banco a definir |

**Percurso:** [Começar](#-começar) · [Usar](#-usar) · [Como funciona](#-como-funciona) · [Planejamento](#planejamento) · [Arquitetura](docs/ARQUITETURA.md)

> **Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. Cor e símbolo sempre vêm acompanhados de texto; “implementado” não significa homologado.

## 🎯 Propósito e direção

O código reúne criação de frentes, profissionais, modalidades de pagamento, consultas de conclusão, medições e indicadores. A direção demonstrada é integrar o registro da execução às consultas de produção.

A relação de sucessão com [bronx-os](https://github.com/OsvaldoSantana/bronx-os), o suporte às duas versões e os próximos marcos ainda estão **a definir**. O nome “v2” não comprova que a versão anterior foi descontinuada.

> [!IMPORTANT]
> As tabelas e views Supabase são referenciadas pelo cliente, mas seus schemas e regras não estão versionados. A aplicação completa depende desse contrato externo, inclusive da regra que relaciona a data de conclusão ao estado da frente.

## 🚀 Começar

### Ambiente local

Você precisa de Git, navegador, acesso às bibliotecas CDN e um servidor HTTP. Com Python 3:

```bash
git clone https://github.com/OsvaldoSantana/bronx-os-v2.git
cd bronx-os-v2
python -m http.server 8000 --bind 127.0.0.1
```

Acesse [localhost:8000](http://localhost:8000). Use `python3` no lugar de `python` quando esse for o comando instalado. Não há build npm: a interface fica em [index.html](index.html).

### Dependências que precisam estar claras

| Item | Onde está | Verificação necessária |
|---|---|---|
| Obras, serviços, profissionais e modalidades | [ref_os.json](ref_os.json) | JSON carregado sem erro |
| Configuração Supabase | `SB_URL` e `SB_KEY` em `index.html` | Ambiente de desenvolvimento autorizado |
| Tabelas e views | Banco externo | `atividades`, `producao`, `vw_medicao` e `vw_producao_mo` |
| Regras de conclusão e acesso | Banco externo | Definições ainda não reproduzíveis pelo repositório |

> [!WARNING]
> O HTML contém configuração de serviço remoto e não tem login próprio. Antes de testar inclusão, conclusão ou exclusão, aponte a cópia para uma base de desenvolvimento. Não publique credenciais secretas ou informações reais de equipes.

Abrir por `file://` pode bloquear a leitura do JSON. O nome lembrado no campo “Preenchido por” fica no navegador; não autentica a pessoa.

## 🧭 Usar

| Etapa | Tela | Conteúdo |
|---|---|---|
| 1. Definir a atividade | **Novo** | Obra, pavimento, ambiente, serviço, data e responsável |
| 2. Escolher modalidade | Serviço Medido, Diária, Tarefa ou Reparo | Campos de quantidade, preço ou valor conforme o tipo |
| 3. Montar equipe | Profissionais da frente | Função e, quando aplicável, titular |
| 4. Acompanhar | **Em Andamento** | Frentes abertas e comando de conclusão |
| 5. Conferir resultado | **Concluídas**, **Medição** e **Produção** | Datas, áreas, valores e agrupamentos |
| 6. Consultar indicadores | **KPIs** | Recortes e rankings calculados com os dados carregados |

**Frente** é o registro da atividade em uma localização. **Produção** representa a participação e os valores associados aos profissionais. **Medição** agrega serviços executados; **KPI** é um indicador usado para acompanhar um resultado.

## 🧩 Como funciona

```mermaid
flowchart TD
  R["Referências JSON"] --> C["Formulário de frente"]
  C --> A["Tabela atividades"]
  C --> P["Tabela producao"]
  A --> V["Views de medição e produção"]
  P --> V
  V --> Q["Consultas e KPIs"]
```

| Caminho | Responsabilidade |
|---|---|
| [index.html](index.html) | Interface, regras do cliente, consultas e gravações |
| [ref_os.json](ref_os.json) | Cadastros e opções usados no formulário |
| [docs/ARQUITETURA.md](docs/ARQUITETURA.md) | Fluxos, dependências do banco e limites de consistência |

> [!NOTE]
> O comando de conclusão grava `data_fim`; as listas consultam o campo `status`. A lógica que mantém esses campos coerentes precisa ser confirmada e versionada a partir do banco. Não há evidência suficiente para afirmar qual trigger ou regra faz isso.

<a id="planejamento"></a>

## 🗺️ Planejamento
| Estado | Capacidade ou decisão | Evidência / próximo esclarecimento |
|---|---|---|
| 🟢 Implementado | Criação de frentes e equipes | `salvarFrente` e formulários em `index.html` |
| 🟢 Implementado | Consultas de medição, produção e KPIs | `loadMedicao`, `loadProducao`, `loadKpis` |
| 🟢 Implementado no cliente | Registro da data de conclusão | `confirmarConclusao` |
| 🟡 A definir | Contrato de estados, tabelas e views | Recuperar e revisar definições SQL reais |
| 🟡 A definir | Papel das versões OS e OS v2 | Decisão do mantenedor |
| 🟡 A definir | Manutenção, próximos marcos e licença | Sem datas ou compromisso de evolução registrados |

## 🤝 Contribuição e licença

O [guia de contribuição](CONTRIBUTING.md) explica como relatar problemas e evidenciar uma alteração. Use exemplos fictícios e informe a modalidade e a tela afetadas.

**Licença a definir.** Não há `LICENSE` versionado. A disponibilidade pública do repositório não deve ser interpretada como autorização geral de redistribuição de código, cadastros ou marca.
