# Projeto Integrador — Banco de Dados

**Entrega 1 · Semana 1 — Levantamento de requisitos e análise do problema · Cenário 1: Sistema de biblioteca**

---

## 1. Identificação do grupo e cenário escolhido

- **Disciplina:** Fundamentos de Banco de Dados
- **Projeto:** Projeto Integrador (30 pontos) — Entrega 1 (6 pontos)
- **Cenário escolhido:** Cenário 1 — Sistema de biblioteca
- **Integrantes do grupo:** Eduardo Felicio, Sanderson Arantes, Júlio Cesar
- **Data da entrega:** 12/11/2026

---

## 2. Contextualização e descrição do problema

**A organização.** A Biblioteca Comunitária Ler Mais é uma biblioteca fictícia de médio porte, mantida por uma associação de bairro e aberta ao público em geral. Seu acervo reúne cerca de cinco mil exemplares de literatura, livros didáticos e obras de referência, e atende leitores de todas as idades mediante cadastro gratuito.

**O problema.** Hoje, o controle do acervo e dos empréstimos é feito em planilhas e fichas de papel. Isso gera problemas recorrentes: o mesmo livro é cadastrado mais de uma vez com grafias diferentes; não há como saber com segurança qual exemplar está disponível na estante; um mesmo exemplar pode ser emprestado a duas pessoas por falha de anotação; o histórico de empréstimos de um leitor depende de procurar ficha por ficha; e os atrasos só são percebidos quando alguém folheia as fichas manualmente. Livros com mais de um autor e leitores que desejam reservar um título indisponível também são mal representados nas planilhas.

**O que o banco de dados deverá resolver.** O banco deverá centralizar, de forma organizada e sem redundâncias, os dados do acervo, dos leitores e da circulação das obras, fazendo com que as regras da biblioteca sejam respeitadas pelo próprio sistema e permitindo responder rapidamente às perguntas da gestão.

**Informações que precisam ser armazenadas:**
- Dados dos leitores cadastrados e a situação de seu cadastro.
- Dados dos livros (título, ISBN, editora, ano, edição e categoria) e de seus autores, incluindo livros com mais de um autor e autores com mais de um livro.
- Os exemplares físicos de cada livro, com identificação própria e situação atual.
- Os empréstimos realizados: quem levou, qual exemplar, quando, até quando e quando devolveu.
- As reservas de livros feitas pelos leitores e a situação de cada uma.

---

## 3. Requisitos funcionais

- **RF01** — O sistema deverá permitir cadastrar, consultar e atualizar leitores, com nome, CPF, contato e situação do cadastro.
- **RF02** — O sistema deverá permitir cadastrar livros (título, ISBN, editora, ano, edição e categoria) e consultá-los por título, autor ou categoria.
- **RF03** — O sistema deverá permitir cadastrar autores e associar um ou mais autores a cada livro, bem como consultar os livros de um determinado autor.
- **RF04** — O sistema deverá permitir registrar os exemplares físicos de cada livro, com código de tombo, estado de conservação e situação.
- **RF05** — O sistema deverá permitir registrar o empréstimo de um exemplar a um leitor, informando a data do empréstimo e a data prevista de devolução.
- **RF06** — O sistema deverá permitir registrar a devolução de um exemplar, informando a data efetiva e atualizando a sua disponibilidade.
- **RF07** — O sistema deverá permitir registrar reservas de livros feitas por leitores e acompanhar a situação de cada reserva (ativa, atendida, cancelada ou expirada).
- **RF08** — O sistema deverá permitir consultar o histórico de empréstimos de cada leitor e gerar informações gerenciais sobre o acervo, como livros emprestados, empréstimos em atraso e livros mais emprestados.

---

## 4. Regras de negócio

- **RN01** — Todo leitor deve ser identificado por um CPF, e não pode haver dois leitores cadastrados com o mesmo CPF.
- **RN02** — Todo livro deve possuir título e ISBN, e dois livros diferentes não podem ter o mesmo ISBN.
- **RN03** — Um livro pode possuir vários autores, e um autor pode participar de vários livros.
- **RN04** — Um livro pode possuir vários exemplares, e todo exemplar pertence a exatamente um livro.
- **RN05** — Todo exemplar deve possuir um código de tombo único na biblioteca e uma situação definida (disponível, emprestado, em manutenção ou baixado).
- **RN06** — Todo empréstimo deve estar vinculado a um único leitor cadastrado e a um único exemplar existente; um leitor pode realizar vários empréstimos ao longo do tempo, e o histórico deve ser preservado mesmo após a devolução.
- **RN07** — Um exemplar não pode estar em dois empréstimos ativos simultaneamente; é considerado ativo o empréstimo que ainda não teve a devolução registrada.
- **RN08** — A data prevista de devolução deve ser posterior à data do empréstimo, e a data efetiva de devolução, quando informada, não pode ser anterior à data do empréstimo.
- **RN09** — Um empréstimo está em atraso quando a data prevista de devolução já passou e o exemplar ainda não foi devolvido.
- **RN10** — Toda reserva deve ser feita por um leitor cadastrado para um livro (título), só pode ser registrada quando não houver exemplar disponível e deve ter uma situação definida (ativa, atendida, cancelada ou expirada).

---

## 5. Entidades e atributos (lista preliminar)

Lista inicial, a partir das entidades sugeridas no cenário e ajustada às regras acima. Chaves, tipos de dados, relacionamentos e cardinalidades serão definidos na Semana 2.

- **Leitor** — pessoa cadastrada que pode pegar livros emprestados e fazer reservas.
  - *Atributos:* nome completo, CPF, e-mail, telefone, data de cadastro e situação do cadastro (ativo ou inativo).
- **Livro** — obra do acervo, independentemente da quantidade de cópias físicas.
  - *Atributos:* título, ISBN, editora, ano de publicação, edição e categoria.
- **Autor** — pessoa que escreveu uma ou mais obras do acervo.
  - *Atributos:* nome e nacionalidade.
- **Livro_Autor** — entidade associativa que liga cada livro aos seus autores, pois um livro pode ter vários autores e um autor pode ter vários livros.
  - *Atributos:* ordem de autoria (indica quem consta como primeiro autor, segundo autor e assim por diante).
- **Exemplar** — cópia física de um livro, que é o item efetivamente emprestado.
  - *Atributos:* código de tombo, estado de conservação, situação (disponível, emprestado, em manutenção ou baixado), data de aquisição e localização na estante.
- **Empréstimo** — retirada de um exemplar por um leitor.
  - *Atributos:* data do empréstimo, data prevista de devolução e data efetiva de devolução.
  - *Observação:* o atraso e a quantidade de dias de atraso podem ser calculados a partir das datas (RN09), por isso não serão armazenados como atributos.
- **Reserva** — pedido de um leitor para ser atendido quando um livro voltar a ter exemplar disponível.
  - *Atributos:* data da reserva, data limite da reserva e situação (ativa, atendida, cancelada ou expirada).

---

## 6. Perguntas gerenciais

Perguntas que o banco deverá responder posteriormente por meio de consultas SQL:

1. Quais livros estão emprestados neste momento e com quais leitores? *(entidades envolvidas: Livro, Exemplar, Empréstimo, Leitor)*
2. Quais leitores possuem empréstimos em atraso e há quantos dias? *(Leitor, Empréstimo, Exemplar, Livro)*
3. Quais são os livros mais emprestados? *(Livro, Exemplar, Empréstimo)*
4. Quantos exemplares cada livro possui e quantos estão disponíveis agora? *(Livro, Exemplar)*
5. Quais livros possuem reservas ativas e quantas? *(Livro, Reserva)*