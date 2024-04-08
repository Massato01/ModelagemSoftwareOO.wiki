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
4. Aluna faz a autenticação.
5. Bibliotecária registra o empréstimo do livro no sistema.
```

#### Fluxo Alternativo

```
1. Aluna não encontra o livro desejado no catálogo da biblioteca.
2. Aluna busca por outro livro.
3. Aluna localiza o livro na prateleira.
4. Aluna leva o livro até a recepção.
5. Aluna faz a autenticação.
6. Bibliotecária registra o empréstimo do livro no sistema.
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
1. Bibliotecária inicializa o cadastro no sistema.
2. Bibliotecária solicita as informações da aluna
3. Aluna insere suas informações.
4. Sistema verifica as informações inseridas.
5. Sistema confirma o cadastro.
```

#### Fluxo Alternativo

```
5. Se a aluna já possuir cadastro
- 5.1. Sistema alertará sobre o cadastro existente.
- 5.2. Bibliotecária apenas confirma o cadastro da aluna no sistema.
```

---

| Identificação | UC_03 - Renovação de aluguel |
|------------|-----------|
| Função | Renova no sistema o tempo de aluguel |
| Atores | Bibliotecária, Aluna e Banco |
| Prioridade | Não Essencial |
| Pré-condição | Ter um aluguel de livro em andamento |
| Pós-condição | Sistema estende o prazo de empréstimo do livro |


#### Fluxo Principal

```
1. Aluna solicita a renovação do aluguel do livro.
2. Aluna faz a autenticação.
3. Bibliotecária aciona a renovação.
4. Bibliotecária estende o prazo de empréstimo no sistema.
```

#### Fluxo Alternativo

```
1. Aluna não devolve o livro.
2. Aluna é notificada para pagar uma multa pelo banco
3. Aluna retorna o livro
4. Aluna paga a multa
5. Banco envia o comprovante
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
3. Aluna é informada sobre o dano e a necessidade de ter que arcar com o custo de reparo ou substituição do livro.
4. Aluna realiza o pagamento.
5. Bibliotecária inicia o processo de reparo ou substituição do livro.
```

---
| Identificação | UC_05 - Cadastro de Livro |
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
4. Sistema verifica as informações inseridas.
5. Sistema confirma o cadastro do livro.
```

#### Fluxo Alternativo

```
4. Livro já está cadastrado no sistema.
- 4.1. Sistema alertará sobre o cadastro do livro já existente.
- 4.2. Sistema mostrará a quantidade disponível.
- 4.3. Bibliotecária guarda o livro em estoque.
```

---

| Identificação | UC_06 - Consulta de Livro |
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
2. Livro aparece indisponível no sistema.
```
---