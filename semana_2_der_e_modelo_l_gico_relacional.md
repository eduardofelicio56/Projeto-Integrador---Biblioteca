# PROJETO INTEGRADOR — BANCO DE DADOS

**Entrega 2 · Semana 2 — DER e modelo lógico relacional**  
**Cenário 1: Sistema de biblioteca**

---

## 1. Identificação do grupo

| Campo | Descrição |
| --- | --- |
| **Disciplina** | Fundamentos de Banco de Dados |
| **Projeto** | Projeto Integrador (30 pontos) — Entrega 2 (Semana 2) |
| **Cenário** | Cenário 1 — Sistema de biblioteca (Biblioteca Comunitária Ler Mais) |
| **Integrantes do grupo** | Eduardo Felicio, Sanderson Arantes, Júlio Cesar |
| **Ferramenta de modelagem** | DrawDB |
| **Data da entrega** | |

---

## 2. Revisão das entidades da Semana 1

As entidades da Semana 1 foram revisadas e transformadas nas tabelas abaixo. O modelo final tem 10 tabelas, incluindo 1 associativa (`livro_autor`), e atende aos requisitos e às regras de negócio da Semana 1 revisada.

**Quadro 1 – Das entidades da Semana 1 às tabelas do modelo**

| Entidade (Semana 1) | Tabela | Ajuste feito na Semana 2 |
| --- | --- | --- |
| Leitor | `leitor` | Mantida; ganhou `data_nascimento`, `endereco` e `nome_responsavel` (RN16). |
| Livro | `livro` | Categoria e editora deixaram de ser textos e passaram a ser chaves estrangeiras. |
| Categoria | `categoria` | Nova, vinda da revisão da Semana 1; evita o mesmo assunto escrito de formas diferentes. |
| Editora | `editora` | Nova, vinda da revisão da Semana 1; mesma justificativa de categoria. |
| Autor | `autor` | Mantida (`nome` e `nacionalidade`). |
| Livro_Autor | `livro_autor` | A entidade associativa virou tabela, com chave primária composta e a ordem de autoria. |
| Exemplar | `exemplar` | Mantida; a FK `id_livro` é obrigatória (RN04). |
| Funcionário | `funcionario` | Nova; registra empréstimos e devoluções (RN17) e define o perfil de acesso (RN21). |
| Empréstimo | `emprestimo` | Duas FKs para `funcionario` (empréstimo e devolução) e o atributo `qtd_renovacoes`. |
| Reserva | `reserva` | FK opcional `id_emprestimo`, que liga a reserva atendida ao empréstimo gerado (RN19). |

*Fonte: elaborado pelos autores (2026).*

---

## 3. Diagrama entidade-relacionamento (DER)

**Figura 1 – DER do sistema da Biblioteca Comunitária Ler Mais**

![DER do sistema da Biblioteca Comunitária Ler Mais](./images/der_semana2.png)

> *Nota: substitua o caminho `./images/der_semana2.png` pela imagem exportada do DER no seu repositório.*

*Fonte: elaborado pelos autores (2026).*

---

## 4. Cardinalidades e relacionamentos

As cardinalidades usam a notação `(mínimo, máximo)` e indicam a participação da tabela citada: `0` significa participação opcional, `1` significa obrigatória e `N` significa vários. Há 11 relacionamentos `1:N` e 1 relacionamento `1:1`; o relacionamento `N:N` entre `livro` e `autor` foi resolvido pela tabela `livro_autor` (Seção 6).

**Quadro 2 – Relacionamentos e cardinalidades**

| Nº | Tabelas | Tipo | Participação | Leitura |
| --- | --- | --- | --- | --- |
| 1 | `categoria` – `livro` | 1:N | `categoria` (0,N) · `livro` (1,1) | Uma categoria classifica vários livros; todo livro tem exatamente uma categoria. |
| 2 | `editora` – `livro` | 1:N | `editora` (0,N) · `livro` (1,1) | Uma editora publica vários livros; todo livro tem exatamente uma editora. |
| 3 | `livro` – `livro_autor` | 1:N | `livro` (1,N) · `livro_autor` (1,1) | Todo livro tem ao menos um autor associado. |
| 4 | `autor` – `livro_autor` | 1:N | `autor` (0,N) · `livro_autor` (1,1) | Um autor pode existir antes de ter livro associado. |
| 5 | `livro` – `exemplar` | 1:N | `livro` (0,N) · `exemplar` (1,1) | Um livro tem vários exemplares; todo exemplar é de um único livro (RN04). |
| 6 | `leitor` – `emprestimo` | 1:N | `leitor` (0,N) · `emprestimo` (1,1) | Um leitor faz vários empréstimos; cada empréstimo é de um único leitor (RN06). |
| 7 | `exemplar` – `emprestimo` | 1:N | `exemplar` (0,N) · `emprestimo` (1,1) | Um exemplar é emprestado várias vezes ao longo do tempo, mas cada empréstimo é de um único exemplar. |
| 8 | `funcionario` – `emprestimo` *(registra o empréstimo)* | 1:N | `funcionario` (0,N) · `emprestimo` (1,1) | Todo empréstimo é registrado por um funcionário (RN17). |
| 9 | `funcionario` – `emprestimo` *(registra a devolução)* | 1:N | `funcionario` (0,N) · `emprestimo` (0,1) | O funcionário da devolução só existe depois que o exemplar volta. |
| 10 | `leitor` – `reserva` | 1:N | `leitor` (0,N) · `reserva` (1,1) | Um leitor faz várias reservas; cada reserva é de um único leitor. |
| 11 | `livro` – `reserva` | 1:N | `livro` (0,N) · `reserva` (1,1) | A reserva é de um livro (título), e não de um exemplar (RN10). |
| 12 | `reserva` – `emprestimo` | 1:1 | `reserva` (0,1) · `emprestimo` (0,1) | Uma reserva atendida gera no máximo um empréstimo, e um empréstimo vem de no máximo uma reserva (RN19). |

*Fonte: elaborado pelos autores (2026).*

---

## 5. Modelo lógico relacional

O modelo foi escrito em tipos do PostgreSQL e pode ser adaptado a outro SGBD. Os nomes seguem um padrão único: minúsculas, sem acento, no singular, com chaves primárias `id_<tabela>` e chaves estrangeiras com o nome da chave referenciada. O Quadro 13 lista as chaves estrangeiras.

### 5.1 Tabelas, atributos e chaves

**Quadro 3 – Tabela `leitor`: pessoa cadastrada que pega livros e faz reservas**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_leitor` | `SERIAL` | PK | Gerado automaticamente. |
| `nome_completo` | `VARCHAR(120)` | | NOT NULL. |
| `cpf` | `CHAR(11)` | | NOT NULL, UNIQUE (RN01). |
| `data_nascimento` | `DATE` | | NOT NULL. |
| `email` | `VARCHAR(120)` | | Opcional. |
| `telefone` | `VARCHAR(20)` | | Opcional. |
| `endereco` | `VARCHAR(200)` | | Opcional. |
| `nome_responsavel` | `VARCHAR(120)` | | Obrigatório para menores de 18 anos (RN16). |
| `data_cadastro` | `DATE` | | NOT NULL, padrão: data atual. |
| `situacao` | `VARCHAR(10)` | | NOT NULL, CHECK em (`'ativo'`, `'inativo'`). |

*Fonte: elaborado pelos autores (2026).*

**Quadro 4 – Tabela `categoria`: assunto ou gênero do livro**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_categoria` | `SERIAL` | PK | Gerado automaticamente. |
| `nome` | `VARCHAR(60)` | | NOT NULL, UNIQUE. |
| `descricao` | `VARCHAR(200)` | | Opcional. |

*Fonte: elaborado pelos autores (2026).*

**Quadro 5 – Tabela `editora`: empresa que publica o livro**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_editora` | `SERIAL` | PK | Gerado automaticamente. |
| `nome` | `VARCHAR(100)` | | NOT NULL, UNIQUE. |

*Fonte: elaborado pelos autores (2026).*

**Quadro 6 – Tabela `livro`: obra do acervo, independentemente do número de cópias**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_livro` | `SERIAL` | PK | Gerado automaticamente. |
| `titulo` | `VARCHAR(200)` | | NOT NULL. |
| `isbn` | `VARCHAR(17)` | | NOT NULL, UNIQUE (RN02). |
| `ano_publicacao` | `SMALLINT` | | Opcional. |
| `edicao` | `SMALLINT` | | Opcional. |
| `id_categoria` | `INTEGER` | FK | NOT NULL; referencia `categoria`. |
| `id_editora` | `INTEGER` | FK | NOT NULL; referencia `editora`. |

*Fonte: elaborado pelos autores (2026).*

**Quadro 7 – Tabela `autor`: pessoa que escreveu obras do acervo**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_autor` | `SERIAL` | PK | Gerado automaticamente. |
| `nome` | `VARCHAR(120)` | | NOT NULL. |
| `nacionalidade` | `VARCHAR(60)` | | Opcional. |

*Fonte: elaborado pelos autores (2026).*

**Quadro 8 – Tabela `livro_autor`: tabela associativa entre livro e autor (relacionamento N:N)**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_livro` | `INTEGER` | PK, FK | Referencia `livro`. |
| `id_autor` | `INTEGER` | PK, FK | Referencia `autor`. |
| `ordem_autoria` | `SMALLINT` | | NOT NULL, CHECK (`ordem_autoria >= 1`); UNIQUE com `id_livro`. |

*Fonte: elaborado pelos autores (2026).*

**Quadro 9 – Tabela `exemplar`: cópia física de um livro**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_exemplar` | `SERIAL` | PK | Gerado automaticamente. |
| `codigo_tombo` | `VARCHAR(20)` | | NOT NULL, UNIQUE (RN05). |
| `id_livro` | `INTEGER` | FK | NOT NULL; referencia `livro` (RN04). |
| `estado_conservacao` | `VARCHAR(15)` | | NOT NULL (por exemplo: bom, regular, ruim). |
| `situacao` | `VARCHAR(15)` | | NOT NULL, CHECK em (`'disponivel'`, `'emprestado'`, `'manutencao'`, `'baixado'`). |
| `data_aquisicao` | `DATE` | | Opcional. |
| `localizacao` | `VARCHAR(40)` | | Opcional (posição na estante). |

*Fonte: elaborado pelos autores (2026).*

**Quadro 10 – Tabela `funcionario`: pessoa que opera o sistema**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_funcionario` | `SERIAL` | PK | Gerado automaticamente. |
| `nome` | `VARCHAR(120)` | | NOT NULL. |
| `cpf` | `CHAR(11)` | | NOT NULL, UNIQUE. |
| `perfil` | `VARCHAR(15)` | | NOT NULL, CHECK em (`'bibliotecario'`, `'gestor'`) (RN21). |
| `login` | `VARCHAR(30)` | | NOT NULL, UNIQUE. |
| `senha_hash` | `VARCHAR(255)` | | NOT NULL; guarda só o resumo (hash) da senha. |
| `situacao` | `VARCHAR(10)` | | NOT NULL, CHECK em (`'ativo'`, `'inativo'`). |

*Fonte: elaborado pelos autores (2026).*

**Quadro 11 – Tabela `emprestimo`: retirada de um exemplar por um leitor**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_emprestimo` | `BIGSERIAL` | PK | Gerado automaticamente. |
| `id_leitor` | `INTEGER` | FK | NOT NULL; referencia `leitor`. |
| `id_exemplar` | `INTEGER` | FK | NOT NULL; referencia `exemplar`. |
| `id_func_emprestimo` | `INTEGER` | FK | NOT NULL; referencia `funcionario` (RN17). |
| `id_func_devolucao` | `INTEGER` | FK | Nulo até a devolução; referencia `funcionario`. |
| `data_emprestimo` | `DATE` | | NOT NULL. |
| `data_prevista_devolucao` | `DATE` | | NOT NULL, CHECK (`> data_emprestimo`) (RN08). |
| `data_devolucao` | `DATE` | | Nulo enquanto ativo; CHECK (`>= data_emprestimo`) (RN08). |
| `qtd_renovacoes` | `SMALLINT` | | NOT NULL, padrão 0, CHECK entre 0 e 2 (RN12). |

*Fonte: elaborado pelos autores (2026).*

**Quadro 12 – Tabela `reserva`: pedido de um leitor por um livro sem exemplar disponível**

| Atributo | Tipo | Chave | Restrições e observações |
| --- | --- | --- | --- |
| `id_reserva` | `SERIAL` | PK | Gerado automaticamente. |
| `id_leitor` | `INTEGER` | FK | NOT NULL; referencia `leitor`. |
| `id_livro` | `INTEGER` | FK | NOT NULL; referencia `livro`. |
| `id_emprestimo` | `BIGINT` | FK | Nulo até a reserva ser atendida; UNIQUE (relacionamento 1:1, RN19). |
| `data_hora_reserva` | `TIMESTAMP` | | NOT NULL; define a fila (RN15). |
| `data_aviso` | `DATE` | | Preenchida quando o leitor é avisado (RN14). |
| `data_limite_retirada` | `DATE` | | Prazo de 3 dias após o aviso (RN14). |
| `situacao` | `VARCHAR(10)` | | NOT NULL, CHECK em (`'ativa'`, `'atendida'`, `'cancelada'`, `'expirada'`). |

*Fonte: elaborado pelos autores (2026).*

### 5.2 Chaves estrangeiras

Todas as chaves estrangeiras usam `ON DELETE RESTRICT`, para preservar o histórico (RN06 e RN20).

**Quadro 13 – Chaves estrangeiras**

| Tabela | Chave estrangeira | Referencia | Obrigatória? |
| --- | --- | --- | --- |
| `livro` | `id_categoria` | `categoria (id_categoria)` | Sim |
| `livro` | `id_editora` | `editora (id_editora)` | Sim |
| `livro_autor` | `id_livro` | `livro (id_livro)` | Sim (também PK) |
| `livro_autor` | `id_autor` | `autor (id_autor)` | Sim (também PK) |
| `exemplar` | `id_livro` | `livro (id_livro)` | Sim |
| `emprestimo` | `id_leitor` | `leitor (id_leitor)` | Sim |
| `emprestimo` | `id_exemplar` | `exemplar (id_exemplar)` | Sim |
| `emprestimo` | `id_func_emprestimo` | `funcionario (id_funcionario)` | Sim |
| `emprestimo` | `id_func_devolucao` | `funcionario (id_funcionario)` | Não (preenchida na devolução) |
| `reserva` | `id_leitor` | `leitor (id_leitor)` | Sim |
| `reserva` | `id_livro` | `livro (id_livro)` | Sim |
| `reserva` | `id_emprestimo` | `emprestimo (id_emprestimo)` | Não (preenchida ao atender); UNIQUE |

*Fonte: elaborado pelos autores (2026).*

### 5.3 Regras da Semana 1 garantidas pelo modelo

**Quadro 14 – Como o modelo atende às regras de negócio**

| Regra | Mecanismo no modelo |
| --- | --- |
| **RN01** | `cpf CHAR(11) NOT NULL UNIQUE` em `leitor`. |
| **RN02** | `isbn UNIQUE` em `livro`; `titulo`, `id_categoria` e `id_editora` `NOT NULL`. |
| **RN03** | Tabela associativa `livro_autor`, com PK composta (`id_livro`, `id_autor`). |
| **RN04** | `exemplar.id_livro NOT NULL`, com FK para `livro`. |
| **RN05** | `codigo_tombo UNIQUE` e `CHECK` na `situacao` do exemplar. |
| **RN06, RN20** | FKs obrigatórias em `emprestimo` e `ON DELETE RESTRICT` em todas as FKs; leitor, livro e exemplar com histórico são inativados ou baixados, nunca excluídos. |
| **RN07** | Índice único parcial em `emprestimo (id_exemplar)` onde `data_devolucao` é nula: só um empréstimo ativo por exemplar. A situação "disponível" é conferida pela aplicação (UC18). |
| **RN08** | `CHECK (data_prevista_devolucao > data_emprestimo)` e `CHECK (data_devolucao >= data_emprestimo)`. |
| **RN09, RN18** | Atraso não é armazenado: é calculado por consulta (`data_devolucao` nula e `data_prevista_devolucao` menor que a data atual). Não existe tabela de multa. |
| **RN10** | `CHECK` na `situacao` da reserva e índice único parcial em `reserva (id_leitor, id_livro)` onde `situacao = 'ativa'`. "Só reservar sem exemplar disponível" é conferido pela aplicação (UC18). |
| **RN11, RN13** | Dependem de contagem e do estado atual do leitor; tratadas por gatilho (trigger) ou pela aplicação (UC17). |
| **RN12** | `CHECK` em `qtd_renovacoes` (0 a 2); prazo de 14 dias aplicado pela aplicação. |
| **RN14, RN15** | Colunas `data_aviso` e `data_limite_retirada`; fila por `ORDER BY data_hora_reserva`; expiração feita pelo Agendador (UC21). |
| **RN16** | Coluna `nome_responsavel`; obrigatoriedade para menores verificada por gatilho ou pela aplicação. |
| **RN17** | `id_func_emprestimo NOT NULL` e `id_func_devolucao` preenchida na devolução. |
| **RN19** | `reserva.id_emprestimo` com FK e `UNIQUE`. |
| **RN21** | `CHECK` em `funcionario.perfil` e `login UNIQUE`. |

*Fonte: elaborado pelos autores (2026).*

---

## 6. Justificativa da resolução dos relacionamentos N:N

- **Livro × Autor.** Um livro tem vários autores e um autor escreve vários livros (RN03). Um relacionamento N:N não pode ser representado diretamente no modelo relacional, então foi criada a tabela associativa `livro_autor`, com chave primária composta (`id_livro`, `id_autor`) e duas chaves estrangeiras. A ordem de autoria é atributo do relacionamento, e não do livro nem do autor, por isso fica nessa tabela. Sem ela, seria preciso repetir o livro para cada autor (redundância) ou criar colunas `autor1`, `autor2` (limite fixo e quebra da 1FN).
- **Leitor × Exemplar.** Ao longo do tempo, um leitor pega vários exemplares e um exemplar passa por vários leitores. Esse N:N é resolvido pela tabela `emprestimo`, que tem atributos próprios (datas e renovações). Ela usa chave primária própria (`id_emprestimo`), e não a composta (`id_leitor`, `id_exemplar`), porque o mesmo leitor pode pegar o mesmo exemplar mais de uma vez, e o histórico deve ser preservado (RN06).
- **Leitor × Livro.** Um leitor reserva vários livros e um livro é reservado por vários leitores. A tabela `reserva` resolve esse N:N, também com chave própria, pois o mesmo leitor pode reservar o mesmo livro de novo depois que a reserva expira ou é cancelada (RN10).
- **Relacionamento 1:1 (reserva e empréstimo).** A chave estrangeira `id_emprestimo` ficou em `reserva`, porque a reserva existe antes do empréstimo e só é ligada a ele quando atendida (RN19). A restrição `UNIQUE` garante que um empréstimo venha de, no máximo, uma reserva.

---

## 7. Decisões de normalização

O modelo foi revisado até a 3ª Forma Normal. Em `leitor`, `funcionario` e `livro`, as únicas dependências vêm da chave primária ou de chaves candidatas (`cpf`, `isbn`), o que também satisfaz a Forma Normal de Boyce-Codd.

**Quadro 15 – Decisões de normalização**

| Item | Decisão no modelo | Problema evitado |
| --- | --- | --- |
| **1FN** | Todos os atributos são atômicos e não há grupos repetidos. Os autores saíram de `livro` para `livro_autor`, em vez de colunas `autor1`, `autor2`. O endereço ficou como um único texto, pois os requisitos não pedem busca por rua ou bairro. | Número fixo de autores por livro e dificuldade de buscar por autor. |
| **2FN** | Só `livro_autor` tem PK composta, e `ordem_autoria` depende da chave inteira (livro e autor). As demais tabelas têm PK simples, então não há dependência parcial. | Atributo que depende de só uma parte da chave. |
| **3FN** | `categoria` e `editora` foram separadas de `livro`, porque o nome da categoria dependeria de `id_categoria`, e não de `id_livro` (dependência transitiva). Dados do livro ficam em `livro` (não em `exemplar`), e dados do leitor e do funcionário ficam em suas tabelas (não em `emprestimo`). | Atualização: renomear uma editora mexeria em muitas linhas, e grafias diferentes seriam possíveis. Inclusão: não dava para cadastrar categoria sem livro. Exclusão: apagar o último livro perderia a categoria. |
| **Dados derivados** | Atraso, dias de atraso e quantidade de exemplares disponíveis por livro não são armazenados; são calculados por consulta. | Valor desatualizado em relação às datas. |
| **Exceção consciente** | `exemplar.situacao` poderia ser deduzida do empréstimo ativo, mas foi mantida para agilizar a consulta de disponibilidade. Ela é atualizada na mesma transação do empréstimo e da devolução (RF05 e RF06). | Risco de divergência, controlado pela transação. |

*Fonte: elaborado pelos autores (2026).*

---

## 8. Correções realizadas após o feedback da Semana 1

**Quadro 16 – Correções feitas**

| Nº | Ponto corrigido | Como foi tratado |
| --- | --- | --- |
| 1 | Regras de negócio incompletas (limite de empréstimos, prazo, renovação, fila de reservas, leitor em atraso). | Criadas as regras RN11 a RN21 e os requisitos RF09 a RF12 na Semana 1 revisada; o modelo as atende (Quadro 14). |
| 2 | Ligação entre reserva e empréstimo estava indefinida. | Criado o relacionamento 1:1 por meio de `reserva.id_emprestimo` (`UNIQUE`, opcional), conforme a RN19. |
| 3 | Categoria e editora eram atributos de texto em `Livro`, sujeitos a grafias diferentes. | Viraram as tabelas `categoria` e `editora`, ligadas por FK. |
| 4 | Não havia registro de quem opera o sistema. | Criada a tabela `funcionario`, com duas FKs em `emprestimo` (empréstimo e devolução). |
| 5 | O atributo situação do exemplar repete uma informação do empréstimo. | Mantido de forma consciente e justificado na normalização (Seção 7). |
| 6 | Nacionalidade do autor não tinha requisito. | Incluída no RF03 e na tabela `autor`. |
| 7 | Perguntas gerenciais eram poucas. | Ampliadas para 8; todas podem ser respondidas com junções entre as tabelas do modelo. |

*Fonte: elaborado pelos autores (2026).*