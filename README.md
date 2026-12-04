# Projeto Integrador — Banco de Dados da Biblioteca Comunitária Ler Mais

Projeto da disciplina Fundamentos de Banco de Dados — Cenário 1: Sistema de biblioteca..

**Integrantes do grupo:** 
Eduardo Felicio, Sanderson Arantes, Júlio Cesar
## Finalidade do projeto

A Biblioteca Comunitária Ler Mais é uma biblioteca fictícia que controlava acervo e empréstimos em planilhas e fichas de papel. Isso gerava livros duplicados com grafias diferentes, dúvida sobre qual exemplar estava disponível, risco de emprestar o mesmo exemplar a duas pessoas e atrasos descobertos só ao folhear fichas.

Este projeto modela e implementa, em PostgreSQL (Supabase), um banco de dados relacional que centraliza leitores, acervo (livros, autores, categorias, editoras e exemplares), funcionários, empréstimos e reservas, fazendo o próprio banco respeitar as regras da biblioteca.

O banco responde, por consulta SQL, às perguntas da gestão: quais livros estão emprestados e com quem, quais leitores têm atraso, quais são os livros mais emprestados, quantos exemplares cada livro tem e quantos estão disponíveis, e quais livros têm reservas ativas.

## Ferramentas

- PostgreSQL no Supabase (SQL Editor)
- DrawDB (modelagem do DER)

## Estrutura da pasta

```
projeto_banco_de_dados/
├── README.md
├── documentacao/
│   ├── requisitos.pdf
│   ├── regras_de_negocio.pdf
│   ├── der.pdf
│   ├── modelo_relacional.pdf
│   └── dicionario_de_dados.pdf
├── sql/
│   ├── 01_criacao.sql
│   ├── 02_populacao.sql
│   ├── 03_consultas.sql
│   └── 04_testes.sql
└── evidencias/
    └── capturas_de_tela/
```

## Ordem de execução dos scripts

Execute no **SQL Editor do Supabase**, cada arquivo em uma consulta nova e em branco, nesta ordem:

| Ordem | Arquivo | O que faz | Como executar |
|---|---|---|---|
| 1 | `sql/01_criacao.sql` | Cria as 10 tabelas, restrições, índices, a view `vw_exemplar_situacao`, o gatilho de integridade e habilita RLS | Inteiro, uma vez |
| 2 | `sql/02_populacao.sql` | Insere 121 registros fictícios nas 10 tabelas | Inteiro, uma vez |
| 3 | `sql/03_consultas.sql` | 14 consultas SQL (filtros, JOIN, agregação, subconsultas e perguntas gerenciais) | Uma consulta por vez |
| 4 | `sql/04_testes.sql` | 28 testes de integridade e de manipulação, com resultado em uma tabela | Inteiro, uma vez |

**Atenção:** o script de criação deve ser executado antes do script de população. O banco resultante corresponde ao DER e ao modelo relacional entregues em `documentacao/`.

## Observações importantes

- **Os dados são fictícios.** CPFs, e-mails, telefones e ISBNs foram inventados; títulos e autores são obras conhecidas, usadas apenas para dar realismo.
- **Datas relativas:** os empréstimos, reservas e cadastros do `02_populacao.sql` são calculados a partir de `current_date`, então atrasos e prazos continuam coerentes em qualquer dia de execução.
- **Execute `02_populacao.sql` uma única vez.** Para refazer a população, use o comando `truncate` indicado no cabeçalho do próprio arquivo (apaga todos os dados).
- **Consultas:** o SQL Editor mostra apenas o resultado da última instrução, por isso o `03_consultas.sql` deve ser executado uma consulta por vez (selecione o trecho e clique em Run).
- **Testes:** o `04_testes.sql` não deixa registros na base. Cada teste roda em um subbloco que sempre é desfeito (ROLLBACK), e a última linha do resultado confirma que a contagem de registros não mudou.
- **Cadastro de livros:** como todo livro precisa de pelo menos um autor, o livro e o autor devem ser inseridos na mesma transação (exemplo no `02_populacao.sql`).

## Principais regras garantidas pelo banco

- CPF de leitor e ISBN de livro únicos; código de tombo único por exemplar.
- Um exemplar não pode ter dois empréstimos ativos ao mesmo tempo (índice único parcial).
- Datas coerentes: devolução prevista posterior ao empréstimo e devolução não anterior ao empréstimo.
- Reserva atendida precisa estar ligada a um empréstimo do mesmo leitor e do mesmo livro (chave estrangeira composta e CHECK).
- Todo livro tem pelo menos um autor (gatilho de restrição adiado).
- Histórico preservado: leitores, livros, exemplares e funcionários com movimentação não são apagados (chaves estrangeiras com RESTRICT); livros são inativados pelo atributo `ativo`.
- A disponibilidade do exemplar não é armazenada: é calculada pela view `vw_exemplar_situacao`.
