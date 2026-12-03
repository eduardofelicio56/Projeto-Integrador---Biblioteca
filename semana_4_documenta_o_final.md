# Projeto Integrador — Documentação final

Documentação final do banco de dados do **Sistema de biblioteca (Biblioteca Comunitária Ler Mais)**: requisitos, regras de negócio, DER, modelo relacional e dicionário de dados, atualizados para a implementação entregue, com 10 tabelas no PostgreSQL (Supabase).

**Integrantes do grupo:** Eduardo Felicio, Sanderson Arantes, Júlio Cesar

---

## 1. Requisitos funcionais

- **RF01** — Cadastrar, consultar e atualizar leitores, com nome, CPF, contato e situação do cadastro.
- **RF02** — Cadastrar livros (título, ISBN, ano, edição, categoria e editora) e consultá-los por título, autor ou categoria.
- **RF03** — Cadastrar autores e associar um ou mais autores a cada livro, consultando os livros de um autor.
- **RF04** — Registrar os exemplares físicos de cada livro, com código de tombo, estado de conservação e situação.
- **RF05** — Registrar o empréstimo de um exemplar a um leitor, com a data do empréstimo, a data prevista de devolução e o funcionário que o registrou.
- **RF06** — Registrar a devolução de um exemplar, informando a data efetiva.
- **RF07** — Registrar reservas de livros e acompanhar sua situação (ativa, atendida, cancelada ou expirada), vinculando a reserva atendida ao empréstimo que a atendeu.
- **RF08** — Consultar o histórico de empréstimos de cada leitor e gerar informações gerenciais: livros emprestados, empréstimos em atraso, livros mais emprestados, disponibilidade de exemplares e reservas ativas.
- **RF09** — Manter os cadastros de apoio: categorias, editoras e funcionários, além da inativação de livros, leitores e funcionários sem apagar o histórico.

---

## 2. Regras de negócio

- **RN01** — Todo leitor é identificado por um CPF, e não há dois leitores com o mesmo CPF.
- **RN02** — Todo livro possui título e ISBN, e dois livros não podem ter o mesmo ISBN.
- **RN03** — Um livro pode ter vários autores e um autor pode participar de vários livros; todo livro tem pelo menos um autor.
- **RN04** — Um livro pode ter vários exemplares, e todo exemplar pertence a exatamente um livro.
- **RN05** — Todo exemplar possui um código de tombo único e uma situação física definida (ativo, em manutenção ou baixado); sua disponibilidade para empréstimo é determinada pelos empréstimos registrados.
- **RN06** — Todo empréstimo está vinculado a um único leitor, a um único exemplar e ao funcionário que o registrou; o histórico é preservado mesmo após a devolução.
- **RN07** — Um exemplar não pode estar em dois empréstimos ativos ao mesmo tempo; é ativo o empréstimo sem devolução registrada.
- **RN08** — A data prevista de devolução é posterior à data do empréstimo, e a data efetiva de devolução, quando informada, não é anterior à data do empréstimo.
- **RN09** — Um empréstimo está em atraso quando a data prevista de devolução já passou e o exemplar ainda não foi devolvido.
- **RN10** — Toda reserva é feita por um leitor cadastrado para um livro, só pode ser registrada quando não houver exemplar disponível e tem situação definida (ativa, atendida, cancelada ou expirada).
- **RN11** — Uma reserva atendida está vinculada a um empréstimo do mesmo leitor e do mesmo livro, e um empréstimo atende no máximo uma reserva.
- **RN12** — Livros, leitores, funcionários e exemplares que já tiveram movimentação não são excluídos: são inativados (livro com `ativo` falso, leitor e funcionário com situação `INATIVO`, exemplar `BAIXADO`).

---

## 3. DER e cardinalidades

**DER:**
> *[inserir aqui a imagem do DER exportada diretamente do DrawDB]*

O DrawDB não representa chaves estrangeiras compostas. No diagrama, as ligações de `emprestimo` com `exemplar` e de `reserva` com `emprestimo` aparecem como ligações simples; no banco, as duas são compostas (seção 4).

As cardinalidades seguem o formato `(mínimo, máximo)` e indicam quantas vezes uma ocorrência da entidade participa do relacionamento.

| Relacionamento | Tipo | Cardinalidades | Chave estrangeira |
| --- | --- | --- | --- |
| Categoria — Livro | 1:N | Categoria (0,N) · Livro (1,1) | `livro.id_categoria` |
| Editora — Livro | 1:N | Editora (0,N) · Livro (1,1) | `livro.id_editora` |
| Livro — Autor | N:N | Livro (1,N) · Autor (0,N) | tabela `livro_autor` |
| Livro — Exemplar | 1:N | Livro (0,N) · Exemplar (1,1) | `exemplar.id_livro` |
| Leitor — Empréstimo | 1:N | Leitor (0,N) · Empréstimo (1,1) | `emprestimo.id_leitor` |
| Exemplar — Empréstimo | 1:N | Exemplar (0,N) · Empréstimo (1,1) | `emprestimo (id_exemplar, id_livro)` |
| Funcionário — Empréstimo | 1:N | Funcionário (0,N) · Empréstimo (1,1) | `emprestimo.id_funcionario` |
| Leitor — Reserva | 1:N | Leitor (0,N) · Reserva (1,1) | `reserva.id_leitor` |
| Livro — Reserva | 1:N | Livro (0,N) · Reserva (1,1) | `reserva.id_livro` |
| Empréstimo — Reserva | 1:1 opcional | Empréstimo (0,1) · Reserva (0,1) | `reserva (id_emprestimo, id_leitor, id_livro)` |

O relacionamento N:N entre Livro e Autor é resolvido pela tabela associativa `livro_autor`, com chave primária composta `(id_livro, id_autor)`. A exigência de que todo livro tenha pelo menos um autor (mínimo 1) não é garantida por chaves estrangeiras e é tratada por um gatilho de restrição adiado.

---

## 4. Modelo relacional

Notação: **PK** chave primária, **FK** chave estrangeira, **UQ** valor único.

```text
CATEGORIA(id_categoria PK, nome UQ)
EDITORA(id_editora PK, nome UQ)
FUNCIONARIO(id_funcionario PK, nome, cpf UQ, cargo, email, situacao)
LEITOR(id_leitor PK, nome, cpf UQ, email, telefone, data_cadastro, situacao)
AUTOR(id_autor PK, nome, nacionalidade)
LIVRO(id_livro PK, titulo, isbn UQ, ano_publicacao, edicao, ativo, id_categoria FK, id_editora FK)
LIVRO_AUTOR(id_livro PK/FK, id_autor PK/FK, ordem_autoria)
EXEMPLAR(id_exemplar PK, codigo_tombo UQ, estado_conservacao, situacao, data_aquisicao, localizacao, id_livro FK)
EMPRESTIMO(id_emprestimo PK, data_emprestimo, data_prevista_devolucao, data_devolucao, id_leitor FK, id_exemplar FK, id_livro FK, id_funcionario FK)
RESERVA(id_reserva PK, data_reserva, data_limite, situacao, id_leitor FK, id_livro FK, id_emprestimo FK UQ)
```

**Chaves estrangeiras compostas.** Em `emprestimo`, `(id_exemplar, id_livro)` referencia `exemplar(id_exemplar, id_livro)`, o que impede que `id_livro` divirja do livro do exemplar (redundância controlada). Em `reserva`, `(id_emprestimo, id_leitor, id_livro)` referencia `emprestimo(id_emprestimo, id_leitor, id_livro)`, garantindo que a reserva atendida esteja ligada a um empréstimo do mesmo leitor e do mesmo livro. A verificação não ocorre quando `id_emprestimo` é nulo.

**Informações derivadas, não armazenadas.** O atraso de um empréstimo (RN09) e a disponibilidade de um exemplar (view `vw_exemplar_situacao`) são calculados a partir das datas e dos empréstimos sem devolução.

---

## 5. Dicionário de dados

Siglas da coluna de restrições: **PK** chave primária, **UQ** unicidade, **CK** restrição `CHECK`, **FK** chave estrangeira. Os nomes e as regras das restrições estão no catálogo ao final.

### `categoria`
Categorias (assuntos) dos livros do acervo.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_categoria` | `bigint` | sim | identidade (automático) | PK |
| `nome` | `varchar(60)` | sim | | UQ |

### `editora`
Editoras dos livros.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_editora` | `bigint` | sim | identidade (automático) | PK |
| `nome` | `varchar(100)` | sim | | UQ |

### `funcionario`
Funcionários que registram empréstimos.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_funcionario` | `bigint` | sim | identidade (automático) | PK |
| `nome` | `varchar(120)` | sim | | |
| `cpf` | `varchar(11)` | sim | | UQ, CK |
| `cargo` | `varchar(60)` | sim | | |
| `email` | `varchar(120)` | não | | |
| `situacao` | `varchar(10)` | sim | `ATIVO` | CK |

### `leitor`
Leitores cadastrados na biblioteca.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_leitor` | `bigint` | sim | identidade (automático) | PK |
| `nome` | `varchar(120)` | sim | | |
| `cpf` | `varchar(11)` | sim | | UQ, CK |
| `email` | `varchar(120)` | não | | |
| `telefone` | `varchar(20)` | não | | |
| `data_cadastro` | `date` | sim | data atual | |
| `situacao` | `varchar(10)` | sim | `ATIVO` | CK |

### `autor`
Autores das obras.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_autor` | `bigint` | sim | identidade (automático) | PK |
| `nome` | `varchar(120)` | sim | | |
| `nacionalidade` | `varchar(60)` | não | | |

### `livro`
Obras do acervo (título); as cópias físicas ficam em `exemplar`.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_livro` | `bigint` | sim | identidade (automático) | PK |
| `titulo` | `varchar(200)` | sim | | |
| `isbn` | `varchar(20)` | sim | | UQ |
| `ano_publicacao` | `smallint` | não | | CK |
| `edicao` | `smallint` | não | | CK |
| `id_categoria` | `bigint` | sim | | FK para `categoria` |
| `id_editora` | `bigint` | sim | | FK para `editora` |
| `ativo` | `boolean` | sim | `true` | |

### `livro_autor`
Tabela associativa do relacionamento N:N entre `livro` e `autor`.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_livro` | `bigint` | sim | | PK composta, UQ composta, FK para `livro` |
| `id_autor` | `bigint` | sim | | PK composta, FK para `autor` |
| `ordem_autoria` | `smallint` | não | | CK, UQ composta |

### `exemplar`
Cópia física de um livro, o item efetivamente emprestado.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_exemplar` | `bigint` | sim | identidade (automático) | PK, UQ composta |
| `codigo_tombo` | `varchar(20)` | sim | | UQ |
| `estado_conservacao` | `varchar(10)` | sim | `BOM` | CK |
| `situacao` | `varchar(15)` | sim | `ATIVO` | CK |
| `data_aquisicao` | `date` | não | | |
| `localizacao` | `varchar(60)` | não | | |
| `id_livro` | `bigint` | sim | | UQ composta, FK para `livro` |

### `emprestimo`
Retirada de um exemplar por um leitor; o histórico é preservado.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_emprestimo` | `bigint` | sim | identidade (automático) | PK, UQ composta |
| `data_emprestimo` | `date` | sim | data atual | CK |
| `data_prevista_devolucao` | `date` | sim | | CK |
| `data_devolucao` | `date` | não | | CK |
| `id_leitor` | `bigint` | sim | | UQ composta, FK para `leitor` |
| `id_exemplar` | `bigint` | sim | | FK composta para `exemplar` |
| `id_livro` | `bigint` | sim | | UQ composta, FK composta para `exemplar` |
| `id_funcionario` | `bigint` | sim | | FK para `funcionario` |

### `reserva`
Pedido de um leitor por um livro sem exemplar disponível.

| Coluna | Tipo | Obrigatório | Padrão | Chave / restrição |
| --- | --- | --- | --- | --- |
| `id_reserva` | `bigint` | sim | identidade (automático) | PK |
| `data_reserva` | `date` | sim | data atual | CK |
| `data_limite` | `date` | sim | | CK |
| `situacao` | `varchar(10)` | sim | `ATIVA` | CK |
| `id_leitor` | `bigint` | sim | | FK para `leitor`, FK composta para `emprestimo` |
| `id_livro` | `bigint` | sim | | FK para `livro`, FK composta para `emprestimo` |
| `id_emprestimo` | `bigint` | não | | UQ, CK, FK composta para `emprestimo` |

### Catálogo de restrições

| Nome | Tabela | Tipo | O que garante |
| --- | --- | --- | --- |
| `uq_categoria_nome` | `categoria` | UNIQUE | O nome da categoria não se repete |
| `uq_editora_nome` | `editora` | UNIQUE | O nome da editora não se repete |
| `uq_funcionario_cpf` | `funcionario` | UNIQUE | Um CPF identifica um único funcionário |
| `uq_leitor_cpf` | `leitor` | UNIQUE | Um CPF identifica um único leitor (RN01) |
| `uq_livro_isbn` | `livro` | UNIQUE | O ISBN não se repete entre livros (RN02) |
| `uq_livro_autor_ordem` | `livro_autor` | UNIQUE | Dois autores do mesmo livro não ocupam a mesma ordem de autoria |
| `uq_exemplar_tombo` | `exemplar` | UNIQUE | O código de tombo é único na biblioteca (RN05) |
| `uq_exemplar_id_livro` | `exemplar` | UNIQUE | Chave candidata `(id_exemplar, id_livro)`, usada pela FK composta de `emprestimo` |
| `uq_emprestimo_leitor_livro` | `emprestimo` | UNIQUE | Chave candidata `(id_emprestimo, id_leitor, id_livro)`, usada pela FK composta de `reserva` |
| `uq_reserva_emprestimo` | `reserva` | UNIQUE | Um empréstimo atende no máximo uma reserva (RN11) |
| `ck_funcionario_cpf` | `funcionario` | CHECK | CPF com exatamente 11 dígitos numéricos (valida o formato, não os dígitos verificadores) |
| `ck_funcionario_situacao` | `funcionario` | CHECK | Situação `ATIVO` ou `INATIVO` |
| `ck_leitor_cpf` | `leitor` | CHECK | CPF com exatamente 11 dígitos numéricos |
| `ck_leitor_situacao` | `leitor` | CHECK | Situação `ATIVO` ou `INATIVO` |
| `ck_livro_ano` | `livro` | CHECK | Ano de publicação entre 1000 e 2100, quando informado |
| `ck_livro_edicao` | `livro` | CHECK | Edição maior que zero, quando informada |
| `ck_livro_autor_ordem` | `livro_autor` | CHECK | Ordem de autoria maior que zero, quando informada |
| `ck_exemplar_estado` | `exemplar` | CHECK | Estado `NOVO`, `BOM`, `REGULAR` ou `RUIM` |
| `ck_exemplar_situacao` | `exemplar` | CHECK | Situação física `ATIVO`, `EM_MANUTENCAO` ou `BAIXADO` (RN05) |
| `ck_emprestimo_prevista` | `emprestimo` | CHECK | Data prevista de devolução posterior à data do empréstimo (RN08) |
| `ck_emprestimo_devolucao` | `emprestimo` | CHECK | Data de devolução, quando informada, não anterior à data do empréstimo (RN08) |
| `ck_reserva_situacao` | `reserva` | CHECK | Situação `ATIVA`, `ATENDIDA`, `CANCELADA` ou `EXPIRADA` (RN10) |
| `ck_reserva_limite` | `reserva` | CHECK | Data limite não anterior à data da reserva |
| `ck_reserva_atendida` | `reserva` | CHECK | A reserva é `ATENDIDA` se, e somente se, tem empréstimo vinculado (RN11) |
| `fk_livro_categoria` | `livro` | FK | `id_categoria` referencia `categoria`; `ON DELETE RESTRICT` |
| `fk_livro_editora` | `livro` | FK | `id_editora` referencia `editora`; `ON DELETE RESTRICT` |
| `fk_livro_autor_livro` | `livro_autor` | FK | `id_livro` referencia `livro`; `ON DELETE CASCADE` |
| `fk_livro_autor_autor` | `livro_autor` | FK | `id_autor` referencia `autor`; `ON DELETE RESTRICT` |
| `fk_exemplar_livro` | `exemplar` | FK | `id_livro` referencia `livro`; `ON DELETE RESTRICT` (RN04) |
| `fk_emprestimo_leitor` | `emprestimo` | FK | `id_leitor` referencia `leitor`; `ON DELETE RESTRICT` (RN06) |
| `fk_emprestimo_exemplar_livro` | `emprestimo` | FK composta | `(id_exemplar, id_livro)` referencia `exemplar`; garante que `id_livro` é o livro do exemplar |
| `fk_emprestimo_funcionario` | `emprestimo` | FK | `id_funcionario` referencia `funcionario`; `ON DELETE RESTRICT` |
| `fk_reserva_leitor` | `reserva` | FK | `id_leitor` referencia `leitor`; `ON DELETE RESTRICT` |
| `fk_reserva_livro` | `reserva` | FK | `id_livro` referencia `livro`; `ON DELETE RESTRICT` |
| `fk_reserva_emprestimo` | `reserva` | FK composta | `(id_emprestimo, id_leitor, id_livro)` referencia `emprestimo`; o empréstimo precisa ser do mesmo leitor e do mesmo livro. Não é verificada quando `id_emprestimo` é nulo |

**Objetos adicionais:** a view `vw_exemplar_situacao` (situação atual do exemplar: `DISPONIVEL`, `EMPRESTADO` ou a situação física), o gatilho de restrição `trg_livro_exige_autor` e `trg_livro_autor_minimo` (função `fn_livro_exige_autor`) e 6 índices próprios, entre eles o índice único parcial `uq_emprestimo_exemplar_ativo` (RN07).