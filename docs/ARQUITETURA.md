# Arquitetura — Bronx OS v2

[← Voltar ao README](../README.md)

## 1. Componentes e responsabilidades

O [index.html](../index.html) contém interface, estilos e regras JavaScript. O cliente Supabase e o Tailwind são carregados por CDN. [ref_os.json](../ref_os.json) fornece obras, pavimentos, serviços, famílias, modalidades, encarregados e colaboradores.

Não há servidor de aplicação ou migrações SQL versionados. As regras do banco precisam ser obtidas e verificadas antes de reproduzir a operação integral.

## 2. Contrato de dados observado

| Objeto | Uso no cliente | O que ainda depende do banco |
|---|---|---|
| `atividades` | Frente, localização, datas, responsável e consultas por `status` | Tipos, valores padrão, constraints, estados e políticas |
| `producao` | Participação dos profissionais, remuneração e vínculo `atividade_id` | Chaves, cálculos derivados e exclusão relacionada |
| `vw_medicao` | Consulta por obra, ciclo, data de conclusão e área | Definição da view e critérios de agregação |
| `vw_producao_mo` | Consulta de valores e produção por profissional/mês | Definição da view e regras de cálculo |

Uma *view* é uma consulta apresentada pelo banco como uma tabela de leitura. Seu nome não descreve toda a regra: o SQL é necessário para verificar o resultado.

## 3. Criação e conclusão

```mermaid
flowchart TD
  F["Validar formulário e equipe"] --> A["Inserir atividade"]
  A --> P["Inserir produção dos profissionais"]
  P --> L["Consultar frentes em andamento"]
  L --> D["Gravar data_fim"]
  D --> R{"Regra do banco mantém status?"}
  R -->|Contrato a confirmar| C["Consulta de concluídas"]
  R -->|Inconsistência| I["Investigar estado e integração"]
```

`salvarFrente` valida os campos conforme a modalidade, exige equipe e, em serviço medido, um titular. A atividade é criada antes dos registros de produção. Essas chamadas são separadas; o repositório não demonstra uma transação única cobrindo ambas.

`confirmarConclusao` verifica se a data final não antecede a inicial e atualiza `data_fim`. As consultas seguintes filtram `status`. A documentação não assume um trigger inexistente no código versionado: essa dependência fica explícita como pendência de contrato.

## 4. Leituras e agregações

`loadMedicao` lê `vw_medicao`. A interface aplica filtros e reagrupa por obra e serviço no período de conclusão selecionado.

`loadProducao` lê `vw_producao_mo`, filtra por mês/profissional e agrupa os valores para exibição. Para alterar fórmulas, verifique primeiro a view remota; mudar somente o agrupamento visual pode produzir divergências.

## 5. Acesso e reprodução

O cliente contém configuração pública Supabase e não implementa login. Não é possível afirmar o nível efetivo de proteção do banco lendo apenas o HTML. Grants, RLS e acesso às views devem ser verificados no ambiente autorizado, conforme a [documentação do Supabase](https://supabase.com/docs/guides/api/securing-your-api).

O nome salvo em `localStorage` é uma facilidade de preenchimento. Não é autenticação, auditoria de autoria nem backup.

## 6. Decisões a registrar

- Qual versão responde por cada operação: OS original ou OS v2.
- Como o banco calcula estados e alimenta as duas views.
- Quais papéis podem criar, concluir, editar e excluir dados.
- Como tratar falha parcial entre a atividade e a produção.
- Quais critérios validam medição, remuneração e indicadores.

Esses itens são decisões pendentes, sem prazo presumido. O [planejamento do README](../README.md#planejamento) é o ponto de acompanhamento.

