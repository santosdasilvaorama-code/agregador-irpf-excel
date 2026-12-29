# Agregador de Dados para Imposto de Renda (Excel)

Projeto prático do desafio da **DIO** (trilha Excel), focado na organização, validação e consolidação de informações para apoio à declaração de Imposto de Renda Pessoa Física (IRPF) em uma interface amigável no Microsoft Excel.

> **Aviso:** Planilha de organização e apoio documental. Não substitui a conferência oficial no programa/aplicativo da Receita Federal nem orientação contábil/fiscal.

## Estrutura do `agregador-irpf-excel.xlsx`
- **`Menu`**: Painel inicial com KPIs dinâmicos, botões com hiperlinks internos e links rápidos externos.
- **`Lancamentos`**: Tabela com filtros ativos, cabeçalho congelado, linhas de exemplo editáveis, validação de dados (listas suspensas) e coluna de **Auditoria** com formatação condicional.
- **`Resumo_IRPF`**: Consolidação por ficha via `CONT.SE` e `SOMASES`, separando valores validados e pendentes, com gráfico de colunas.
- **`Bancos_Apoio`**: Tabelas auxiliares desacopladas (`Fichas_IR`, `Status_Conferencia`, `Tipo_Comprovante` e `Instituicao_Padrao`).
- **`Checklist_Docs`**: Controle de documentos necessários com validação de status e formatação condicional.

## Estrutura do Repositório
- `agregador-irpf-excel.xlsx`: Workbook principal da solução.
- `README.md`: Documentação técnica do projeto.

## Como Utilizar
1. Baixe e abra `agregador-irpf-excel.xlsx` no Microsoft Excel.
2. Na aba **Menu**, utilize os atalhos internos para navegar entre as abas ou os links externos de referência.
3. Na aba **Lancamentos**, registre os dados usando as listas suspensas e confira os alertas na coluna **Auditoria**.
4. Revise os totais consolidados em **Resumo_IRPF** e o andamento em **Checklist_Docs**.

## Autor
**Rodrigo Santos da Silva** — GitHub: `santosdasilvaorama-code`
