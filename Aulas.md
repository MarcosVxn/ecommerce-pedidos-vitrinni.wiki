# Aulas

![933fd79795eb9](https://github.com/user-attachments/assets/b78eb541-830d-483e-aa67-d2153e9ea25f)

Esta página reúne os principais conteúdos trabalhados durante o desenvolvimento
do projeto, mostrando a evolução dos conceitos de Programação Orientada a
Objetos aplicados ao sistema.

## Aulas

### Aula 04 — Encapsulamento

Nesta aula foram trabalhados os fundamentos do encapsulamento e a construção
dos objetos do sistema.

**Conteúdos trabalhados:**

- Encapsulamento de atributos
- Modificadores de acesso
- Construtores
- Sobrecarga de construtores
- Getters e setters
- Validação de dados
- Controle de acesso aos atributos

---

### Aula 05 — Validações e tipos especiais

Nesta aula foram aprofundadas as validações das classes e a utilização de
recursos da linguagem para representar e proteger os dados do sistema.

**Conteúdos trabalhados:**

- Validação de dados
- `IllegalArgumentException`
- Métodos de validação reutilizáveis
- `BigDecimal`
- `enum`
- Encapsulamento de coleções
- Documentação com Javadoc

---

### Aula 06 — Abstração, herança e polimorfismo

Nesta aula foram trabalhados conceitos fundamentais da Programação Orientada
a Objetos através da criação de hierarquias e comportamentos compartilhados.

**Conteúdos trabalhados:**

- Classes abstratas
- Abstração
- Herança
- Polimorfismo
- Sobrescrita de métodos
- `@Override`
- Hierarquia de classes
- Construtores `protected`

Também foram exploradas diferentes formas de pagamento, utilizando uma
estrutura comum para representar seus comportamentos.

---

### Aula 07 — Enums e comparação de objetos

Nesta aula foram trabalhados recursos utilizados para representar estados
e comparar objetos de forma adequada.

**Conteúdos trabalhados:**

- `enum`
- Representação de estados
- `equals()`
- `hashCode()`
- Comparação entre objetos
- Igualdade por conteúdo

---

### Aula 08 — Composição e regras de negócio

Nesta aula o foco foi aplicar os conceitos de composição e fortalecer as
regras de negócio do sistema.

**Conteúdos trabalhados:**

- Composição entre objetos
- Relacionamento entre classes
- Responsabilidade dos objetos
- Coleções de objetos
- Regras de negócio
- Validação de estados
- Cálculo de valores
- Integração entre as classes do domínio
- Processamento de pagamentos

O modelo passou a representar de forma mais completa o fluxo de um pedido,
envolvendo cliente, produto, item do pedido e forma de pagamento.

---

### Aula 09 — Exceções

Nesta aula será trabalhado o tratamento de erros e a criação de exceções
específicas para representar situações do domínio.

**Conteúdos trabalhados:**

- Exceções em Java
- `try` e `catch`
- `throw`
- `throws`
- Exceções checked e unchecked
- `Exception`
- `RuntimeException`
- Exceções personalizadas
- Hierarquia de exceções
- Encadeamento de causas

O objetivo é compreender como representar e tratar erros de forma adequada,
diferenciando problemas relacionados aos argumentos, ao estado dos objetos
e às regras específicas do negócio.

---
### Aula 10 — Testes Unitários

Nesta aula foi introduzido o desenvolvimento de testes automatizados para
validar o comportamento das classes e regras de negócio do sistema.

**Conteúdos trabalhados:**

- Testes unitários
- JUnit 5
- Configuração de testes com Maven
- Estrutura `src/test/java`
- `@BeforeEach`
- `@DisplayName`
- `assertThrows`
- Testes de comportamentos válidos
- Testes de cenários inválidos
- Validação de exceções
- Testes das regras de negócio

Os testes foram aplicados inicialmente às classes `Produto`, `Cliente` e
`ItemPedido`, garantindo que seus comportamentos e validações fossem
verificados automaticamente.

---
## Evolução dos conteúdos

O desenvolvimento das aulas acompanha a evolução do próprio sistema:

**Encapsulamento → Validação → Abstração → Herança → Polimorfismo → Composição → Regras de negócio → Exceções**