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
1. Aluna busca por um livro
2. Aluna pega um livro na prateleira
3. Aluna leva na recepção
4. Bibliotecária registra o aluguel do livro
```

#### Fluxo Alternativo

```
1.a Livro não encontrado
1.b Retorna ao passo 2 do Fluxo Principal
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
1. Bibliotecária verifica se a Aluna já é cadastrada
2. Bibliotecária faz o cadastro da Aluna no sistema
```

#### Fluxo Alternativo

```
1.a Aluno não cadastrado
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
1. Aluna leva o livro na recepção
2. Bibliotecária registra a extensão do aluguel
```

#### Fluxo Alternativo

```
1.a Devolução pendente/atrasada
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
1. Aluna leva o livro na recepção
2. Bibliotecária analisa se a devolução está no prazo
3. Bibliotecária registra a devolução
```

#### Fluxo Alternativo

```
1.a Devolução fora do prazo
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
1. Bibliotecária analisa se a devolução está no prazo
2. Bibliotecária aciona taxa de multa
3. Bibliotecária registra a devolução
```

#### Fluxo Alternativo

```
1.a Falha no pagamento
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
1. Bibliotecária solicita cadastro de livro
2. Sistema solicita informações de livro
3. Bibliotecária insere informações de livro
4. Sistema guarda informações sobre o livro
```

#### Fluxo Alternativo

```
3.a Livro já cadastrado
3.b Retorna ao passo 2 do Fluxo Principal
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
1. Ator solicita busca de um livro.
2. Sistema solicita palavras-chave sobre o livro a ser buscado.
3. Ator insere nome palavras-chave do livro a ser buscado.
4. Sistema exibe informações sobre o livro buscado.
```

#### Fluxo Alternativo

```
1.a Livro não cadastrado
```
---