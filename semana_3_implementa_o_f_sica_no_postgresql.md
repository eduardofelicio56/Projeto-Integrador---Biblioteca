# Projeto Integrador — Entrega 3 (Semana 3)

*Nov 25, 2026 · @Eduardo*

Implementação física do Sistema de biblioteca no PostgreSQL (Supabase): **10 tabelas**, **24 restrições de integridade** além das chaves primárias e estrangeiras (10 `UNIQUE` e 14 `CHECK`), **11 chaves estrangeiras**, **6 índices próprios**, **1 view** e **1 gatilho de restrição**. Os arquivos da entrega são `01_criacao.sql`, `04_testes.sql`, o DER revisado e este documento, que também responde à devolutiva da Semana 2.

---

## 1. Identificação do grupo e cenário

- **Disciplina:** Fundamentos de Banco de Dados
- **Projeto:** Projeto Integrador (30 pontos) — Entrega 3 (7,5 pontos)
- **Cenário:** Cenário 1 — Sistema de biblioteca (Biblioteca Comunitária Ler Mais)
- **Integrantes do grupo:** Eduardo Felicio, Sanderson Arantes, Júlio Cesar

---

## 2. Resposta à devolutiva da Semana 2

| Observação do professor | Decisão adotada | Onde está no banco |
| --- | --- | --- |
| Garantir que a reserva atendida esteja ligada a um empréstimo do mesmo leitor e do mesmo livro | Chave estrangeira composta `(id_emprestimo, id_leitor, id_livro)` de `reserva` para `emprestimo`, mais um `CHECK` que liga a situação `ATENDIDA` à existência do empréstimo e um `UNIQUE` em `id_emprestimo` | `fk_reserva_emprestimo`, `ck_reserva_atendida`, `uq_reserva_emprestimo` (testes 12 a 15) |
| Manter a situação do exemplar consistente com os empréstimos ativos | A disponibilidade deixa de ser armazenada. A coluna `situacao` guarda só o estado físico (`ATIVO`, `EM_MANUTENCAO` ou `BAIXADO`); `EMPRESTADO` ou `DISPONIVEL` é calculado por uma view a partir dos empréstimos sem devolução. Um índice único parcial impede dois empréstimos ativos do mesmo exemplar | `vw_exemplar_situacao`, `uq_emprestimo_exemplar_ativo` (testes 2 e 10) |
| Respeitar a regra de que todo livro tem pelo menos um autor | Gatilho de restrição adiado: a verificação ocorre no fim da transação, para permitir inserir o livro e seus autores juntos | `trg_livro_exige_autor`, `trg_livro_autor_minimo` e a função `fn_livro_exige_autor` (testes 16 e 17) |
| Revisar a exclusão ou inativação de livros | Novo atributo `livro.ativo` para inativação lógica. Livros com histórico são inativados e não excluídos; as chaves estrangeiras usam `RESTRICT`, e apenas as ligações com autores são apagadas em cascata | `livro.ativo`, `fk_exemplar_livro`, `fk_reserva_livro`, `fk_livro_autor_livro` (teste 8) |
| Melhorar a legibilidade do DER e verificar o indicador de problema | O DER revisado é escrito em DBML e exportado diretamente do DrawDB, sem elementos da interface. O aviso do painel de problemas é tratado nomeando o índice da chave primária composta e cada chave estrangeira | arquivo `der_revisado.dbml` e imagem exportada (seção 3) |
| Distinguir regras garantidas por restrições do PostgreSQL das que dependem de procedimentos | Quadro de classificação por regra, priorizando mecanismos demonstráveis no Supabase | seção 6 |

---

## 3. Alterações no modelo (DER revisado)

O modelo mantém 10 tabelas. As mudanças em relação ao DER da Semana 2 são estas:

- **`livro`** — novo atributo `ativo` (verdadeiro ou falso), usado para inativar o livro sem apagá-lo.
- **`exemplar`** — a coluna `situacao` passa a representar apenas o estado físico (`ATIVO`, `EM_MANUTENCAO` ou `BAIXADO`). Disponibilidade é informação derivada dos empréstimos.
- **`emprestimo`** — novo atributo `id_livro`, uma redundância controlada: ele repete o livro do exemplar para permitir a validação da reserva atendida. A chave estrangeira composta `(id_exemplar, id_livro)` para `exemplar` impede que o valor divirja do livro do exemplar.
- **`reserva`** — o atributo `id_emprestimo` é opcional e só é preenchido quando a reserva é atendida.
- **Chaves candidatas auxiliares** — `(id_exemplar, id_livro)` em `exemplar` e `(id_emprestimo, id_leitor, id_livro)` em `emprestimo`, necessárias para as chaves estrangeiras compostas.

> *[Conferir com o DER entregue na Semana 2 e ajustar esta lista se algum desses itens já existia.]*

**DER revisado:**
> *[inserir aqui a imagem exportada diretamente do DrawDB]*

O DrawDB não representa chaves estrangeiras compostas, então no diagrama elas aparecem como ligações simples (`emprestimo` para `exemplar` e `reserva` para `emprestimo`). No banco, as duas são compostas, como descrito na seção 5.

---

## 4. Tipos de dados e convenções

- **Chaves primárias:** `bigint` com identidade automática (`generated always as identity`).
- **Textos:** `varchar` com tamanho definido por campo.
- **Datas:** `date`, pois as regras de empréstimo e reserva são contadas em dias.
- **Números pequenos** (ano de publicação, edição, ordem de autoria): `smallint`.
- **Indicador de inativação do livro:** `boolean`.
- **Nomes das restrições:** prefixos `pk_`, `uq_`, `ck_` e `fk_`; gatilhos com `trg_` e índices com `idx_`. Nomear cada restrição facilita ler as mensagens de erro e documentar os testes.
- **Segurança no Supabase:** RLS habilitado nas 10 tabelas, como orienta a Aula 02 para tabelas criadas por SQL.

---

## 5. Descrição das tabelas, chaves e restrições

Siglas da coluna de restrições: **PK** chave primária, **UQ** unicidade, **CK** restrição `CHECK`, **FK** chave estrangeira. Os nomes e as regras de cada restrição estão no catálogo ao final desta seção.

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
| `uq_reserva_emprestimo` | `reserva` | UNIQUE | Um empréstimo atende no máximo uma reserva |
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
| `ck_reserva_atendida` | `reserva` | CHECK | A reserva é `ATENDIDA` se, e somente se, tem empréstimo vinculado |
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

---

## 6. Regras de integridade: restrições do PostgreSQL e procedimentos

A tabela classifica cada regra pelo mecanismo que a garante. A grande maioria é garantida por restrições declarativas do próprio PostgreSQL, que podem ser demonstradas no Supabase com os testes da seção 9. Apenas uma regra depende de um procedimento (gatilho), e duas ficam com a aplicação.

| Regra | Mecanismo | Categoria |
| --- | --- | --- |
| RN01 — CPF único do leitor | `uq_leitor_cpf` e `ck_leitor_cpf` | Restrição declarativa |
| RN02 — ISBN único | `uq_livro_isbn` | Restrição declarativa |
| RN03 — Livro com vários autores e autor com vários livros | Tabela `livro_autor` com chave primária composta | Restrição declarativa |
| RN04 — Todo exemplar pertence a um livro | `fk_exemplar_livro` e `NOT NULL` em `id_livro` | Restrição declarativa |
| RN05 — Tombo único e situação definida | `uq_exemplar_tombo` e `ck_exemplar_situacao` | Restrição declarativa |
| RN06 — Empréstimo de leitor e exemplar existentes, com histórico preservado | `fk_emprestimo_leitor`, `fk_emprestimo_exemplar_livro` e `ON DELETE RESTRICT` | Restrição declarativa |
| RN07 — Um único empréstimo ativo por exemplar | `uq_emprestimo_exemplar_ativo` | Índice único parcial (declarativo) |
| RN08 — Datas coerentes no empréstimo | `ck_emprestimo_prevista` e `ck_emprestimo_devolucao` | Restrição declarativa |
| RN09 — Atraso | Calculado por consulta (data prevista menor que a data atual e devolução nula); não é armazenado | Informação derivada |
| RN10 — Reserva com situação definida | `ck_reserva_situacao` | Restrição declarativa |
| Reserva atendida do mesmo leitor e do mesmo livro | `fk_reserva_emprestimo`, `ck_reserva_atendida` e `uq_reserva_emprestimo` | Restrição declarativa |
| Disponibilidade do exemplar | `vw_exemplar_situacao` | Informação derivada (view) |
| Todo livro tem pelo menos um autor | `trg_livro_exige_autor`, `trg_livro_autor_minimo` e `fn_livro_exige_autor` | Procedimento (gatilho de restrição adiado) |
| RN10 — Reserva só quando não há exemplar disponível | A aplicação consulta `vw_exemplar_situacao` antes de reservar | Aplicação |
| Exemplar só pode ser emprestado se a situação física for ATIVO | Verificação da aplicação no momento do empréstimo | Aplicação |

**Como cadastrar um livro com o gatilho ativo:** o livro e pelo menos um autor devem ser inseridos na mesma instrução ou transação, porque a verificação ocorre no fim dela. Exemplo:

```sql
with novo as (
  insert into livro (titulo, isbn, id_categoria, id_editora)
  values ('Título', 'ISBN-EXEMPLO', 1, 1)
  returning id_livro
)
insert into livro_autor (id_livro, id_autor, ordem_autoria)
select id_livro, 1, 1 from novo;
```

---

## 7. Comportamento diante da exclusão de registros

| Relação | ON DELETE | Justificativa |
| --- | --- | --- |
| `livro` para `categoria` e para `editora` | `RESTRICT` | Categoria ou editora em uso não pode ser apagada |
| `livro_autor` para `livro` | `CASCADE` | A ligação não faz sentido sem o livro; apagar um livro apaga apenas suas ligações |
| `livro_autor` para `autor` | `RESTRICT` | Um autor ligado a livros não é apagado, o que evitaria deixar um livro sem autor |
| `exemplar` para `livro` | `RESTRICT` | Preserva os exemplares e o histórico de empréstimos |
| `emprestimo` para `leitor`, `exemplar` e `funcionario` | `RESTRICT` | Preserva o histórico de empréstimos (RN06) |
| `reserva` para `leitor`, `livro` e `emprestimo` | `RESTRICT` | Preserva o histórico de reservas |

**Política adotada.** Livros, leitores, funcionários e exemplares que já tiveram movimentação não são excluídos: livros recebem `ativo` igual a `false`; leitores e funcionários recebem situação `INATIVO`; exemplares recebem a situação `BAIXADO`. A exclusão física só é possível para registros sem histórico, e o banco bloqueia as demais tentativas (teste 8).

---

## 8. Índices

| Índice | Tabela e colunas | Justificativa |
| --- | --- | --- |
| `uq_emprestimo_exemplar_ativo` | `emprestimo (id_exemplar)`, apenas onde `data_devolucao` é nula | Garante a RN07 e acelera a busca do empréstimo ativo de um exemplar |
| `idx_emprestimo_leitor` | `emprestimo (id_leitor)` | RF08, histórico de empréstimos do leitor. O PostgreSQL não cria índice automático para chave estrangeira |
| `idx_emprestimo_em_aberto_prevista` | `emprestimo (data_prevista_devolucao)`, apenas onde `data_devolucao` é nula | Pergunta gerencial 2, empréstimos em atraso: indexa só os não devolvidos, que são poucos perto do histórico |
| `idx_exemplar_livro` | `exemplar (id_livro)` | Pergunta gerencial 4, exemplares por livro, e junções entre livro e exemplar |
| `idx_livro_autor_autor` | `livro_autor (id_autor)` | RF03, livros de um autor. A chave primária composta só atende buscas que começam pelo livro |
| `idx_reserva_livro_ativa` | `reserva (id_livro)`, apenas onde `situacao` é `ATIVA` | Pergunta gerencial 5, reservas ativas por livro |

Os índices criados automaticamente pelas chaves primárias e pelas restrições `UNIQUE` já cobrem as buscas por `cpf`, `isbn` e `codigo_tombo`.

---

## 9. Testes de integridade

O arquivo `04_testes.sql` executa 17 testes: 2 operações válidas, que não podem ser bloqueadas, e 15 tentativas inválidas. Cada teste roda em um subbloco que sempre termina em erro, ou o erro esperado da restrição, ou um erro forçado após uma operação aceita, e o PostgreSQL desfaz tudo o que o teste inseriu (`ROLLBACK`). A última linha do resultado confirma que a quantidade de registros nas tabelas não mudou. Preencha a coluna de resultado obtido com a captura do SQL Editor do Supabase.

| # | Operação testada | Mecanismo | Resultado esperado | Resultado obtido |
| --- | --- | --- | --- | --- |
| 1 | Reserva atendida do mesmo leitor e do mesmo livro do empréstimo | `fk_reserva_emprestimo` | Aceita | |
| 2 | Devolução libera o exemplar para novo empréstimo | `uq_emprestimo_exemplar_ativo` | Aceita | |
| 3 | Leitor com CPF já cadastrado | `uq_leitor_cpf` | Rejeitada (`23505`) | |
| 4 | Leitor com CPF de 3 dígitos | `ck_leitor_cpf` | Rejeitada (`23514`) | |
| 5 | Leitor sem nome | `NOT NULL` em `nome` | Rejeitada (`23502`) | |
| 6 | Reserva com situação fora do domínio | `ck_reserva_situacao` | Rejeitada (`23514`) | |
| 7 | Exemplar de um livro inexistente | `fk_exemplar_livro` | Rejeitada (`23503`) | |
| 8 | Excluir livro que possui exemplares | `fk_exemplar_livro` com `RESTRICT` | Rejeitada (`23503`) | |
| 9 | Data prevista anterior à data do empréstimo | `ck_emprestimo_prevista` | Rejeitada (`23514`) | |
| 10 | Dois empréstimos ativos do mesmo exemplar | `uq_emprestimo_exemplar_ativo` | Rejeitada (`23505`) | |
| 11 | Empréstimo com `id_livro` diferente do livro do exemplar | `fk_emprestimo_exemplar_livro` | Rejeitada (`23503`) | |
| 12 | Reserva atendida por empréstimo de outro leitor | `fk_reserva_emprestimo` | Rejeitada (`23503`) | |
| 13 | Reserva atendida por empréstimo de outro livro | `fk_reserva_emprestimo` | Rejeitada (`23503`) | |
| 14 | Reserva `ATENDIDA` sem empréstimo vinculado | `ck_reserva_atendida` | Rejeitada (`23514`) | |
| 15 | Dois atendimentos para o mesmo empréstimo | `uq_reserva_emprestimo` | Rejeitada (`23505`) | |
| 16 | Livro cadastrado sem autor | `trg_livro_exige_autor` | Rejeitada (`23514`) | |
| 17 | Remoção do único autor de um livro | `trg_livro_autor_minimo` | Rejeitada (`23514`) | |

Nos testes 16 e 17, a mensagem informa a restrição `trg_livro_exige_autor`, nome definido dentro da função `fn_livro_exige_autor`, usada pelos dois gatilhos.

---

## 10. Evidências da estrutura criada no Supabase

Capturas de tela a anexar à entrega:
- O **Table Editor** listando as 10 tabelas.
- O **Schema Visualizer** mostrando as relações.
- O **SQL Editor** com a mensagem de sucesso do `01_criacao.sql`.
- O resultado do `04_testes.sql`, com os 17 testes e a linha final de verificação.
- O resultado das consultas de catálogo abaixo:

```sql
-- tabelas criadas
select table_name
from information_schema.tables
where table_schema = 'public'
  and table_type = 'BASE TABLE'
order by 1;

-- restrições
select conrelid::regclass as tabela, conname, contype
from pg_constraint
where connamespace = 'public'::regnamespace
order by 1, 3, 2;

-- índices
select tablename, indexname
from pg_indexes
where schemaname = 'public'
order by 1, 2;
```

---

## 11. Arquivos da entrega

- `01_criacao.sql` — criação das tabelas, restrições, índices, view, gatilho e RLS.
- `04_testes.sql` — testes de integridade (versão da Semana 3).
- `der_revisado.dbml` e a imagem do DER exportada do DrawDB.
- Este documento e as capturas de tela da seção 10.

---

## 12. Referências

- Aula 03 — Processo de Projeto de Banco de Dados (projeto físico, restrições, normalização e dicionário de dados). Prof. Dr. Gustavo Prado.
- Estudo Orientado — Projeto de Banco de Dados: Sistema de Passagens Aéreas (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK` e testes de integridade).
- Aula 02 — Abstração, esquema, instância, metadados, tipos de bancos e perfis profissionais (catálogo, `information_schema` e RLS).
- Estudo Guiado — SQL e CRUD no cenário de Passagens Aéreas (transações com `BEGIN` e `ROLLBACK`).
- Documentação oficial do PostgreSQL (restrições, índices parciais e gatilhos de restrição) e do Supabase (SQL Editor e Row Level Security).