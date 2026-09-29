# Decisões do Projeto
![TypingMaster](https://github.com/user-attachments/assets/f3563df6-be53-4aba-ba97-0066c985e09e)

Esta página registra decisões importantes tomadas durante o desenvolvimento.

## Documento como String

O documento foi definido como `String` em vez de `int`.

### Motivo

Documentos não devem ser tratados como números para cálculos.
Além disso, podem possuir zeros no início.

## Validação nos setters

As validações foram colocadas nos setters para impedir
que objetos recebam dados inválidos.

## Encapsulamento

Os atributos das classes são `private` e seu acesso é feito
através de métodos públicos quando necessário.