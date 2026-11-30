# Projeto Final de Banco de Dados

## 1. Objetivo
Construir e consultar um banco de dados relacional completo para o estoque de uma loja, aplicando todo o conteúdo da disciplina: modelagem (MER), modelo relacional, normalização, SQL (DDL, DML e consultas) e álgebra relacional.

## 2. Relatório
### 2.1. Descrição do negócio
O nosso negócio é o sistema de gerenciamento de um mercado em específico, nele nós cadastraremos cada produto, categorizando eles e os relacionando à vendas, que serão gravadas no nosso sistema. Também guardaremos os dados relacionados aos funcionários e clientes e suas relações com as vendas.

(10 regras de negócio)

1. `Produto` deve ter sempre um `TipoProduto`
1. `ItemVenda` deve referenciar um `Produto` cadastrado.
1. `Venda` deve ter pelo menos 1 `ItemVenda`
1. `Venda` é feita por um `Cliente` e executada por um `Funcionário`
1. `Venda` deve ter pelo menos 1 `FormaPagamento`
1. `TipoProduto` pode ter mais de uma `categoria`
1. `Produto` deve ter `precoItem` maior que 0.
1. `ItemVenda` deve registrar obrigatorimente a `quantidadeItem`
1. `Venda` deve possuir um `valorTotal` que é a soma de `quantidadeItem` x `precoItem` de todos os seus `ItemVenda`
1. `Funcionario` deve ter obragatoriamente um `cargo` válido.

### 2.2. Diagrama MER
```mermaid
erDiagram
    TipoProduto ||--o{ Produto : "contem"
    TipoProduto ||--|{ TipoProdutoCategoria : "possui (identificador)"
    Produto ||--o{ ItemVenda : "compoe"
    Venda ||--|{ ItemVenda : "possui"
    Cliente ||--o{ Venda : "faz"
    Funcionario ||--o{ Venda : "executa"
    Venda }o--|{ FormaPagamento : "paga-com"
 
    %% Especialização
    Pessoa ||--o| Funcionario : "é um"
    Pessoa ||--o| Cliente : "é um"
 
    Produto {
        int idProduto PK
        double precoItem
        int idTipoProduto FK
    }
 
    TipoProduto {
        int idTipoProduto PK
    }
 
    TipoProdutoCategoria {
        int idTipoProduto PK, FK "entidade fraca (multivalorado)"
        string categoria PK
    }
 
    Venda {
        int idVenda PK
        date dataVenda
        int idFuncionario FK
        int idCliente FK
        double valorTotal "derivado"
    }
 
    FormaPagamento {
        int idFormaPagamento PK
        string metodo
    }
 
    ItemVenda {
        int idItemVenda PK
        int idVenda FK
        int idProduto FK
        int quantidadeItem
        double precoItem
    }
 
    Pessoa {
        int idPessoa PK
        string nome
        string telefone
    }
 
    Funcionario {
        int idPessoa PK, FK
        string cargo
    }
 
    Cliente {
        int idPessoa PK, FK
    }
```
 
**Elementos exigidos no MER:**
 
- **Relacionamento N:N:** `Venda` e `FormaPagamento` (uma venda pode ser paga com mais de uma forma, e uma forma é usada em várias vendas). Também há N:N entre `Venda` e `Produto`, resolvido por `ItemVenda`.
- **Entidade fraca:** `TipoProdutoCategoria` é entidade fraca de `TipoProduto`: não existe sem ele e sua chave é composta pela FK do dono + `categoria`.
- **Atributo multivalorado:** `categoria` (um `TipoProduto` pode ter várias), representado pela entidade fraca acima.
- **Atributo derivado:** `Venda.valorTotal`, calculado a partir dos itens da venda.
- **Especialização:** `Pessoa` generaliza `Funcionario` e `Cliente`.
### 2.3 Dicionário das entidades
 
#### TipoProduto
Essa entidade é responsável por classificar todos os tipos de produtos.
 
- `idTipoProduto` é o identificador único de cada tipo de produto.
  - Tipo: `INTEGER`. Restrições: PK.
#### TipoProdutoCategoria
Entidade fraca de `TipoProduto`, responsável por guardar as categorias de cada tipo de produto (atributo multivalorado).
 
- `idTipoProduto` é o identificador do tipo de produto, que é uma chave estrangeira da entidade `TipoProduto`.
  - Tipo: `INTEGER`. Restrições: parte da PK composta (idTipoProduto, categoria), FK -> TipoProduto(idTipoProduto), NOT NULL, ON DELETE CASCADE.
- `categoria` é a categoria associada a cada tipo de produto, como: "Frios", "Carnes", "Hortifrúti", "Produtos de Limpeza".
  - Tipo: `TEXT`. Restrições: parte da PK composta (idTipoProduto, categoria), NOT NULL.
#### Produto
É cada produto individual do mercado.
 
- `idProduto` é o identificador único de cada produto.
  - Tipo: `INTEGER`. Restrições: PK.
- `precoItem` é o valor associado a cada produto que será vendido no mercado.
  - Tipo: `REAL`. Restrições: NOT NULL, CHECK (> 0).
- `idTipoProduto` é o identificador único relacionado ao seu tipo, que é uma chave estrangeira da entidade `TipoProduto`.
  - Tipo: `INTEGER`. Restrições: FK -> TipoProduto(idTipoProduto), NOT NULL.
#### ItemVenda
É o(s) produto(s) relacionado(s) a cada venda, por exemplo 3 caixas de venda se encaixam no `ItemVenda`.
 
- `idItemVenda` é o identificador único de cada conjunto de itens vendidos.
  - Tipo: `INTEGER`. Restrições: PK.
- `idVenda` é a chave estrangeira que está relacionada com a compra inteira realizada por alguém, ou seja, o "carrinho" completo.
  - Tipo: `INTEGER`. Restrições: FK -> Venda(idVenda), NOT NULL, ON DELETE CASCADE.
- `idProduto` é a chave estrangeira relacionada ao produto individual pertencente à entidade `Produto`.
  - Tipo: `INTEGER`. Restrições: FK -> Produto(idProduto), NOT NULL.
- `quantidadeItem` é a quantidade de cada produto, por exemplo 7 cabos de vassouras.
  - Tipo: `INTEGER`. Restrições: NOT NULL, CHECK (> 0).
- `precoItem` é o preço unitário de cada item no momento da venda, registrado a partir do preço do produto.
  - Tipo: `REAL`. Restrições: NOT NULL, CHECK (> 0).
#### Venda
É cada venda realizada, envolvendo todos os produtos selecionados e com o valor total da compra.
 
- `idVenda` é o identificador único para cada venda realizada.
  - Tipo: `INTEGER`. Restrições: PK.
- `dataVenda` é a data na qual a venda foi realizada.
  - Tipo: `TEXT`. Restrições: NOT NULL, DEFAULT date('now').
- `idFuncionario` é o identificador único relacionado ao funcionário que efetuou a venda, que é uma chave estrangeira de `Funcionario`.
  - Tipo: `INTEGER`. Restrições: FK -> Funcionario(idPessoa), NOT NULL.
- `idCliente` é o identificador único relacionado ao cliente que fez a compra, que é uma chave estrangeira da entidade `Cliente`.
  - Tipo: `INTEGER`. Restrições: FK -> Cliente(idPessoa), NOT NULL.
- `valorTotal` é o valor total da venda realizada, ou seja, o preço total do carrinho do cliente (atributo derivado).
  - Tipo: `REAL`. Restrições: NOT NULL, DEFAULT 0, CHECK (>= 0).
#### VendaPagamento
Tabela associativa do N:N entre `Venda` e `FormaPagamento`. Registra a etapa de pagamento de cada venda.
 
- `idVenda` é o identificador de cada venda, que é uma chave estrangeira da entidade `Venda`.
  - Tipo: `INTEGER`. Restrições: parte da PK composta (idVenda, idFormaPagamento), FK -> Venda(idVenda), NOT NULL, ON DELETE CASCADE.
- `idFormaPagamento` é o identificador de cada formato de pagamento, que é uma chave estrangeira da entidade `FormaPagamento`.
  - Tipo: `INTEGER`. Restrições: parte da PK composta (idVenda, idFormaPagamento), FK -> FormaPagamento(idFormaPagamento), NOT NULL.
#### FormaPagamento
É uma entidade que mostra os formatos de pagamento aceitos no mercado.
 
- `idFormaPagamento` é o identificador único de cada formato de pagamento.
  - Tipo: `INTEGER`. Restrições: PK.
- `metodo` é o método de pagamento, como: pix ou cartão de crédito.
  - Tipo: `TEXT`. Restrições: NOT NULL, UNIQUE.
#### Pessoa
É o registro de pessoas do mercado.
 
- `idPessoa` é o identificador único de cada pessoa.
  - Tipo: `INTEGER`. Restrições: PK.
- `nome` é o nome de uma pessoa, que está atribuído ao seu id.
  - Tipo: `TEXT`. Restrições: NOT NULL.
- `telefone` é o telefone de contato da pessoa. Coluna adicionada com `ALTER TABLE Pessoa ADD COLUMN telefone TEXT`, para que o mercado possa registrar o contato de clientes e funcionários.
  - Tipo: `TEXT`. Restrições: aceita NULL (opcional).
#### Funcionario
É o registro dos funcionários da loja.
 
- `idPessoa` é uma chave estrangeira da entidade `Pessoa` e a chave primária para um funcionário.
  - Tipo: `INTEGER`. Restrições: PK, FK -> Pessoa(idPessoa), ON DELETE CASCADE.
- O nome não é uma coluna desta entidade: ele é obtido em `Pessoa.nome` pelo `idPessoa`.
- `cargo` é o cargo que o funcionário possui no mercado.
  - Tipo: `TEXT`. Restrições: NOT NULL, CHECK (Gerente, Vendedor, Caixa ou Estoquista).
#### Cliente
É o cadastro dos clientes do mercado.
 
- `idPessoa` é uma chave estrangeira da entidade `Pessoa` e a chave primária para um cliente.
  - Tipo: `INTEGER`. Restrições: PK, FK -> Pessoa(idPessoa), ON DELETE CASCADE.
- O nome não é uma coluna desta entidade: ele é obtido em `Pessoa.nome` pelo `idPessoa`.


## 3. Banco de dados
- [DB](projeto_mercado.db)


## 4. Scripts SQL
- [DDL](01_ddl.sql)
- [DML](02_dml.sql)
- [CONSULTAS](03_consultas.sql)
