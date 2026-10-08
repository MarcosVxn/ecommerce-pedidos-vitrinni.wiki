# Regras de Negócio
![933fd79795eb9](https://github.com/user-attachments/assets/b78eb541-830d-483e-aa67-d2153e9ea25f.gif)

Esta página reúne as principais regras que definem o comportamento do
sistema de pedidos e as condições que devem ser respeitadas durante
a execução das operações.

## Cliente

- O cliente deve possuir nome válido.
- O documento do cliente é armazenado como `String`.
- O e-mail deve possuir formato válido.
- O telefone deve possuir dados válidos.
- O cliente deve possuir um endereço válido.

## Produto

- O produto deve possuir dados obrigatórios válidos.
- O preço não pode ser menor ou igual a zero.
- A quantidade em estoque não pode ser negativa.
- Um produto pode ser marcado como ativo ou inativo.
- A quantidade disponível em estoque deve ser respeitada nas operações
  que utilizam o produto.

## ItemPedido

- Um item deve possuir um produto válido.
- A quantidade deve ser maior que zero.
- O preço praticado deve ser válido.
- O valor total do item é calculado através do preço multiplicado
  pela quantidade.

```text
Valor do item = Preço × Quantidade