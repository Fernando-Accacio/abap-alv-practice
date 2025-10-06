# 🧠 Estudo ABAP: Relatório com ALV Grid Interativo

## 📚 Descrição
Este repositório contém um programa **ABAP** que demonstra a criação de um **relatório complexo e interativo** utilizando a função `REUSE_ALV_GRID_DISPLAY`.  
O relatório exibe uma **lista de materiais** com dados mestre e informações de tabelas relacionadas.

---

## 🎓 Contexto
Este projeto foi desenvolvido como parte do curso **"Treinamento SAP ABAP"** da **Udemy**.

---

## 🗂️ Estruturas de Dados

### Tabela: `ZT0005` (Tabela Principal)
**Descrição:** Cadastro de Materiais.

| Campo (Field) | Chave (Key) | Tipo de Dado (Data Type) | Descrição       |
|---------------|--------------|---------------------------|-----------------|
| MANDT         | ✅            | CLNT (3)                  | Client          |
| MATER         | ✅            | CHAR (18)                 | Material        |
| TPMAT         | ❌            | CHAR (4)                  | Tipo Material   |
| DENOM         | ❌            | CHAR (40)                 | Denominação     |
| BRGEW         | ❌            | QUAN (13,3)               | Peso Bruto      |
| NTGEW         | ❌            | QUAN (13,3)               | Peso Líquido    |
| GEWEI         | ❌            | UNIT (3)                  | Unidade de Peso |
| STATUS        | ❌            | CHAR (1)                  | Status          |

### Tabela: `ZT0001` (Tabela de Apoio)
**Descrição:** Tabela de tipos de material, utilizada para buscar a denominação do tipo.

### Estrutura: `ZS0001` (Estrutura de Saída do ALV)
**Descrição:** Combina os campos das tabelas de origem para exibição no relatório.

| Campo     | Descrição                        |
|-----------|----------------------------------|
| MATER     | Material                         |
| DENOM     | Denominação do Material          |
| BRGEW     | Peso Bruto                       |
| NTGEW     | Peso Líquido                     |
| GEWEI     | Unidade de Peso                  |
| STATUS    | Status                           |
| TPMAT     | Tipo de Material                 |
| DENOM_TP  | Denominação do Tipo de Material  |

---

## 💻 Programa `ZR0020`

**Objetivo:**  
Criar um **relatório de materiais** que busca dados de múltiplas tabelas e os exibe em um **ALV Grid com recursos avançados**.

**Funcionalidades Chave:**

- **Seleção de Dados Eficiente:** Utiliza `FOR ALL ENTRIES` para otimizar a busca de dados na tabela de apoio.
- **Field Catalog Dinâmico:** O catálogo de campos é montado via `REUSE_ALV_FIELDCATALOG_MERGE` e modificado em `LOOP` para customizar textos e adicionar interatividade (HOTSPOT).
- **Layout Personalizável:** Permite o uso de variantes de exibição para que o usuário salve suas configurações de layout.
- **Cabeçalho Customizado:** Exibe um cabeçalho no topo da página com o título do relatório, data e hora da execução.
- **Interatividade (USER_COMMAND):** Ao clicar no código do material (campo HOTSPOT), o programa chama a transação de manutenção da tabela (`SM30` para a view `ZT0005`), já filtrando pelo material selecionado.

**Principais Funções Utilizadas:**  
`REUSE_ALV_GRID_DISPLAY`, `REUSE_ALV_FIELDCATALOG_MERGE`, `REUSE_ALV_COMMENTARY_WRITE`, `REUSE_ALV_VARIANT_F4`, `VIEW_MAINTENANCE_CALL`.

---

📌 **Autor:** Fernando Rodrigues Accacio  
📆 **Propósito:** Estudo e prática de **relatórios interativos com ALV Grid** no SAP ABAP
