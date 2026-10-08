# Decisões do Projeto

![TypingMaster](https://github.com/user-attachments/assets/f3563df6-be53-4aba-ba97-0066c985e09e)

Esta página registra decisões importantes tomadas durante o desenvolvimento
e os motivos utilizados pela equipe para adotá-las.

## Documento como String

O documento foi definido como `String` em vez de `int`.

### Motivo

Documentos não devem ser tratados como números para cálculos.
Além disso, podem possuir zeros no início.

---

## Validação nos setters

As validações foram colocadas nos setters para impedir
que objetos recebam dados inválidos.

### Motivo

A validação fica próxima da alteração do atributo, garantindo
que o objeto não receba valores inválidos através de seus métodos
de alteração.

---

## Encapsulamento

Os atributos das classes são `private` e seu acesso é feito
através de métodos públicos quando necessário.

### Motivo

Impedir acesso direto aos dados internos dos objetos e permitir
que as classes controlem como seus atributos podem ser alterados.

---

## Valores monetários com BigDecimal

Os valores monetários do sistema são representados utilizando
`BigDecimal` em vez de `double`.

### Motivo

Valores financeiros precisam de maior precisão no cálculo,
evitando problemas de representação comuns em números de ponto
flutuante.

---

## Situação do pedido com enum

A situação do pedido é representada através de um `enum`
em vez de `String`.

### Motivo

O `enum` limita os valores possíveis e evita situações inválidas,
como receber uma situação escrita de forma incorreta.

---

## FormaPagamento como classe abstrata

`FormaPagamento` foi definida como uma classe abstrata para
servir como base para diferentes formas de pagamento.

### Motivo

Pix, boleto e cartão possuem informações e comportamentos
em comum, mas cada forma possui sua própria implementação
do processamento do pagamento.

---

## Herança para Pessoa

`Pessoa` foi definida como classe abstrata para concentrar
características comuns entre pessoas do sistema.

`Cliente` e `Funcionario` utilizam essa estrutura através
de herança.

### Motivo

Evitar duplicação de atributos e comportamentos comuns,
mantendo cada classe responsável pelas suas características
específicas.

---

## Encapsulamento da lista de itens

A lista interna de itens do `Pedido` não é disponibilizada
diretamente para alteração externa.

### Motivo

Impedir que outras partes do sistema modifiquem diretamente
a coleção interna do pedido e permitir que o próprio `Pedido`
controle suas alterações.

---

## Preço do ItemPedido

O `ItemPedido` mantém o preço praticado no momento em que
o item é adicionado ao pedido.

### Motivo

O valor do produto pode mudar posteriormente, mas o pedido
deve preservar o preço utilizado na sua compra.

---

## Regras de estado do Pedido

O `Pedido` possui regras que controlam suas mudanças de estado.

Um pedido `PAGO` ou `CANCELADO` não pode voltar para outro estado
de forma arbitrária.

### Motivo

Evitar alterações que deixem o pedido em uma situação inconsistente
com o fluxo de negócio.

---

## Pagamento somente após validação do Pedido

O pagamento é processado somente depois que o `Pedido` passa
pelas validações necessárias.

### Motivo

Evitar que pagamentos sejam processados para pedidos que não
podem ser pagos, como pedidos sem itens ou em uma situação
incompatível.

---

## Exceções de domínio

Foi definida uma hierarquia própria de exceções para representar
situações específicas do negócio.

A exceção base é `ECommerceException`, da qual derivam exceções
como:

- `EstoqueInsuficienteException`
- `PagamentoRecusadoException`
- `ClienteNaoEncontradoException`
- `PedidoInvalidoException`

### Motivo

Representar erros de negócio de forma clara e permitir que cada
situação seja tratada de maneira adequada.

---

## Checked Exception para a exceção base

`ECommerceException` foi definida como uma exceção checked.

### Motivo

A equipe decidiu estudar e utilizar exceções checked para os
erros de negócio que precisam ser explicitamente tratados ou
propagados.

Exceções como `IllegalArgumentException` continuam sendo utilizadas
para argumentos inválidos, conforme as regras definidas para o projeto.