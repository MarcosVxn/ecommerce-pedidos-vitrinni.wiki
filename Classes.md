# Classes
![933fd79795eb9](https://github.com/user-attachments/assets/b78eb541-830d-483e-aa67-d2153e9ea25f)


Esta página apresenta as principais classes do sistema, suas responsabilidades
e os relacionamentos utilizados no modelo de domínio.

## Pessoas

### Pessoa

Classe abstrata utilizada como base para representar pessoas no sistema.

Responsável por informações comuns como:

- Nome
- Documento

### Cliente

Representa um cliente do e-commerce.

Possui:

- Nome
- CPF
- E-mail
- Telefone
- Endereço

Herda de `Pessoa`.

### Funcionario

Representa um funcionário do sistema.

Herda de `Pessoa` e possui informações específicas relacionadas ao funcionário.

## Produtos

### Produto

Representa um produto disponível no e-commerce.

Responsável por informações como:

- Código
- Nome
- Descrição
- Preço
- Quantidade em estoque
- Situação de atividade

Também possui regras relacionadas ao controle de estoque.

### CadastroProduto

Classe relacionada ao contexto de cadastro de produtos.

## Pedidos

### Pedido

Representa um pedido realizado por um cliente.

Responsável por:

- Associar um cliente
- Gerenciar itens
- Calcular o valor total
- Controlar a situação do pedido
- Associar uma forma de pagamento
- Controlar as regras de pagamento

### ItemPedido

Representa um produto dentro de um pedido.

Possui:

- Produto
- Quantidade
- Preço praticado

Também é responsável pelo cálculo do valor total do item.

### SituacaoPedido

Enum utilizado para representar a situação atual do pedido.

## Endereço

### Endereco

Representa o endereço de um cliente.

Possui informações como:

- Logradouro
- Número
- Bairro
- Cidade
- Estado
- CEP

## Pagamentos

### FormaPagamento

Classe abstrata que serve como base para as diferentes formas de pagamento.

Possui informações e comportamentos comuns aos pagamentos.

### Pix

Representa pagamentos realizados via Pix.

### Boleto

Representa pagamentos realizados via boleto bancário.

### CartaoCredito

Representa pagamentos realizados por cartão de crédito.

Possui informações específicas como:

- Número do cartão
- Bandeira
- Quantidade de parcelas

### TipoChavePix

Enum utilizado para representar os tipos de chave Pix aceitos.

### BandeiraCartao

Enum utilizado para representar as bandeiras de cartão disponíveis.

### SituacaoPagamento

Enum utilizado para representar o estado de um pagamento.

## Exceções

O sistema possui uma hierarquia própria de exceções para representar
situações específicas do domínio.

### ECommerceException

Exceção base das exceções de negócio do sistema.

### EstoqueInsuficienteException

Representa uma tentativa de utilizar uma quantidade maior do que o estoque
disponível.

### PagamentoRecusadoException

Representa uma tentativa de pagamento que não foi aprovada.

### ClienteNaoEncontradoException

Representa uma busca por cliente que não encontrou o registro esperado.

### PedidoInvalidoException

Representa uma operação incompatível com as regras ou situação atual do pedido.

## Relacionamentos principais

```text
Pessoa
├── Cliente
└── Funcionario

Cliente
└── Endereco

Pedido
├── Cliente
├── ItemPedido
│   └── Produto
└── FormaPagamento
    ├── Pix
    ├── Boleto
    └── CartaoCredito