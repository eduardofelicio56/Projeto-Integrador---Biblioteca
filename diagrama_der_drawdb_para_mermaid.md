# Diagrama Entidade-Relacionamento (DER) — Sistema de Biblioteca

Representação em **Mermaid** do diagrama criado no DrawDB para o banco de dados da **Biblioteca Comunitária Ler Mais** (PostgreSQL / Supabase). O GitHub renderiza este bloco automaticamente.

```mermaid
erDiagram
    categoria ||--o{ livro : "fk_livro_categoria"
    editora ||--o{ livro : "fk_livro_editora"
    livro ||--|{ livro_autor : "fk_livro_autor_livro"
    autor ||--o{ livro_autor : "fk_livro_autor_autor"
    livro ||--o{ exemplar : "fk_exemplar_livro"
    leitor ||--o{ emprestimo : "fk_emprestimo_leitor"
    exemplar ||--o{ emprestimo : "fk_emprestimo_exemplar"
    funcionario ||--o{ emprestimo : "fk_emprestimo_funcionario"
    leitor ||--o{ reserva : "fk_reserva_leitor"
    livro ||--o{ reserva : "fk_reserva_livro"
    emprestimo |o--o| reserva : "fk_reserva_emprestimo"

    categoria {
        BIGINT id_categoria PK
        VARCHAR(60) nome UK
    }

    editora {
        BIGINT id_editora PK
        VARCHAR(100) nome UK
    }

    funcionario {
        BIGINT id_funcionario PK
        VARCHAR(120) nome
        VARCHAR(11) cpf UK
        VARCHAR(60) cargo
        VARCHAR(120) email "Opcional"
        VARCHAR(10) situacao
    }

    leitor {
        BIGINT id_leitor PK
        VARCHAR(120) nome
        VARCHAR(11) cpf UK
        VARCHAR(120) email "Opcional"
        VARCHAR(20) telefone "Opcional"
        DATE data_cadastro
        VARCHAR(10) situacao
    }

    autor {
        BIGINT id_autor PK
        VARCHAR(120) nome
        VARCHAR(60) nacionalidade "Opcional"
    }

    livro {
        BIGINT id_livro PK
        VARCHAR(200) titulo
        VARCHAR(20) isbn UK
        SMALLINT ano_publicacao "Opcional"
        SMALLINT edicao "Opcional"
        BIGINT id_categoria FK
        BIGINT id_editora FK
        BOOLEAN ativo
    }

    livro_autor {
        BIGINT id_livro PK, FK
        BIGINT id_autor PK, FK
        SMALLINT ordem_autoria "Opcional"
    }

    exemplar {
        BIGINT id_exemplar PK
        VARCHAR(20) codigo_tombo UK
        VARCHAR(10) estado_conservacao
        VARCHAR(15) situacao
        DATE data_aquisicao "Opcional"
        VARCHAR(60) localizacao "Opcional"
        BIGINT id_livro FK
    }

    emprestimo {
        BIGINT id_emprestimo PK
        DATE data_emprestimo
        DATE data_prevista_devolucao
        DATE data_devolucao "Opcional"
        BIGINT id_leitor FK
        BIGINT id_exemplar FK
        BIGINT id_livro FK
        BIGINT id_funcionario FK
    }

    reserva {
        BIGINT id_reserva PK
        DATE data_reserva
        DATE data_limite
        VARCHAR(10) situacao
        BIGINT id_leitor FK
        BIGINT id_livro FK
        BIGINT id_emprestimo FK, UK "Opcional"
    }
```

## Observações sobre o diagrama

- **Chaves estrangeiras compostas:** Assim como no DrawDB, as ligações `fk_emprestimo_exemplar` e `fk_reserva_emprestimo` aparecem de forma simplificada no diagrama visual, mas no PostgreSQL são implementadas como chaves estrangeiras compostas:
  - `emprestimo (id_exemplar, id_livro)` → `exemplar (id_exemplar, id_livro)`
  - `reserva (id_emprestimo, id_leitor, id_livro)` → `emprestimo (id_emprestimo, id_leitor, id_livro)`
- **Campos opcionais:** Atributos marcados com `"Opcional"` correspondem aos campos que aceitam `NULL` no diagrama original (indicados por `?` no DrawDB).