---

| Identificação | UC_01 - Solicitação de livro |
|------------|-----------|
| Função | Solicita um ou mais livros na biblioteca |
| Atores | Bibliotecária e Aluna |
| Prioridade | Essencial |
| Pré-condição | O usuário deve estar cadastrado no sistema da biblioteca |
| Pós-condição | Sistema guarda informações sobre o empréstimo |


#### Fluxo Principal

```
1. Aluna busca pelo livro desejado no catálogo da biblioteca.
2. Aluna localiza o livro na prateleira.
3. Aluna leva o livro até a recepção.
4. Bibliotecária registra o empréstimo do livro no sistema.
```

#### Fluxo Alternativo

```
1. Aluna não encontra o livro desejado no catálogo da biblioteca.
2. Aluna busca por outro livro.
3. Aluna localiza o livro na prateleira.
4. Aluna leva o livro até a recepção.
5. Bibliotecária registra o empréstimo do livro no sistema.
```

---
| Identificação | UC_02 -  Cadastro de aluno |
|------------|-----------|
| Função | Cadastrar o aluno caso necessário |
| Atores | Bibliotecária e Aluna |
| Prioridade | Essencial |
| Pré-condição | Não ter cadastro ativo |
| Pós-condição | O sistema registra informações de cadastro do solicitante |


#### Fluxo Principal

```
1. Bibliotecária verifica se a Aluna já possui cadastro no sistema.
2. Se a Aluna não possuir cadastro, a bibliotecária realiza o cadastro dela no sistema.
```

#### Fluxo Alternativo

```
1. Aluna já possui cadastro no sistema.
```

---

| Identificação | UC_03 - Renovação de aluguel |
|------------|-----------|
| Função | Renova no sistema o tempo de aluguel |
| Atores | Bibliotecária e Aluna |
| Prioridade | Não Essencial |
| Pré-condição | Ter um aluguel de livro em andamento |
| Pós-condição | Sistema estende o prazo de empréstimo do livro |


#### Fluxo Principal

```
1. Aluna solicita a renovação do aluguel do livro.
2. Bibliotecária estende o prazo de empréstimo no sistema.
```

#### Fluxo Alternativo

```
1. Aluna não retorna o livro.
2. Aluna é notificada para pagar uma multa
3. Aluna retorna o livro
4. Aluna paga a multa
```

---

| Identificação | UC_04 - Devolução de livro |
|------------|-----------|
| Função | Devolve o livro para a prateleira |
| Atores | Bibliotecária, Aluna e Banco |
| Prioridade | Essencial |
| Pré-condição | Ter um empréstimo ativo |
| Pós-condição | Sistema registra livro como disponível novamente |


#### Fluxo Principal

```
1. Aluna devolve o livro na recepção.
2. Bibliotecária verifica se a devolução está dentro do prazo.
3. Bibliotecária registra a devolução do livro no sistema.
```

### Fluxo Alternativo

```
1. Aluna devolve o livro danificado na recepção.
2. Bibliotecária registra o livro como danificado no sistema.
3. Aluna é informada sobre o dano e a possibilidade de ter que arcar com o custo de reparo ou substituição do livro.
4. Se a aluna concordar em arcar com o custo, a bibliotecária registra o custo no sistema.
5. Aluna realiza o pagamento.
6. Bibliotecária inicia o processo de reparo ou substituição do livro.
```

---

| Identificação | UC_05 - Pagamento de multa |
|------------|-----------|
| Função | Paga a multa de atraso caso necessário |
| Atores | Bibliotecária, Aluna e Banco |
| Prioridade | Não essencial |
| Pré-condição | Ter um empréstimo vencido |
| Pós-condição | Sistema registra isenção de multa |


#### Fluxo Principal

```
1. Bibliotecária verifica se há multa a ser paga devido à devolução fora do prazo.
2. Se houver multa, a bibliotecária aciona o pagamento.
3. Bibliotecária registra a devolução do livro no sistema.
```

#### Fluxo Alternativo

```
1. Aluna não consegue efetuar o pagamento da multa.
2. Banco aumenta tempo limite se estende para um novo prazo.
3. Aluna paga a multa no novo prazo.
```

---
| Identificação | UC_06 - Cadastro de Livro |
|------------|-----------|
| Função | Catalóga livro ao sistema da biblioteca |
| Atores | Bibliotecária |
| Prioridade | Essencial |
| Pré-condição | Ter um book sem cadastro |
| Pós-condição | Livro é catalogado no sistema, e disponibilizado para emprestimo |


#### Fluxo Principal

```
1. Bibliotecária solicita o cadastro de um novo livro no sistema.
2. Sistema solicita as informações necessárias sobre o livro.
3. Bibliotecária insere as informações do livro no sistema.
4. Sistema confirma o cadastro do livro.
```

#### Fluxo Alternativo

```
1. Livro já está cadastrado no sistema.
```

---

| Identificação | UC_07 - Consulta de Livro |
|------------|-----------|
| Função | Consultar um livro |
| Atores | Bibliotecária |
| Prioridade | Essencial |
| Pré-condição | Ter permissão de acesso ao sistema |
| Pós-condição | Sistema exibe informações sobre a busca |


#### Fluxo Principal

```
1. Bibliotecária solicita a busca de um livro no sistema.
2. Sistema solicita palavras-chave sobre o livro a ser buscado.
3. Bibliotecária insere as palavras-chave do livro.
4. Sistema exibe as informações sobre o livro buscado.
```

#### Fluxo Alternativo

```
1. Livro não é reconhecido pelo sistema.
2. Bibliotecária cadastra o livro no sistema.
3. Livro aparece disponível no sistema.
```
---