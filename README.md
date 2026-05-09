# projeto-bd-agregacao

# Projeto de Banco de Dados: Entidade Fraca, Autorelacionamento e Agregação

```mermaid
   erDiagram
    FUNCIONARIO ||--o{ FUNCIONARIO : "gerencia"
    FUNCIONARIO ||--o{ DEPENDENTE : "possui"
    FUNCIONARIO }|--|{ PROJETO : "trabalha em (ALOCACAO)"
    ALOCACAO ||--o{ EQUIPAMENTO : "utiliza (AGREGAÇÃO)"

    FUNCIONARIO {
        int id PK
        string nome
        int supervisor_id FK
    }
    DEPENDENTE {
        int id PK
        string nome
        int funcionario_id FK
    }
    PROJETO {
        int id PK
        string nome_projeto
    }
    EQUIPAMENTO {
        int id PK
        string nome_equipamento
        int funcionario_id FK
        int projeto_id FK
    }
```
O autorelacionamento foi aplicado na entidade funcionario pra representar a relação de supervisão entre os próprios funcionários e o atributo supervisor_id é uma chave estrangeira que referencia o campo id da mesma entidade, fazendo que um funcionário seja supervisor de vários outros funcionários, enquanto cada funcionário pode ter um único supervisor. Dessa forma, o modelo consegue representar a hierarquia organizacional da empresa.

A agregação foi utilizada para representar o uso de equipamentos em projetos de forma mais precisa, em vez de relacionar diretamente a entidade equipamento com a entidade projeto, foi criada a entidade associativa alocação, que representa a participação de um funcionário em um projeto. A partir dessa agregação, é possível indicar quais equipamentos são utilizados em cada alocação, ou seja, por qual funcionário e em qual projeto. Isso resolve o problema porque um mesmo equipamento pode ser usado em diferentes projetos e por diferentes funcionários, sem gerar ambiguidades ou duplicação desnecessária de informações.
