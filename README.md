# Índice

- [Configurando PostgreSQL no Docker](#configurando-postgresql-no-docker)
- [Sequência de estudos](#sequência-de-estudos)
- [Consulta a Dados (DQL)](#laboratório-prático-consulta-a-dados-dql-no-postgresql)
- [Manipulação de Dados (DML) e Tratamento de NULL](#laboratório-prático-manipulação-de-dados-dml-e-tratamento-de-null-no-postgresql-psql)
- [Estruturando os Dados (DDL) e sua Integridade](#laboratório-prático-ddl-e-integridade-no-postgresql)
- [Gerenciamento de Transações (TCL)](#laboratório-prático-gerenciamento-de-transações-tcl-no-postgresql-psql)
- [Controle de Acessos e dados (DCL)](#laboratório-prático-controle-de-acesso-e-dados-dcl-no-postgresql-psql)
- [CREATE VIEW para Exposição Segura de Colunas](#laboratório-prático-create-view-para-exposição-segura-de-colunas-no-postgresql-psql)
- [SQL Avançado](#laboratório-prático-sql-avançado-subconsultas-ctes-views-procedures-e-triggers-no-postgresql-psql)
  - [Consultas Aninhadas](#2-consultas-aninhadas-in-tabela-derivada-escalar-all-any-e-correlacionadas)
  - [CTEs (WITH), Escopo e Recursão (WITH RECURSIVE)](#3-ctes-with-escopo-e-recursão-with-recursive)
  - [VIEW vs. MATERIALIZES VIEW](#4-view-vs-materialized-view)
  - [Stored Procedure com Controle de Fluxo e Transação](#5-stored-procedure-plpgsql-com-controle-de-fluxo-e-transação)
  - [Triggers](#6-triggers-eca-disable--enable-e-drop-trigger) 


# Configurando PostgreSQL no Docker

## 1. Estrutura da pasta do projeto

Crie um diretório dedicado para o ambiente de banco de dados e acesse-o pelo terminal:

```bash
mkdir -p ~/projetos/pg-docker
cd ~/projetos/pg-docker

```

---

## 2. Criar o arquivo `docker-compose.yml`

Crie o arquivo `docker-compose.yml` dentro da pasta do projeto com a configuração do serviço `postgres`, persistência em volume e verificação de saúde (*healthcheck*):

```yaml
services:
  postgres:
    image: postgres:16
    container_name: pg-estudos
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: troque_esta_senha
      POSTGRES_DB: estudos_db
      TZ: America/Sao_Paulo
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d estudos_db"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:

```

> **Atenção:** o volume nomeado `pgdata` guarda os arquivos físicos do banco em `/var/lib/postgresql/data`. Enquanto você não rodar `docker compose down -v`, seus bancos, tabelas e dados permanecem salvos mesmo se o contêiner for parado ou recriado.

### Configurando variável de ambiente

É possível e altamente recomendado utilizar variáveis de ambiente no `docker-compose.yml`. Isso evita deixar senhas, portas ou nomes de bancos fixos no arquivo de configuração e facilita reutilizar o mesmo projeto em diferentes máquinas ou ambientes.

Por padrão, o **Docker Compose** lê automaticamente um arquivo chamado `.env` localizado na mesma pasta do `docker-compose.yml` e substitui expressões como `${NOME_DA_VARIAVEL}` durante a execução.

---

#### 1. Estrutura recomendada de pastas e arquivos

Organize o diretório do projeto separando a configuração do Compose, os valores locais (`.env`), o modelo de exemplo (`.env.example`) e o `.gitignore`:

```text
pg-docker/
├── .env              # Valores reais locais (NÃO versionar no Git)
├── .env.example      # Modelo com nomes das variáveis (versionar no Git)
├── .gitignore        # Garante que o .env não vá para o repositório
└── docker-compose.yml

```

---

#### 2. Criar o `.env.example` e o `.env`

##### Arquivo `.env.example` (seguro para ir ao GitHub como referência)

```env
POSTGRES_IMAGE=postgres:16
POSTGRES_CONTAINER_NAME=pg-estudos
POSTGRES_USER=postgres
POSTGRES_PASSWORD=altere_para_uma_senha_segura
POSTGRES_DB=estudos_db
POSTGRES_PORT=5432
TZ=America/Sao_Paulo
PG_VOLUME_NAME=pgdata

```

##### Arquivo `.env` (copie o exemplo e preencha os valores locais)

```bash
cp .env.example .env

```

Em seguida, edite o `.env` com seus valores reais (ex.: senha local e porta desejada).

---

#### 3. Configurar o `.gitignore`

Para não expor senhas ou configurações locais no GitHub, adicione `.env` ao `.gitignore`:

```gitignore
.env

```

---

#### 4. Usar as variáveis no `docker-compose.yml`

No `docker-compose.yml`, referencie as variáveis com `${VARIAVEL}` e, se quiser, defina valores padrão com `${VARIAVEL:-padrao}` caso alguma variável não esteja definida:

```yaml
services:
  postgres:
    image: ${POSTGRES_IMAGE:-postgres:16}
    container_name: ${POSTGRES_CONTAINER_NAME:-pg-estudos}
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: ${TZ:-America/Sao_Paulo}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - ${PG_VOLUME_NAME:-pgdata}:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:
    name: ${PG_VOLUME_NAME:-pgdata}

```

---

#### 5. Validar e subir o ambiente com `.env`

Antes de subir os contêineres, você pode conferir como o Compose resolveu todas as variáveis:

```bash
# Mostra o YAML final com as variáveis já substituídas
docker compose config

# Sobe o ambiente usando o .env da pasta atual
docker compose up -d

```

> **Observação importante:** o PostgreSQL só aplica `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB` na **primeira inicialização** de um volume vazio. Se você alterar esses valores no `.env` depois de já ter criado o volume, será preciso recriar o volume (ou alterar usuário/senha diretamente via `psql`) para que surtam efeito.

---

## 3. Subir o serviço e verificar o status

Na mesma pasta do `docker-compose.yml`, inicie o contêiner em segundo plano e acompanhe a inicialização:

```bash
# Sobe o contêiner em background
docker compose up -d

# Verifica status e saúde (healthy)
docker compose ps

# Acompanha os logs do PostgreSQL
docker compose logs -f postgres

```

*Verificação:* nos logs, o PostgreSQL deve indicar que o sistema de banco de dados está pronto para aceitar conexões (*database system is ready to accept connections*). Pressione `Ctrl + C` para sair do acompanhamento de logs.

---

## 4. Conectar ao PostgreSQL

### Via terminal dentro do contêiner (`psql`)

```bash
docker compose exec postgres psql -U postgres -d estudos_db

```

Dentro do `psql`, você pode testar comandos básicos e sair com `\q`:

```sql
\l
SELECT version();
\q

```

### Via cliente externo ou aplicação (ex.: DBeaver, pgAdmin, Python/SQLAlchemy)

* **Host:** `localhost` (ou `127.0.0.1`)
* **Porta:** `5432`
* **Banco (`Database`):** `estudos_db`
* **Usuário (`Username`):** `postgres`
* **Senha (`Password`):** a senha definida em `POSTGRES_PASSWORD`

---

## 5. Alternativa rápida com `docker run` (sem Compose)

Caso queira subir um contêiner avulso rapidamente sem criar arquivo `docker-compose.yml`:

```bash
docker volume create pgdata_avulso

docker run -d \
  --name pg-rapido \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=troque_esta_senha \
  -e POSTGRES_DB=estudos_db \
  -p 5432:5432 \
  -v pgdata_avulso:/var/lib/postgresql/data \
  postgres:16

```

---

## 6. Parar, reiniciar e remover o ambiente

```bash
# Para os contêineres mantendo os dados no volume
docker compose stop

# Inicia novamente os contêineres existentes
docker compose start

# Remove contêiner e rede, mantendo o volume 'pgdata'
docker compose down

# CUIDADO: remove contêiner, rede E o volume 'pgdata' (apaga todos os dados do banco)
docker compose down -v

```

# Sequência de Estudos

A sequência mais prática e didática para aprender esses subconjuntos do SQL é: DQL → DML → DDL → TCL → DCL (ou DDL → DML → DQL se você quiser criar sua própria base antes de consultar, mas começar consultando dados prontos costuma acelerar o entendimento inicial).


1. DQL (*Data Query Language*) — Consultas

- Comandos: `SELECT` (com `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`).
- Por que começar aqui: É o que você mais usará no dia a dia (em sistemas, relatórios e análise de dados) e dá feedback imediato sem risco de estragar dados.

2. DML (*Data Manipulation Language*) — Manipulação de dados

- Comandos: `INSERT`, `UPDATE`, `DELETE`.
- Por que vem em seguida: Após saber ler os dados, você aprende a inserir novos registros, atualizar informações e apagar linhas.

3. DDL (Data Definition Language) — Estrutura do banco

- Comandos: `CREATE`, `ALTER`, `DROP`, `TRUNCATE` (e restrições como `PRIMARY KEY`, `FOREIGN KEY`).
- Por que vem depois: Com a lógica de dados clara, você cria e modela bancos, tabelas, colunas e relacionamentos.

4. TCL (*Transaction Control Language*) — Controle de transações

- Comandos: `BEGIN/START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`.
- Por que vem agora: Essencial para entender atomicidade e segurança em operações críticas (como `UPDATE` e `DELETE`), permitindo desfazer erros (`ROLLBACK`) ou confirmar alterações (`COMMIT`).

5. DCL (*Data Control Language*) — Controle de acesso

- Comandos: `GRANT`, `REVOKE`, `DENY`.
- Por que fica por último: É mais voltado para administração de banco de dados (DBA) e segurança de usuários/perfis em ambientes multiusuário ou de produção.

# Laboratório Prático: Consulta a Dados (DQL) no PostgreSQL

Este guia prático permite exercitar e comprovar manualmente no terminal (`psql`) do contêiner Docker do PostgreSQL todos os conceitos de **DQL (`SELECT`)** abordados no estudo teórico.

---

## 1. Uso de Ferramentas Visuais (Referência Rápida)

O foco deste laboratório é a execução e conferência manual no terminal `psql` do Docker, mas você também pode reproduzir e inspecionar as consultas em ferramentas visuais como **DBeaver**, **pgAdmin** ou extensões de banco no **VS Code**:

* **Conexão:** Conecte-se ao PostgreSQL rodando no Docker (`localhost`, porta `5432` ou a configurada no seu `.env`, usuário, senha e banco de estudos).
* **Replicação de consultas:** Abra um novo *SQL Editor* / *Query Tool*, cole os blocos de `SELECT` deste roteiro e execute (`Ctrl + Enter` no DBeaver ou `F5` no pgAdmin) para comparar o plano/resultado visual com a saída tabular do `psql`.
* **Inspeção de estrutura:** Use o navegador de objetos (*Schemas > Tables / Views*) para conferir nomes de colunas, tipos de dados e constraints antes de montar junções ou filtros.

---

## 2. Preparação do Ambiente no Terminal (`psql` via Docker)

### 2.1. Entrar no terminal `psql` do contêiner PostgreSQL

```bash
# Substitua <servico_postgres>, <usuario> e <banco> conforme seu docker-compose.yml
docker compose exec postgres psql -U postgres -d estudos_db
```

### 2.2. Comandos úteis do `psql` durante os testes

| Comando `psql` | Finalidade durante o laboratório |
| :--- | :--- |
| `\dt dql_lab.*` | Lista as tabelas criadas no schema `dql_lab` |
| `\d dql_lab.professor` | Mostra colunas, tipos e restrições da tabela `professor` |
| `\pset pager off` | Desativa a paginação automática para saídas longas no terminal |
| `\timing` | Mostra o tempo de execução de cada consulta SQL |
| `\q` | Encerra a sessão do `psql` |

---

## 3. Carga de Dados de Teste (DDL + DML para o Laboratório)

Execute o script abaixo no `psql` para criar o schema `dql_lab` e popular as tabelas `professor`, `auxiliar` e `venda` com cenários reais: valores `NULL`, duplicidades, empates de idade, departamentos sem auxiliares, auxiliares sem professores e vendas por mês/vendedor.

```sql
CREATE SCHEMA IF NOT EXISTS dql_lab;
SET search_path TO dql_lab, public;

DROP TABLE IF EXISTS venda;
DROP TABLE IF EXISTS auxiliar;
DROP TABLE IF EXISTS professor;

CREATE TABLE professor (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    idade INT,
    salario NUMERIC(10, 2)
);

CREATE TABLE auxiliar (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    turno VARCHAR(20)
);

CREATE TABLE venda (
    id INT PRIMARY KEY,
    mes VARCHAR(20) NOT NULL,
    vendedor VARCHAR(80) NOT NULL,
    valor_venda NUMERIC(10, 2) NOT NULL
);

INSERT INTO professor (cpf, nome, departamento, idade, salario) VALUES
    ('111.111.111-11', 'Ana Paula', 'Matemática', 42, 8500.00),
    ('222.222.222-22', 'Alex Souza', 'Matemática', 29, 6200.00),
    ('333.333.333-33', 'Bruno Lima', 'História', 51, 9100.00),
    ('444.444.444-44', 'Carla Dias', 'Computação', 35, 7800.00),
    ('555.555.555-55', 'Diego Reis', 'Matemática', 51, 8900.00),
    ('666.666.666-66', 'Elena Rocha', NULL, 27, 5400.00),
    ('777.777.777-77', 'Fábio Melo', 'Física', NULL, 7000.00);

INSERT INTO auxiliar (id, nome, departamento, turno) VALUES
    (1, 'Lucas Alves', 'Matemática', 'Manhã'),
    (2, 'Marina Costa', 'Matemática', 'Tarde'),
    (3, 'Pedro Nunes', 'Computação', 'Noite'),
    (4, 'Sofia Pires', 'Letras', 'Manhã'),
    (5, 'Tiago Vaz', NULL, 'Tarde');

INSERT INTO venda (id, mes, vendedor, valor_venda) VALUES
    (1, 'Janeiro', 'Ana Paula', 1200.00),
    (2, 'Janeiro', 'Ana Paula', 1800.00),
    (3, 'Janeiro', 'Bruno Lima', 900.00),
    (4, 'Fevereiro', 'Ana Paula', 2500.00),
    (5, 'Fevereiro', 'Bruno Lima', 1500.00),
    (6, 'Fevereiro', 'Bruno Lima', 2100.00);
```

**Verificação da carga inicial:**

```sql
SELECT 'professor' AS tabela, COUNT(*) AS total_linhas FROM professor
UNION ALL
SELECT 'auxiliar', COUNT(*) FROM auxiliar
UNION ALL
SELECT 'venda', COUNT(*) FROM venda;
```
*Comprovação manual:* Deve retornar `professor = 7`, `auxiliar = 5` e `venda = 6`.

---

## 4. Ordem Lógica de Execução de uma Consulta SQL

Antes de testar cada cláusula, lembre-se de como o SGBD avalia logicamente um `SELECT`:

1. **`FROM` / `JOIN`** — Define as tabelas de origem e executa junções/produtos cartesianos.
2. **`WHERE`** — Filtra linhas individuais antes de agrupar (`NULL` ou `FALSE` são descartados; apenas `TRUE` passa).
3. **`GROUP BY` + Funções de Agregação** — Agrupa os registros e calcula `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, etc.
4. **`HAVING`** — Filtra os grupos já agregados.
5. **`SELECT` / `DISTINCT`** — Projeta colunas/expressões, aplica aliases e remove duplicatas se houver `DISTINCT`.
6. **`ORDER BY`** — Ordena o resultado final.
7. **`LIMIT` / `OFFSET` / `FETCH`** — Restringe a quantidade de linhas retornadas.

---

## 5. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Projeção (`SELECT`), Curinga (`*`) e Operadores de Comparação

```sql
-- 1.1. Todas as colunas e todas as linhas
SELECT * FROM professor;

-- 1.2. Projeção de colunas específicas com filtro de igualdade
SELECT cpf, nome FROM professor WHERE departamento = 'Matemática';

-- 1.3. Operadores de comparação sobre idade (<, >, <=, >=, =, <>)
SELECT cpf, nome, idade FROM professor WHERE idade < 35;
SELECT cpf, nome, idade FROM professor WHERE idade > 35;
SELECT cpf, nome, idade FROM professor WHERE idade <= 35;
SELECT cpf, nome, idade FROM professor WHERE idade >= 35;
SELECT cpf, nome, idade FROM professor WHERE idade = 51;
SELECT cpf, nome, idade FROM professor WHERE idade <> 51;
```

**Verificação manual:**
* Confira na consulta `idade = 51` que retornam **dois** professores (`Bruno Lima` e `Diego Reis`).
* Confira na consulta `idade <> 51` que `Fábio Melo` (`idade` igual a `NULL`) **não** aparece, pois `NULL <> 51` resulta em `UNKNOWN`.

---

### Etapa 2: Multiconjuntos (`Bags`), `DISTINCT` e `UNION` vs. `UNION ALL`

```sql
-- 2.1. Comportamento de multiconjunto (bag): repetição de valores de departamento
SELECT departamento FROM professor;

-- 2.2. Eliminando duplicatas com DISTINCT
SELECT DISTINCT departamento FROM professor;

-- 2.3. Contagem total vs. contagem de valores distintos
SELECT
    COUNT(*) AS total_linhas,
    COUNT(departamento) AS departamentos_nao_nulos,
    COUNT(DISTINCT departamento) AS departamentos_distintos_nao_nulos
FROM professor;

-- 2.4. UNION / UNION DISTINCT (remove duplicatas entre conjuntos)
SELECT departamento FROM professor WHERE departamento IS NOT NULL
UNION
SELECT departamento FROM auxiliar WHERE departamento IS NOT NULL;

-- 2.5. UNION ALL (mantém todas as linhas, incluindo duplicatas — mais rápido)
SELECT departamento FROM professor WHERE departamento IS NOT NULL
UNION ALL
SELECT departamento FROM auxiliar WHERE departamento IS NOT NULL;
```

**Verificação manual:**
* Compare a quantidade de linhas de `UNION` vs. `UNION ALL`: `UNION ALL` retorna mais linhas porque preserva repetições dentro de cada consulta e entre as duas tabelas.

---

### Etapa 3: Lógica de 3 Valores (`TRUE`, `FALSE`, `UNKNOWN`) e `NULL`

```sql
-- 3.1. Armadilha clássica: comparar com = NULL não retorna linhas (resultado é UNKNOWN)
SELECT cpf, nome, departamento FROM professor WHERE departamento = NULL;

-- 3.2. Forma correta de buscar ausências de valor: IS NULL e IS NOT NULL
SELECT cpf, nome, departamento FROM professor WHERE departamento IS NULL;
SELECT cpf, nome, departamento FROM professor WHERE departamento IS NOT NULL;

-- 3.3. Comparação segura de nulidade com IS NOT DISTINCT FROM (PostgreSQL / SQL padrão)
SELECT cpf, nome, departamento
FROM professor
WHERE departamento IS NOT DISTINCT FROM NULL;

-- 3.4. Armadilha do NOT IN quando a lista contém NULL
-- Em SQL, x NOT IN (a, NULL) equivale a (x <> a) AND (x <> NULL) -> nunca resulta em TRUE!
SELECT nome, departamento
FROM professor
WHERE departamento NOT IN ('Matemática', NULL);

-- 3.5. Forma segura com NOT IN filtrando NULL explicitamente
SELECT nome, departamento
FROM professor
WHERE departamento IS NOT NULL
  AND departamento NOT IN ('Matemática', 'História');
```

**Verificação manual:**
* Na consulta `3.1` (`WHERE departamento = NULL`), o resultado vem vazio (0 linhas).
* Na consulta `3.2` (`WHERE departamento IS NULL`), retorna `Elena Rocha`.
* Na consulta `3.4` (`NOT IN ('Matemática', NULL)`), o resultado vem vazio mesmo existindo professores em `História` e `Computação` — comprove isso comparando com a consulta `3.5`.

---

### Etapa 4: Predicados Compostos (`AND`, `OR`), `BETWEEN` e `LIKE` / `ILIKE`

```sql
-- 4.1. Conectivos AND e OR
SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática' AND idade >= 40;

SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'História' OR departamento = 'Computação';

-- 4.2. Precedência: AND é avaliado antes de OR (use parênteses para deixar explícito)
SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática' AND (idade < 35 OR idade >= 50);

-- 4.3. BETWEEN (limites inclusivos para números, datas e textos)
SELECT nome, idade
FROM professor
WHERE idade BETWEEN 30 AND 50;

SELECT nome
FROM professor
WHERE nome BETWEEN 'A' AND 'D';

-- 4.4. LIKE (% = zero ou mais caracteres; _ = exatamente um caractere)
SELECT nome FROM professor WHERE nome LIKE 'A%';       -- começa com A
SELECT nome FROM professor WHERE nome LIKE '%a';       -- termina com a
SELECT nome FROM professor WHERE nome LIKE '%i%';      -- contém 'i' em qualquer posição
SELECT nome FROM professor WHERE nome LIKE '___';      -- exatamente 3 caracteres (ex.: 'Ana')
SELECT nome FROM professor WHERE nome NOT LIKE 'A%';   -- não começa com A

-- 4.5. ILIKE no PostgreSQL (busca textual ignorando maiúsculas/minúsculas)
SELECT nome FROM professor WHERE nome ILIKE 'ana%';
```

**Verificação manual:**
* Confira em `idade BETWEEN 30 AND 50` que os limites `30` e `50` são inclusivos (`35` entra; `29` e `51` não entram).
* Confira que `nome LIKE '___'` retorna apenas `Ana Paula`? Não: `nome LIKE '___'` testa a string inteira `'Ana Paula'` (9 caracteres), então não retorna `'Ana Paula'` — comprove o resultado vazio para strings com mais de 3 caracteres.

---

### Etapa 5: Múltiplas Tabelas no `FROM`, Ambiguidade, `ALIAS` e `CROSS JOIN`

```sql
-- 5.1. Produto cartesiano explícito com CROSS JOIN (7 professores x 5 auxiliares = 35 linhas)
SELECT COUNT(*) AS total_combinacoes
FROM professor
CROSS JOIN auxiliar;

-- 5.2. Qualificação de colunas e aliases (AS) para evitar ambiguidade de nomes ('nome', 'departamento')
SELECT
    p.nome AS nome_professor,
    p.departamento AS dept_professor,
    a.nome AS nome_auxiliar,
    a.departamento AS dept_auxiliar
FROM professor AS p
CROSS JOIN auxiliar AS a;

-- 5.3. Junção implícita (WHERE) equivalente a INNER JOIN (pares no mesmo departamento)
SELECT
    p.nome AS nome_professor,
    a.nome AS nome_auxiliar,
    p.departamento
FROM professor AS p
CROSS JOIN auxiliar AS a
WHERE p.departamento = a.departamento;
```

**Verificação manual:**
* A consulta `5.1` deve retornar `35` combinações (`7 * 5`).
* A consulta `5.3` deve retornar apenas os pares onde `p.departamento` e `a.departamento` coincidem (e não são `NULL`), como `Ana Paula` / `Alex Souza` / `Diego Reis` com `Lucas Alves` / `Marina Costa` em `Matemática`, e `Carla Dias` com `Pedro Nunes` em `Computação`.

---

### Etapa 6: Ordenação (`ORDER BY`) e Limitação/Paginação (`LIMIT`, `OFFSET`, `FETCH`)

```sql
-- 6.1. Ordenação padrão (ASC implícito) e explícita (DESC)
SELECT nome, idade FROM professor ORDER BY nome;
SELECT nome, idade FROM professor ORDER BY nome ASC;
SELECT nome, idade FROM professor ORDER BY nome DESC;

-- 6.2. Ordenação composta (múltiplas colunas e desempate)
-- Atenção: DESC se aplica apenas à coluna imediatamente anterior
SELECT nome, departamento, idade
FROM professor
ORDER BY departamento ASC, idade DESC;

-- 6.3. Ordenação posicional (2 = segunda coluna do SELECT, 1 = primeira coluna do SELECT)
SELECT nome, departamento
FROM professor
ORDER BY 2 ASC, 1 ASC;

-- 6.4. Top 3 mais velhos (com LIMIT e DESC)
SELECT nome, idade, departamento
FROM professor
WHERE idade IS NOT NULL
ORDER BY idade DESC, nome ASC
LIMIT 3;

-- 6.5. Paginação no PostgreSQL: pular os 2 primeiros e pegar os 3 seguintes
SELECT nome, departamento
FROM professor
ORDER BY nome ASC
LIMIT 3 OFFSET 2;

-- 6.6. Sintaxe padrão ANSI SQL (também suportada no PostgreSQL)
SELECT nome, departamento
FROM professor
ORDER BY nome ASC
FETCH FIRST 3 ROWS ONLY;
```

**Verificação manual:**
* Compare `LIMIT 3 OFFSET 2` com a listagem completa ordenada por `nome ASC`: você verá que as linhas 1 e 2 foram ignoradas e as linhas 3, 4 e 5 foram exibidas.

---

### Etapa 7: Tipos de `JOIN` (`INNER`, `NATURAL`, `LEFT`, `RIGHT`, `FULL`)

```sql
-- 7.1. INNER JOIN: apenas linhas com correspondência em ambas as tabelas
SELECT
    p.nome AS professor,
    a.nome AS auxiliar,
    p.departamento
FROM professor p
INNER JOIN auxiliar a
    ON p.departamento = a.departamento;

-- 7.2. NATURAL JOIN: cruza automaticamente colunas com mesmo nome ('departamento')
-- Cuidado: em tabelas reais, se houver outras colunas com mesmo nome, o resultado muda silenciosamente
SELECT *
FROM professor
NATURAL JOIN auxiliar;

-- 7.3. LEFT JOIN: mantém TODOS os professores (mesmo sem auxiliar ou com departamento NULL)
SELECT
    p.nome AS professor,
    p.departamento AS dept_prof,
    a.nome AS auxiliar,
    a.turno
FROM professor p
LEFT JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY p.nome;

-- 7.4. RIGHT JOIN: mantém TODOS os auxiliares (mesmo sem professor ou com departamento NULL)
SELECT
    p.nome AS professor,
    a.nome AS auxiliar,
    a.departamento AS dept_aux
FROM professor p
RIGHT JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY a.nome;

-- 7.5. FULL JOIN: mantém todos os professores E todos os auxiliares, com ou sem correspondência
SELECT
    p.nome AS professor,
    p.departamento AS dept_prof,
    a.nome AS auxiliar,
    a.departamento AS dept_aux
FROM professor p
FULL JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY p.nome, a.nome;
```

**Verificação manual:**
* No `LEFT JOIN` (`7.3`), `Bruno Lima` (História), `Elena Rocha` (NULL) e `Fábio Melo` (Física) aparecem com `auxiliar = NULL`.
* No `RIGHT JOIN` (`7.4`), `Sofia Pires` (Letras) e `Tiago Vaz` (NULL) aparecem com `professor = NULL`.
* No `FULL JOIN` (`7.5`), todos esses casos aparecem na mesma consulta.

---

### Etapa 8: Funções de Agregação, `GROUP BY` e `HAVING`

```sql
-- 8.1. Agregações escalares sobre toda a tabela professor
SELECT
    COUNT(*) AS total_professores,
    COUNT(idade) AS com_idade_preenchida,
    MIN(idade) AS menor_idade,
    MAX(idade) AS maior_idade,
    ROUND(AVG(idade), 2) AS media_idade,
    SUM(salario) AS folha_salarial_total,
    ROUND(STDDEV(salario), 2) AS desvio_padrao_salario
FROM professor;

-- 8.2. Erro intencional: coluna não agregada ('nome') sem GROUP BY
-- Descomente a linha abaixo para comprovar o erro no PostgreSQL:
-- SELECT nome, MAX(idade) FROM professor;

-- 8.3. Como consultar o(s) professor(es) com maior idade (com tratamento de empate)
SELECT nome, idade
FROM professor
WHERE idade = (SELECT MAX(idade) FROM professor);

-- 8.4. GROUP BY em uma coluna: quantidade e média de idade por departamento
SELECT
    departamento,
    COUNT(*) AS qtd_professores,
    ROUND(AVG(idade), 2) AS media_idade
FROM professor
GROUP BY departamento
ORDER BY departamento;

-- 8.5. GROUP BY em múltiplas colunas (tabela venda: mês + vendedor)
SELECT
    mes,
    vendedor,
    COUNT(*) AS qtd_vendas,
    SUM(valor_venda) AS total_vendido,
    ROUND(AVG(valor_venda), 2) AS ticket_medio
FROM venda
GROUP BY mes, vendedor
ORDER BY mes, vendedor;

-- 8.6. WHERE vs. HAVING:
-- WHERE filtra linhas antes de agrupar; HAVING filtra grupos após agregar
SELECT
    departamento,
    COUNT(*) AS qtd_professores,
    MAX(idade) AS maior_idade
FROM professor
WHERE salario >= 6000.00
GROUP BY departamento
HAVING MAX(idade) < 50
ORDER BY departamento;
```

**Verificação manual:**
* Na consulta `8.3`, confira que tanto `Bruno Lima` quanto `Diego Reis` aparecem por ambos terem `idade = 51`.
* Na consulta `8.5`, confira que `Ana Paula` em `Janeiro` soma `1200.00 + 1800.00 = 3000.00` em `2` vendas.
* Na consulta `8.6`, confira que o filtro `WHERE salario >= 6000.00` elimina salários menores antes do agrupamento, e `HAVING MAX(idade) < 50` mantém apenas grupos cuja maior idade seja estritamente menor que `50`.

---

## 6. Limpeza do Ambiente de Teste

Ao concluir a prática e anotar suas verificações, remova o schema e as tabelas criadas para o laboratório:

```sql
DROP SCHEMA dql_lab CASCADE;
```

**Verificação final:**

```sql
\dn
```
*Comprovação manual:* O schema `dql_lab` não consta mais na listagem de schemas do banco.

# Laboratório Prático: Manipulação de Dados (DML) e Tratamento de `NULL` no PostgreSQL (`psql`)

Este roteiro prático permite executar e comprovar manualmente no terminal `psql` do contêiner Docker do PostgreSQL os comandos de **DML** (`INSERT`, `UPDATE`, `DELETE`), o uso de `CASE` e transações (`BEGIN`, `COMMIT`, `ROLLBACK`), a comparação com `TRUNCATE` e `DROP`, e as funções de tratamento de nulos (`COALESCE` e `NULLIF`).

---

## 1. Acesso ao `psql` e Preparação do Ambiente

Conecte-se ao PostgreSQL rodando no Docker e execute o script abaixo para criar o schema `dml_lab` e as tabelas de prática:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS dml_lab;
SET search_path TO dml_lab, public;

DROP TABLE IF EXISTS pedidos;
DROP TABLE IF EXISTS clientes_backup;
DROP TABLE IF EXISTS clientes;
DROP TABLE IF EXISTS produtos;
DROP TABLE IF EXISTS logs_temporarios;

CREATE TABLE clientes (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cidade VARCHAR(80),
    celular VARCHAR(30),
    telefone_comercial VARCHAR(30),
    telefone_residencial VARCHAR(30),
    ativo BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE clientes_backup (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cidade VARCHAR(80)
);

CREATE TABLE produtos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    preco NUMERIC(10, 2) NOT NULL,
    estoque INT NOT NULL DEFAULT 0
);

CREATE TABLE pedidos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id BIGINT REFERENCES clientes(id),
    status VARCHAR(20) NOT NULL DEFAULT 'pendente',
    data_pedido DATE NOT NULL DEFAULT CURRENT_DATE,
    total_vendas NUMERIC(10, 2) NOT NULL,
    quantidade_itens INT NOT NULL,
    taxa_entrega NUMERIC(10, 2)
);

CREATE TABLE logs_temporarios (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    mensagem VARCHAR(150) NOT NULL,
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Verificação manual da estrutura criada:**
```sql
\dt dml_lab.*
```
*Resultado esperado:* As 5 tabelas (`clientes`, `clientes_backup`, `produtos`, `pedidos`, `logs_temporarios`) aparecem listadas no schema `dml_lab`.

---

## 2. Inserção de Dados (`INSERT INTO ... VALUES` e `INSERT INTO ... SELECT`)

### 2.1. Inserção explícita, múltipla e com valores `DEFAULT` / `NULL`

```sql
-- 1. Inserção de uma linha informando colunas explicitamente
INSERT INTO clientes (nome, cidade, celular, ativo)
VALUES ('Ana Paula', 'Petrolina', '87999990001', TRUE);

-- 2. Inserção de várias linhas de uma vez (omissão de colunas usa DEFAULT ou NULL)
INSERT INTO clientes (nome, cidade, telefone_comercial, ativo)
VALUES
    ('Bruno Lima', 'Recife', '8133330002', TRUE),
    ('Carla Dias', NULL, NULL, FALSE),
    ('Diego Reis', 'Salvador', '7134440004', TRUE);

-- 3. Inserção copiando registros filtrados de outra consulta (INSERT INTO ... SELECT)
INSERT INTO clientes_backup (nome, cidade)
SELECT nome, cidade
FROM clientes
WHERE ativo = TRUE;

-- 4. Carga inicial em produtos e pedidos para os testes seguintes
INSERT INTO produtos (nome, categoria, preco, estoque)
VALUES
    ('Manga Palmer', 'Frutas', 8.00, 100),
    ('Uva Thompson', 'Frutas', 12.50, 50),
    ('Caderno SQL', 'Livros', 45.00, 20);

INSERT INTO pedidos (cliente_id, status, data_pedido, total_vendas, quantidade_itens, taxa_entrega)
VALUES
    (1, 'cancelado', '2024-05-10', 100.00, 2, 10.00),
    (2, 'pago',      '2026-11-15', 300.00, 3, NULL),
    (3, 'cancelado', '2026-11-20', 150.00, 0, 15.00);

INSERT INTO logs_temporarios (mensagem)
VALUES ('Log inicial 1'), ('Log inicial 2'), ('Log inicial 3');
```

**Verificação manual após `INSERT`:**
```sql
SELECT id, nome, cidade, celular, telefone_comercial, ativo FROM clientes ORDER BY id;
SELECT id, nome, cidade FROM clientes_backup ORDER BY id;
```
*Comprovação manual:*
* `Ana Paula` recebe `ativo = TRUE` (padrão) e `NULL` nas colunas de telefone não informadas.
* `Carla Dias` recebe `ativo = FALSE` e `cidade = NULL`.
* `clientes_backup` contém apenas os 3 clientes ativos (`Ana Paula`, `Bruno Lima`, `Diego Reis`).

---

## 3. Atualização de Dados (`UPDATE`, `CASE` e Transações)

Regra prática antes de atualizar: rode um `SELECT` com o mesmo filtro `WHERE` e use `BEGIN` / `ROLLBACK` ou `COMMIT` no PostgreSQL para comprovar o efeito antes de confirmar.

### 3.1. Atualização simples, por lista (`IN`) e com expressão matemática

```sql
-- 1. Atualizar registro específico pelo ID
UPDATE clientes
SET cidade = 'Juazeiro', telefone_residencial = '7436110001'
WHERE id = 1;

-- 2. Reajuste de 10% no preço de produtos da categoria 'Frutas'
UPDATE produtos
SET preco = preco * 1.10
WHERE categoria = 'Frutas';

-- 3. Atualizar múltiplos pedidos com IN
UPDATE pedidos
SET status = 'processando'
WHERE id IN (2, 3);
```

**Verificação manual:**
```sql
SELECT id, nome, cidade, telefone_residencial FROM clientes WHERE id = 1;
SELECT id, nome, categoria, preco FROM produtos ORDER BY id;
SELECT id, status FROM pedidos ORDER BY id;
```
*Comprovação manual:* `Manga Palmer` passa de `8.00` para `8.80` (`8.00 * 1.10`) e `Uva Thompson` passa de `12.50` para `13.75`.

### 3.2. Atualização condicional com `CASE` e teste com `ROLLBACK` / `COMMIT`

```sql
BEGIN;

UPDATE produtos
SET estoque = CASE
    WHEN estoque >= 80 THEN estoque + 20
    WHEN estoque >= 40 THEN estoque + 10
    ELSE estoque + 5
END;

-- Conferir antes de confirmar
SELECT id, nome, estoque FROM produtos ORDER BY id;

-- Para desfazer este teste, use ROLLBACK; para manter, use COMMIT:
ROLLBACK;

-- Conferir que o ROLLBACK restaurou os estoques originais
SELECT id, nome, estoque FROM produtos ORDER BY id;
```

*Comprovação manual:* Durante a transação, os estoques aumentam conforme as faixas do `CASE`; após `ROLLBACK`, voltam a `100`, `50` e `20`.

---

## 4. Remoção de Dados (`DELETE` vs. `TRUNCATE` vs. `DROP`)

### 4.1. Exclusão seletiva com `DELETE FROM ... WHERE` e reversão com `ROLLBACK`

```sql
-- 1. Conferir primeiro quais linhas seriam apagadas
SELECT id, cliente_id, status, data_pedido
FROM pedidos
WHERE status = 'cancelado' AND data_pedido < '2025-01-01';

-- 2. Testar DELETE dentro de transação
BEGIN;

DELETE FROM pedidos
WHERE status = 'cancelado' AND data_pedido < '2025-01-01';

-- Conferir que o pedido id = 1 sumiu dentro da transação
SELECT id, status, data_pedido FROM pedidos ORDER BY id;

-- Reverter para comprovar que DELETE participa de transação
ROLLBACK;

-- Conferir que o pedido id = 1 retornou
SELECT id, status, data_pedido FROM pedidos ORDER BY id;
```

### 4.2. Diferença prática: `DELETE` vs. `TRUNCATE` vs. `DROP`

```sql
-- 1. DELETE sem WHERE apaga todas as linhas, mas NÃO reinicia a sequência IDENTITY
DELETE FROM logs_temporarios;
INSERT INTO logs_temporarios (mensagem) VALUES ('Após DELETE');
SELECT * FROM logs_temporarios;

-- 2. TRUNCATE TABLE RESTART IDENTITY esvazia e reinicia o contador de identidade
TRUNCATE TABLE logs_temporarios RESTART IDENTITY;
INSERT INTO logs_temporarios (mensagem) VALUES ('Após TRUNCATE');
SELECT * FROM logs_temporarios;

-- 3. DROP TABLE remove a tabela inteira do schema
DROP TABLE logs_temporarios;
```

**Verificação manual:**
```sql
SELECT * FROM logs_temporarios;
```
*Resultado esperado:* O PostgreSQL retorna erro `relation "logs_temporarios" does not exist`, comprovando que `DROP TABLE` removeu a estrutura e não apenas os dados.

---

## 5. Tratamento de `NULL` com `COALESCE` e `NULLIF`

### 5.1. `COALESCE(val_1, val_2, ...)` — Primeiro valor não nulo e fallback em cascata

```sql
SELECT
    id,
    nome,
    COALESCE(celular, telefone_comercial, telefone_residencial, 'Sem contato') AS telefone_principal,
    COALESCE(cidade, 'Não informada') AS cidade_tratada
FROM clientes
ORDER BY id;
```

**Verificação manual:**
* `Ana Paula` tem `celular` preenchido -> usa `87999990001`.
* `Bruno Lima` não tem `celular` (`NULL`), mas tem `telefone_comercial` -> usa `8133330002`.
* `Carla Dias` não tem telefones nem cidade -> exibe `'Sem contato'` e `'Não informada'`.

### 5.2. `NULLIF(expr1, expr2)` — Evitar divisão por zero e padronizar valores

```sql
SELECT
    id,
    total_vendas,
    quantidade_itens,
    -- Sem NULLIF, quantidade_itens = 0 causaria erro: division by zero
    ROUND(total_vendas / NULLIF(quantidade_itens, 0), 2) AS ticket_medio_seguro,
    -- Somando taxa_entrega nula como 0 usando COALESCE
    total_vendas + COALESCE(taxa_entrega, 0.00) AS total_com_frete
FROM pedidos
ORDER BY id;
```

**Verificação manual:**
* No pedido `id = 3` (`quantidade_itens = 0`), `NULLIF(0, 0)` retorna `NULL`, evitando erro de divisão por zero e retornando `ticket_medio_seguro = NULL` em vez de quebrar a consulta.
* No pedido `id = 2` (`taxa_entrega = NULL`), `COALESCE(taxa_entrega, 0.00)` soma `300.00 + 0.00 = 300.00`.

---

## 6. Limpeza Final do Ambiente

```sql
DROP SCHEMA dml_lab CASCADE;
```

**Verificação final:**
```sql
\dn
```
*Resultado esperado:* `dml_lab` não consta mais na lista de schemas.

# Laboratório Prático: DDL e Integridade no PostgreSQL

Este roteiro valida na prática os conceitos de **Data Definition Language (DDL)** e **Integridade Referencial** utilizando o terminal interativo `psql` dentro do contêiner Docker do PostgreSQL.

---

## 1. Acesso via Ferramentas Visuais (Alternativa Gráfica)

Embora o foco deste laboratório seja o terminal (`psql`), todas as operações abaixo também podem ser executadas e inspecionadas visualmente em clientes gráficos como **DBeaver**, **pgAdmin** ou na extensão **PostgreSQL / Database Client** do VS Code:

1. **Conexão:** Crie uma nova conexão PostgreSQL informando `Host: localhost`, `Port: 5432` (ou a porta mapeada no `.env`), `Database`, `Username` e `Password`.
2. **Inspeção visual:** Na árvore lateral (*Database Navigator*), expanda **Databases > Schemas > public** para visualizar graficamente as pastas de **Tables**, **Domains**, **Constraints** e **Foreign Keys** (clique com o botão direito > *Refresh* após cada script).
3. **Execução de SQL:** Abra um editor SQL (`Ctrl + ]` no DBeaver ou *Query Tool* no pgAdmin) para colar e executar os comandos de criação e alteração, acompanhando as restrições na aba **Properties / Constraints** de cada tabela.

---

## 2. Acesso ao Terminal `psql` via Docker

Com o contêiner em execução, acesse o terminal interativo do PostgreSQL:

```bash
# Substitua <nome_servico_ou_container>, <usuario> e <banco> conforme seu docker-compose.yml
docker compose exec postgres psql -U postgres -d estudos_db
```

### Meta-comandos essenciais do `psql` para verificação

| Comando `psql` | O que verifica manualmente no banco |
| :--- | :--- |
| `\dn` | Lista todos os **schemas** existentes |
| `\dD` | Lista todos os **domains** personalizados e suas regras `CHECK` |
| `\dt *.*` | Lista todas as **tabelas** e em qual schema estão |
| `\d schema.tabela` | Exibe colunas, tipos, `DEFAULT`, `NOT NULL`, `PRIMARY KEY`, `UNIQUE`, `CHECK` e `FOREIGN KEY` |
| `\q` | Sai do terminal `psql` |

---

## 3. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Criação e Exclusão de Schemas (`CREATE` e `DROP SCHEMA`)

Criação de dois schemas para testar o isolamento lógico e as cláusulas `RESTRICT` e `CASCADE`.

```sql
-- 1. Criar dois schemas de estudo
CREATE SCHEMA vendas;
CREATE SCHEMA staging;
```

**Verificação:**
```sql
\dn
```
*Resultado esperado:* Os schemas `public`, `staging` e `vendas` aparecem listados.

Agora teste a trava de segurança `RESTRICT` e a exclusão em cascata `CASCADE`:

```sql
-- 2. Criar uma tabela de teste dentro de staging
CREATE TABLE staging.logs_importacao (
    id INT PRIMARY KEY,
    descricao VARCHAR(100)
);

-- 3. Tentar remover com RESTRICT (deve gerar ERRO porque existe uma tabela dentro)
DROP SCHEMA staging RESTRICT;

-- 4. Remover com CASCADE (apaga o schema e a tabela subordinada)
DROP SCHEMA staging CASCADE;
```

**Verificação:**
```sql
\dn
\dt staging.*
```
*Resultado esperado:* No passo 3 o PostgreSQL retorna `ERROR: cannot drop schema staging because other objects depend on it`. Após o passo 4, `\dn` não exibe mais `staging`.

---

### Etapa 2: Domínios Personalizados (`CREATE DOMAIN`) e Conversões (`CAST`)

Criação de tipos reutilizáveis encapsulando `NOT NULL`, `DEFAULT` e `CHECK`.

```sql
-- 1. Criar domínio para e-mail obrigatório e validado
CREATE DOMAIN vendas.dm_email AS VARCHAR(150)
    NOT NULL
    CONSTRAINT chk_formato_email CHECK (VALUE LIKE '%_@__%.__%');

-- 2. Criar domínio para valores monetários não negativos com padrão zero
CREATE DOMAIN vendas.dm_valor_positivo AS NUMERIC(10, 2)
    DEFAULT 0.00
    CONSTRAINT chk_valor_minimo CHECK (VALUE >= 0);
```

**Verificação:**
```sql
\dD vendas.*
```
*Resultado esperado:* Exibe `dm_email` e `dm_valor_positivo` com seus tipos base (`character varying(150)` e `numeric(10,2)`), nulidade, valor padrão e expressão `CHECK`.

Teste também conversões explícitas com `CAST`:

```sql
SELECT
    CAST('150' AS INT) + 50 AS soma_inteira,
    CAST(2026 AS VARCHAR(4)) AS ano_texto,
    CAST(19.99 AS DECIMAL(10, 2)) AS preco_decimal,
    CAST('2026-11-28' AS DATE) AS data_convertida;
```

*Resultado esperado:* Retorna uma linha com `200`, `'2026'`, `19.99` e `2026-11-28` tipados corretamente.

---

### Etapa 3: Criação de Tabelas, Tipos de Dados e Restrições (`CREATE TABLE`)

Criação da tabela pai (`clientes`) utilizando `GENERATED ALWAYS AS IDENTITY`, domínios e restrições de integridade.

```sql
CREATE TABLE vendas.clientes (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cpf CHAR(11) NOT NULL UNIQUE,
    nome VARCHAR(100) NOT NULL,
    email vendas.dm_email,
    saldo_credito vendas.dm_valor_positivo,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    data_cadastro DATE NOT NULL DEFAULT CURRENT_DATE,
    idade INT NOT NULL CONSTRAINT chk_clientes_idade CHECK (idade >= 18)
);
```

**Verificação estrutural:**
```sql
\d vendas.clientes
```
*Resultado esperado:*
* `id` marcado como `generated always as identity`.
* `email` e `saldo_credito` exibindo os tipos `vendas.dm_email` e `vendas.dm_valor_positivo`.
* Seção **Indexes** listando `PRIMARY KEY` (`id`) e `UNIQUE CONSTRAINT` (`cpf`).
* Seção **Check constraints** listando `chk_clientes_idade`.

**Teste prático das restrições (comprovação de bloqueio):**
```sql
-- 1. Inserção válida (omite saldo_credito, ativo e data_cadastro para testar DEFAULT)
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('12345678901', 'Ana Silva', 'ana@dominio.com', 28);

-- 2. Testar falha de CHECK da idade (< 18) -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('22222222222', 'Carlos Souza', 'carlos@dominio.com', 16);

-- 3. Testar falha de CHECK do DOMAIN dm_email -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('33333333333', 'Beatriz Lima', 'email_invalido', 25);

-- 4. Testar falha de UNIQUE no CPF -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('12345678901', 'Outro Nome', 'outro@dominio.com', 30);

-- 5. Conferir registro salvo e valores DEFAULT aplicados
SELECT * FROM vendas.clientes;
```

---

### Etapa 4: Integridade Referencial (`FOREIGN KEY`, `ON DELETE`, `ON UPDATE`)

Criação da tabela filha (`pedidos`) referenciando `vendas.clientes(id)`.

```sql
CREATE TABLE vendas.pedidos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    valor_total vendas.dm_valor_positivo,
    status VARCHAR(20) NOT NULL DEFAULT 'pendente',
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_pedidos_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES vendas.clientes (id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

**Verificação estrutural:**
```sql
\d vendas.pedidos
```
*Resultado esperado:* Seção **Foreign-key constraints** mostrando `"fk_pedidos_cliente" FOREIGN KEY (cliente_id) REFERENCES vendas.clientes(id) ON UPDATE CASCADE ON DELETE RESTRICT`.

**Teste prático de integridade referencial:**
```sql
-- 1. Inserir pedido para o cliente_id = 1 (Ana Silva)
INSERT INTO vendas.pedidos (cliente_id, valor_total)
VALUES (1, 250.50);

-- 2. Tentar inserir pedido para cliente inexistente (id = 999) -> Deve falhar
INSERT INTO vendas.pedidos (cliente_id, valor_total)
VALUES (999, 100.00);

-- 3. Tentar excluir a cliente id = 1 com pedido vinculado -> Deve falhar (ON DELETE RESTRICT)
DELETE FROM vendas.clientes WHERE id = 1;
```

---

### Etapa 5: Modificações Estruturais (`ALTER TABLE`)

Aplicação de alterações estruturais na tabela `vendas.clientes` e verificação imediata após cada mudança.

```sql
-- 1. Adicionar nova coluna
ALTER TABLE vendas.clientes ADD COLUMN telefone VARCHAR(20);

-- 2. Renomear coluna
ALTER TABLE vendas.clientes RENAME COLUMN telefone TO celular;

-- 3. Alterar tipo de dado da coluna
ALTER TABLE vendas.clientes ALTER COLUMN celular TYPE VARCHAR(30);

-- 4. Adicionar restrição CHECK nomeada
ALTER TABLE vendas.clientes ADD CONSTRAINT chk_saldo_maximo CHECK (saldo_credito <= 50000);

-- 5. Remover a restrição CHECK criada
ALTER TABLE vendas.clientes DROP CONSTRAINT chk_saldo_maximo;

-- 6. Excluir a coluna adicionada
ALTER TABLE vendas.clientes DROP COLUMN celular;
```

**Verificação após as alterações:**
```sql
\d vendas.clientes
```
*Resultado esperado:* A coluna `celular` e a constraint `chk_saldo_maximo` não aparecem mais na definição da tabela.

---

### Etapa 6: Esvaziamento e Limpeza (`TRUNCATE` e `DROP TABLE`)

Teste da diferença entre remover apenas os dados (`TRUNCATE`) e remover a estrutura completa (`DROP TABLE`).

```sql
-- 1. Esvaziar pedidos mantendo a estrutura e reiniciando o ID auto-incremental
TRUNCATE TABLE vendas.pedidos RESTART IDENTITY;
```

**Verificação:**
```sql
SELECT COUNT(*) FROM vendas.pedidos;
\dt vendas.*
```
*Resultado esperado:* Contagem igual a `0`, mas a tabela `vendas.pedidos` continua existindo em `\dt vendas.*`.

```sql
-- 2. Remover definitivamente a tabela filha e depois a tabela pai
DROP TABLE vendas.pedidos;
DROP TABLE vendas.clientes;

-- 3. Remover os domínios e o schema de estudo (limpeza final do laboratório)
DROP DOMAIN vendas.dm_email;
DROP DOMAIN vendas.dm_valor_positivo;
DROP SCHEMA vendas;
```

**Verificação final:**
```sql
\dn
\dt vendas.*
\dD vendas.*
```
*Resultado esperado:* Nenhuma tabela, domínio ou schema de teste permanece no banco, comprovando o ciclo completo de criação, validação, alteração e remoção.

# Laboratório Prático: Gerenciamento de Transações (TCL) no PostgreSQL (`psql`)

Este roteiro permite exercitar e comprovar manualmente no terminal `psql` do contêiner Docker do PostgreSQL o controle transacional (**TCL**): atomicidade com `BEGIN` e `COMMIT`, reversão total com `ROLLBACK`, reversão parcial com `SAVEPOINT` / `ROLLBACK TO` e configuração com `SET TRANSACTION`.

---

## 1. Uso de Ferramentas Visuais (Referência Rápida)

O foco deste laboratório é a execução e conferência manual no terminal `psql` do Docker, mas você também pode acompanhar ou replicar os comandos em clientes gráficos como **DBeaver**, **pgAdmin** ou extensões de banco no **VS Code**:

* **Modo de transação na ferramenta visual:** Por padrão, muitos clientes gráficos operam com *auto-commit* ativo (cada instrução executada avulsamente confirma na hora). Para testar `BEGIN`, `SAVEPOINT` e `ROLLBACK` na ferramenta visual, execute um bloco SQL completo ou desative o *auto-commit* da conexão/editor.
* **Conferência visual:** Após rodar `COMMIT` ou `ROLLBACK`, execute um `SELECT` na aba de resultados e atualize a árvore de objetos (*Refresh*) para comparar o estado persistido no banco.

---

## 2. Acesso ao `psql` e Preparação do Ambiente

Acesse o terminal interativo do PostgreSQL no Docker e crie o schema `tcl_lab` com as tabelas de teste:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS tcl_lab;
SET search_path TO tcl_lab, public;

DROP TABLE IF EXISTS itens_pedido;
DROP TABLE IF EXISTS pedidos;
DROP TABLE IF EXISTS contas;
DROP TABLE IF EXISTS funcionario;
DROP TABLE IF EXISTS professor;

CREATE TABLE professor (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE funcionario (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE contas (
    id INT PRIMARY KEY,
    titular VARCHAR(100) NOT NULL,
    saldo NUMERIC(10, 2) NOT NULL CHECK (saldo >= 0),
    data_atualizacao TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    status VARCHAR(20) NOT NULL,
    data_criacao DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE itens_pedido (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    pedido_id INT NOT NULL REFERENCES pedidos(id),
    produto_id INT NOT NULL,
    qtd INT NOT NULL CHECK (qtd > 0)
);

INSERT INTO contas (id, titular, saldo) VALUES
    (1, 'Conta Origem', 500.00),
    (2, 'Conta Destino', 200.00);
```

**Verificação manual da carga inicial:**
```sql
SELECT id, titular, saldo FROM contas ORDER BY id;
```
*Resultado esperado:* `Conta Origem` com `500.00` e `Conta Destino` com `200.00`.

---

## 3. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Atomicidade com `BEGIN` e `COMMIT` (Tudo ou Nada)

Inserção simultânea em `professor` e `funcionario` confirmada de forma atômica com `COMMIT`.

```sql
BEGIN;

INSERT INTO professor (cpf, nome) VALUES ('888.888.888-88', 'Ronaldo Nazário');
INSERT INTO funcionario (cpf, nome) VALUES ('888.888.888-88', 'Ronaldo Nazário');

COMMIT;
```

**Verificação manual após `COMMIT`:**
```sql
SELECT cpf, nome FROM professor WHERE cpf = '888.888.888-88';
SELECT cpf, nome FROM funcionario WHERE cpf = '888.888.888-88';
```
*Comprovação manual:* Ambos os `SELECT` retornam a linha com `cpf = '888.888.888-88'` e `nome = 'Ronaldo Nazário'`.

---

### Etapa 2: Reversão Total com `ROLLBACK`

Simulação de alteração/exclusão dentro de um bloco transacional seguida de `ROLLBACK` para comprovar que nada é gravado definitivamente.

```sql
BEGIN;

DELETE FROM contas WHERE id = 2;

-- Conferir dentro da transação aberta (visível apenas para esta sessão)
SELECT id, titular, saldo FROM contas ORDER BY id;

-- Desfazer a exclusão
ROLLBACK;
```

**Verificação manual após `ROLLBACK`:**
```sql
SELECT id, titular, saldo FROM contas ORDER BY id;
```
*Comprovação manual:* Durante o bloco aberto, a conta `id = 2` não aparecia na consulta da sessão; após `ROLLBACK`, a conta `id = 2` (`Conta Destino`, saldo `200.00`) volta a constar normalmente.

---

### Etapa 3: Reversão Parcial com `SAVEPOINT` e `ROLLBACK TO`

Criação de um `SAVEPOINT` após inserir o pedido `101`, seguida de uma operação inválida no item do pedido que é desfeita com `ROLLBACK TO` sem cancelar o pedido `101`.

```sql
BEGIN;

-- 1. Insere o pedido principal
INSERT INTO pedidos (id, status, data_criacao)
VALUES (101, 'aberto', CURRENT_DATE);

-- 2. Cria ponto intermediário antes de inserir os itens
SAVEPOINT ponto_itens;

-- 3. Insere um item válido e depois tenta inserir um item inválido (qtd <= 0 viola CHECK)
INSERT INTO itens_pedido (pedido_id, produto_id, qtd) VALUES (101, 55, 2);
INSERT INTO itens_pedido (pedido_id, produto_id, qtd) VALUES (101, 99, 0);
```

Nesse ponto, o PostgreSQL informa erro na segunda inserção (`new row for relation "itens_pedido" violates check constraint`). Recupere o estado do `SAVEPOINT` e confirme apenas o que permaneceu válido:

```sql
-- 4. Retorna ao ponto salvo (desfaz o que ocorreu após ponto_itens e limpa estado de erro)
ROLLBACK TO SAVEPOINT ponto_itens;

-- 5. Confirma a transação
COMMIT;
```

**Verificação manual após `COMMIT`:**
```sql
SELECT id, status, data_criacao FROM pedidos WHERE id = 101;
SELECT id, pedido_id, produto_id, qtd FROM itens_pedido WHERE pedido_id = 101;
```
*Comprovação manual:* O pedido `101` existe na tabela `pedidos`, enquanto a tabela `itens_pedido` não possui registros para `pedido_id = 101` (pois o item inválido abortou o trecho após o `SAVEPOINT` e o `ROLLBACK TO SAVEPOINT` descartou esse trecho mantendo o pedido).

---

### Etapa 4: Configuração com `SET TRANSACTION` (Modo e Isolamento)

No PostgreSQL, `SET TRANSACTION` deve ser executado imediatamente após `BEGIN` (antes da primeira leitura/escrita da transação).

```sql
-- 4.1. Transação somente leitura (READ ONLY) com nível REPEATABLE READ
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;

SELECT id, status, data_criacao FROM pedidos;

-- Comprovação de bloqueio de escrita em transação READ ONLY:
-- Se tentar rodar um INSERT/UPDATE aqui, o PostgreSQL retornará:
-- ERROR: cannot execute INSERT in a read-only transaction

COMMIT;

-- 4.2. Transação de leitura e escrita explícita (READ WRITE) com atualização de saldo
BEGIN;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED READ WRITE;

UPDATE contas
SET saldo = saldo - 100.00,
    data_atualizacao = CURRENT_TIMESTAMP
WHERE id = 1 AND saldo >= 100.00;

UPDATE contas
SET saldo = saldo + 100.00,
    data_atualizacao = CURRENT_TIMESTAMP
WHERE id = 2;

COMMIT;
```

**Verificação manual após `4.2`:**
```sql
SELECT id, titular, saldo FROM contas ORDER BY id;
```
*Comprovação manual:* `Conta Origem` passa de `500.00` para `400.00` e `Conta Destino` passa de `200.00` para `300.00` de forma atômica.

---

## 4. Limpeza do Schema de Teste

```sql
DROP SCHEMA tcl_lab CASCADE;
```

**Verificação final:**
```sql
\dn
```
*Resultado esperado:* `tcl_lab` não consta mais na lista de schemas.

# Laboratório Prático: Controle de Acesso e Dados (DCL) no PostgreSQL (`psql`)

Este roteiro permite exercitar e comprovar manualmente no terminal `psql` do contêiner Docker do PostgreSQL os conceitos de **DCL** (`GRANT`, `REVOKE`, `USAGE`, `REFERENCES`, `ALL PRIVILEGES`, privilégios por coluna, `PUBLIC`, `WITH GRANT OPTION` e `ROLE`), com comprovação real alternando sessões de usuários no terminal.

---

## 1. Acesso via Ferramentas Visuais (Referência Rápida)

Embora o foco deste laboratório seja a execução e comprovação manual no terminal `psql` do Docker, você também pode inspecionar e replicar as ações em ferramentas visuais como **DBeaver**, **pgAdmin** ou extensões de banco no **VS Code**:

* **Inspeção de papéis e permissões:** Na árvore lateral (*Database Navigator*), expanda **Login/Group Roles** (no pgAdmin) ou a pasta de **Roles / Users** e as propriedades da tabela (**Permissions / Grants**) para visualizar visualmente os privilégios atribuídos.
* **Teste com múltiplas conexões:** Abra uma conexão com o usuário administrador/proprietário e outra conexão com o usuário de teste para comprovar na prática o que é permitido ou bloqueado em cada sessão.

---

## 2. Acesso ao `psql` e Preparação do Ambiente

Conecte-se ao PostgreSQL rodando no Docker como superusuário/administrador (`postgres`) e crie o schema `dcl_lab`, as tabelas de teste e os usuários/roles do laboratório:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS dcl_lab;
SET search_path TO dcl_lab, public;

DROP TABLE IF EXISTS disciplina;
DROP TABLE IF EXISTS professor;
DROP TABLE IF EXISTS funcionario;

CREATE TABLE professor (
    id_professor INT PRIMARY KEY,
    cpf VARCHAR(14) NOT NULL,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60) NOT NULL,
    salario NUMERIC(10, 2) NOT NULL
);

CREATE TABLE funcionario (
    id_funcionario INT PRIMARY KEY,
    cpf VARCHAR(14) NOT NULL,
    nome VARCHAR(100) NOT NULL,
    cargo VARCHAR(60) NOT NULL
);

CREATE TABLE disciplina (
    id_disciplina INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    id_professor INT REFERENCES professor(id_professor)
);

INSERT INTO professor (id_professor, cpf, nome, departamento, salario) VALUES
    (1, '111.111.111-11', 'Ana Paula', 'Matemática', 9500.00),
    (2, '222.222.222-22', 'Bruno Lima', 'Computação', 8800.00);

INSERT INTO funcionario (id_funcionario, cpf, nome, cargo) VALUES
    (1, '111.111.111-11', 'Ana Paula', 'Docente'),
    (2, '333.333.333-33', 'Carla Dias', 'Coordenadora');

-- Recria usuários de laboratório caso já existam
DROP ROLE IF EXISTS joao;
DROP ROLE IF EXISTS maria;
DROP ROLE IF EXISTS role_coordenador;
DROP ROLE IF EXISTS role_professor;

CREATE ROLE joao LOGIN PASSWORD 'senha_joao';
CREATE ROLE maria LOGIN PASSWORD 'senha_maria';
```

**Comandos úteis do `psql` para inspecionar permissões:**

| Comando `psql` | O que verifica na prática |
| :--- | :--- |
| `\du` | Lista *roles* e usuários existentes e seus atributos |
| `\dp dcl_lab.*` | Exibe a tabela de privilégios (`Access privileges`) das tabelas no schema `dcl_lab` |
| `\c estudos_db joao` | Troca a conexão ativa no `psql` para o usuário `joao` |
| `\c estudos_db postgres` | Retorna a conexão ativa para o usuário `postgres` |

---

## 3. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Permissão de `USAGE` no Schema e `GRANT SELECT` em Tabela

Como superusuário (`postgres`), libere o uso do schema `dcl_lab` e conceda apenas `SELECT` na tabela `professor` para `joao`:

```sql
GRANT USAGE ON SCHEMA dcl_lab TO joao;
GRANT SELECT ON dcl_lab.professor TO joao;
```

**Verificação manual (trocando para o usuário `joao`):**
```sql
\c estudos_db joao
SET search_path TO dcl_lab;

-- Deve funcionar (leitura permitida)
SELECT id_professor, nome, departamento FROM professor;

-- Deve falhar com ERROR: permission denied for table professor
INSERT INTO professor (id_professor, cpf, nome, departamento, salario)
VALUES (99, '999.999.999-99', 'Teste', 'Física', 5000.00);
```

Volte para o usuário `postgres` antes de avançar:
```sql
\c estudos_db postgres
SET search_path TO dcl_lab;
```

---

### Etapa 2: `GRANT INSERT, UPDATE, DELETE` e `REVOKE`

Como `postgres`, conceda permissões DML para `joao` na tabela `funcionario` e depois revogue `UPDATE` para comprovar o bloqueio seletivo:

```sql
GRANT INSERT, UPDATE, DELETE ON dcl_lab.funcionario TO joao;
```

**Verificação manual como `joao`:**
```sql
\c estudos_db joao
SET search_path TO dcl_lab;

-- Inserção e atualização permitidas
INSERT INTO funcionario (id_funcionario, cpf, nome, cargo)
VALUES (3, '444.444.444-44', 'Diego Reis', 'Analista');

UPDATE funcionario SET cargo = 'Especialista' WHERE id_funcionario = 3;
```

Agora volte para `postgres`, revogue `UPDATE` de `joao` e teste novamente:
```sql
\c estudos_db postgres
SET search_path TO dcl_lab;

REVOKE UPDATE ON dcl_lab.funcionario FROM joao;

\c estudos_db joao
SET search_path TO dcl_lab;

-- Deve falhar: ERROR: permission denied for table funcionario
UPDATE funcionario SET cargo = 'Gestor' WHERE id_funcionario = 3;

-- DELETE continua permitido pois foi concedido e não revogado
DELETE FROM funcionario WHERE id_funcionario = 3;
```

Volte para `postgres`:
```sql
\c estudos_db postgres
SET search_path TO dcl_lab;
```

---

### Etapa 3: Privilégio `REFERENCES` (Chave Estrangeira)

Para que `joao` crie uma tabela com `FOREIGN KEY` apontando para `dcl_lab.professor`, ele precisa de `CREATE` no schema (ou usar uma tabela em outro schema onde tenha permissão) e `REFERENCES` na tabela referenciada:

```sql
GRANT CREATE ON SCHEMA dcl_lab TO joao;
GRANT REFERENCES (id_professor) ON dcl_lab.professor TO joao;
```

**Verificação manual como `joao`:**
```sql
\c estudos_db joao
SET search_path TO dcl_lab;

CREATE TABLE avaliacao_docente (
    id_avaliacao INT PRIMARY KEY,
    id_professor INT REFERENCES professor(id_professor),
    nota NUMERIC(4, 2)
);
```

*Comprovação manual:* A tabela `avaliacao_docente` é criada com sucesso referenciando `professor(id_professor)`, mesmo sem `joao` ter permissão de `INSERT` ou `DELETE` sobre `professor`.

Volte para `postgres`:
```sql
\c estudos_db postgres
SET search_path TO dcl_lab;
```

---

### Etapa 4: Privilégios em Colunas Específicas e `WITH GRANT OPTION`

Como `postgres`, conceda a `maria` leitura apenas nas colunas não sensíveis (`id_professor`, `nome`, `departamento`) de `professor` — omitindo `salario` e `cpf` — e conceda `SELECT` em `funcionario` com `WITH GRANT OPTION`:

```sql
GRANT USAGE ON SCHEMA dcl_lab TO maria;
GRANT SELECT (id_professor, nome, departamento) ON dcl_lab.professor TO maria;

GRANT SELECT ON dcl_lab.funcionario TO joao WITH GRANT OPTION;
```

**Verificação manual como `maria`:**
```sql
\c estudos_db maria
SET search_path TO dcl_lab;

-- Deve funcionar (colunas autorizadas)
SELECT id_professor, nome, departamento FROM professor;

-- Deve falhar (coluna salario não foi autorizada)
SELECT nome, salario FROM professor;
```

**Verificação manual do `WITH GRANT OPTION` como `joao`:**
```sql
\c estudos_db joao
SET search_path TO dcl_lab;

-- Joao consegue repassar SELECT de funcionario para maria porque recebeu WITH GRANT OPTION
GRANT SELECT ON dcl_lab.funcionario TO maria;
```

Volte para `postgres` e inspecione os privilégios registrados:
```sql
\c estudos_db postgres
SET search_path TO dcl_lab;

\dp dcl_lab.*
```

---

### Etapa 5: Papéis (`CREATE ROLE`), Agrupamento e `REVOKE`

Crie os papéis `role_coordenador` e `role_professor`, atribua privilégios aos papéis e associe os usuários:

```sql
CREATE ROLE role_coordenador;
CREATE ROLE role_professor;

GRANT USAGE ON SCHEMA dcl_lab TO role_coordenador, role_professor;
GRANT SELECT, UPDATE ON dcl_lab.professor TO role_coordenador;
GRANT SELECT ON dcl_lab.professor TO role_professor;

GRANT role_coordenador TO maria;
GRANT role_professor TO joao;
```

**Verificação manual de roles e privilégios:**
```sql
\du
\dp dcl_lab.professor
```

Para remover um papel de um usuário e revogar permissões:
```sql
REVOKE role_professor FROM joao;
REVOKE SELECT, UPDATE ON dcl_lab.professor FROM role_coordenador;
```

---

## 4. Limpeza Final do Ambiente de Teste

Volte para `postgres` (se necessário), remova o schema `dcl_lab` e remova os usuários/papéis criados:

```sql
\c estudos_db postgres
DROP SCHEMA IF EXISTS dcl_lab CASCADE;
DROP ROLE IF EXISTS joao;
DROP ROLE IF EXISTS maria;
DROP ROLE IF EXISTS role_coordenador;
DROP ROLE IF EXISTS role_professor;
```

**Verificação final:**
```sql
\dn
\du
```
*Resultado esperado:* O schema `dcl_lab` e as *roles* `joao`, `maria`, `role_coordenador` e `role_professor` não aparecem mais.

# Laboratório Prático: `CREATE VIEW` para Exposição Segura de Colunas no PostgreSQL (`psql`)

Este roteiro mostra como usar `CREATE VIEW` no terminal `psql` do contêiner Docker do PostgreSQL para expor apenas colunas não sensíveis de uma tabela (ocultando atributos como `cpf`, `salario` ou dados pessoais) e controlar o acesso do usuário por meio da *view*, sem dar leitura direta à tabela base.

---

## 1. Acesso ao `psql` e Preparação do Ambiente

Conecte-se ao PostgreSQL rodando no Docker como superusuário (`postgres`) e crie o schema `view_segura_lab`, a tabela com dados sensíveis e o usuário de teste:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS view_segura_lab;
SET search_path TO view_segura_lab, public;

DROP VIEW IF EXISTS vw_professores_publico;
DROP TABLE IF EXISTS professor;
DROP ROLE IF EXISTS usuario_consulta;

CREATE TABLE professor (
    id_professor INT PRIMARY KEY,
    cpf VARCHAR(14) NOT NULL,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60) NOT NULL,
    salario NUMERIC(10, 2) NOT NULL,
    email_institucional VARCHAR(120) NOT NULL
);

INSERT INTO professor (id_professor, cpf, nome, departamento, salario, email_institucional) VALUES
    (1, '111.111.111-11', 'Ana Paula',  'Matemática', 9500.00, 'ana.paula@instituicao.edu.br'),
    (2, '222.222.222-22', 'Bruno Lima', 'Computação', 8800.00, 'bruno.lima@instituicao.edu.br'),
    (3, '333.333.333-33', 'Carla Dias', 'História',   7900.00, 'carla.dias@instituicao.edu.br');

CREATE ROLE usuario_consulta LOGIN PASSWORD 'senha_consulta';
```

**Verificação manual da carga:**
```sql
\dt view_segura_lab.*
SELECT id_professor, nome, departamento FROM professor ORDER BY id_professor;
```
*Resultado esperado:* A tabela `professor` existe no schema `view_segura_lab` e contém `3` registros.

---

## 2. Criar a `VIEW` Expondo Apenas Colunas Seguras

Crie a view `vw_professores_publico` projetando somente `id_professor`, `nome`, `departamento` e `email_institucional` — omitindo `cpf` e `salario` (e, se desejar, filtrando registros ativos com `WHERE`):

```sql
CREATE VIEW view_segura_lab.vw_professores_publico AS
SELECT
    id_professor,
    nome,
    departamento,
    email_institucional
FROM view_segura_lab.professor
ORDER BY id_professor;
```

**Verificação manual da view:**
```sql
\dv view_segura_lab.*
\d view_segura_lab.vw_professores_publico
SELECT * FROM view_segura_lab.vw_professores_publico;
```
*Comprovação manual:* `\dv` lista `vw_professores_publico` como `view`, e `\d` mostra apenas as 4 colunas projetadas — `cpf` e `salario` não fazem parte da definição da view.

---

## 3. Conceder Acesso Apenas à `VIEW` (Sem Acesso Direto à Tabela Base)

Conceda `USAGE` no schema e `SELECT` **apenas** na view `vw_professores_publico` para `usuario_consulta`:

```sql
GRANT USAGE ON SCHEMA view_segura_lab TO usuario_consulta;
GRANT SELECT ON view_segura_lab.vw_professores_publico TO usuario_consulta;
```

**Verificação manual alternando para `usuario_consulta`:**
```sql
\c estudos_db usuario_consulta
SET search_path TO view_segura_lab;

-- 1. Consulta na view funciona e exibe apenas colunas seguras
SELECT * FROM vw_professores_publico;

-- 2. Tentativa de ler a tabela base diretamente falha (sem SELECT na tabela)
SELECT * FROM professor;

-- 3. Tentativa de acessar coluna sensível (salario) falha
SELECT nome, salario FROM vw_professores_publico;
```
*Comprovação manual:*
* O `SELECT * FROM vw_professores_publico` retorna os dados permitidos.
* O `SELECT * FROM professor` retorna `ERROR: permission denied for table professor`.
* O `SELECT nome, salario FROM vw_professores_publico` retorna `ERROR: column "salario" does not exist`.

Volte para o usuário `postgres` antes de prosseguir:
```sql
\c estudos_db postgres
SET search_path TO view_segura_lab;
```

---

## 4. Atualizar e Remover a `VIEW` (`CREATE OR REPLACE VIEW` / `DROP VIEW`)

Se precisar adicionar ou remover colunas da view posteriormente, use `CREATE OR REPLACE VIEW` (lembrando que, para alterar a ordem ou remover colunas existentes sem recriar, `DROP VIEW` seguido de `CREATE VIEW` é mais direto):

```sql
-- Exemplo: recriar a view removendo também o e-mail e mantendo apenas nome e departamento
DROP VIEW view_segura_lab.vw_professores_publico;

CREATE VIEW view_segura_lab.vw_professores_publico AS
SELECT
    id_professor,
    nome,
    departamento
FROM view_segura_lab.professor
ORDER BY nome;

-- Reaplica o privilégio de leitura na view recriada
GRANT SELECT ON view_segura_lab.vw_professores_publico TO usuario_consulta;
```

**Verificação manual:**
```sql
\d view_segura_lab.vw_professores_publico
```
*Resultado esperado:* A view exibe somente `id_professor`, `nome` e `departamento`.

---

## 5. Limpeza Final do Ambiente de Teste

```sql
\c estudos_db postgres
DROP SCHEMA IF EXISTS view_segura_lab CASCADE;
DROP ROLE IF EXISTS usuario_consulta;
```

**Verificação final:**
```sql
\dn
\du
```
*Resultado esperado:* O schema `view_segura_lab` e o usuário `usuario_consulta` não constam mais no banco.

# Laboratório Prático: SQL Avançado (Subconsultas, CTEs, Views, Procedures e Triggers) no PostgreSQL (`psql`)

Este roteiro consolida na prática no terminal `psql` do contêiner Docker do PostgreSQL os conceitos de **consultas aninhadas**, **CTEs (`WITH`)**, **views e materialized views**, **stored procedures (`PL/pgSQL`)** e **triggers (`ECA`)**, com verificações manuais em cada etapa.

---

## 1. Acesso ao `psql` e Preparação do Ambiente

Acesse o terminal interativo do PostgreSQL no Docker e execute o script abaixo para criar o schema `sql_avancado_lab` e popular as tabelas de estudo:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS sql_avancado_lab;
SET search_path TO sql_avancado_lab, public;

DROP TABLE IF EXISTS vendas;
DROP TABLE IF EXISTS produtos;
DROP TABLE IF EXISTS auxiliar;
DROP TABLE IF EXISTS professor;
DROP TABLE IF EXISTS funcionario;

CREATE TABLE professor (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    idade INT
);

CREATE TABLE auxiliar (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    idade INT
);

CREATE TABLE funcionario (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    tipo_contrato VARCHAR(30) NOT NULL
);

CREATE TABLE produtos (
    id INT PRIMARY KEY,
    nome VARCHAR(80) NOT NULL,
    estoque INT NOT NULL CHECK (estoque >= 0)
);

CREATE TABLE vendas (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    produto_id INT NOT NULL REFERENCES produtos(id),
    quantidade INT NOT NULL CHECK (quantidade > 0),
    data_venda TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO professor (id, nome, departamento, idade) VALUES
    (1, 'Ana',      'Matemática', 45),
    (2, 'Alex',     'Matemática', 31),
    (3, 'Marcos',   'Matemática', 32),
    (4, 'Bruno',    'Humanas',    28),
    (5, 'Clara',    'Física',     38),
    (6, 'Sem Dept', NULL,         40);

INSERT INTO auxiliar (id, nome, departamento, idade) VALUES
    (1, 'Lucas',  'Matemática', 22),
    (2, 'Marina', 'Matemática', 26),
    (3, 'Pedro',  'Humanas',    30),
    (4, 'Julia',  'Letras',     24);

INSERT INTO funcionario (id, nome, tipo_contrato) VALUES
    (1, 'Helena Silva', 'temporario'),
    (2, 'Rafael Costa', 'permanente');

INSERT INTO produtos (id, nome, estoque) VALUES
    (1, 'Teclado Mecânico', 10),
    (2, 'Mouse Sem Fio',    4);
```

**Verificação manual da carga inicial:**
```sql
SELECT 'professor' AS tabela, COUNT(*) FROM professor
UNION ALL
SELECT 'auxiliar', COUNT(*) FROM auxiliar
UNION ALL
SELECT 'funcionario', COUNT(*) FROM funcionario
UNION ALL
SELECT 'produtos', COUNT(*) FROM produtos;
```
*Resultado esperado:* `professor = 6`, `auxiliar = 4`, `funcionario = 2` e `produtos = 2`.

---

## 2. Consultas Aninhadas (`IN`, Tabela Derivada, Escalar, `ALL`, `ANY` e Correlacionadas)

### 2.1. Subconsulta com `IN` e Tabela Derivada (`FROM (...) AS alias`)

```sql
-- 1. Professores em departamentos que possuem ao menos um auxiliar (via IN)
SELECT id, nome, departamento, idade
FROM professor
WHERE departamento IN (
    SELECT departamento
    FROM auxiliar
    WHERE departamento IS NOT NULL
)
ORDER BY id;

-- 2. Tabela derivada no FROM: pareamento professor + auxiliar do mesmo departamento
SELECT pa.nome_prof, pa.nome_aux, pa.departamento
FROM (
    SELECT
        p.nome AS nome_prof,
        a.nome AS nome_aux,
        p.departamento
    FROM professor p
    JOIN auxiliar a
        ON p.departamento = a.departamento
) AS pa
ORDER BY pa.nome_prof, pa.nome_aux;
```

**Verificação manual:**
* Em `1`, retornam os professores de `Matemática` e `Humanas` (departamentos presentes em `auxiliar`); `Clara` (`Física`) e `Sem Dept` (`NULL`) ficam de fora.
* Em `2`, cada professor é exibido junto com o(s) auxiliar(es) do mesmo departamento.

### 2.2. Subconsulta Escalar no `SELECT` e Quantificadores `ALL` e `ANY` (`SOME`)

```sql
-- 3. Subconsulta escalar no SELECT: idade individual vs. média geral de idade dos professores
SELECT
    nome,
    idade,
    ROUND((SELECT AVG(idade) FROM professor), 2) AS media_idade_geral
FROM professor
ORDER BY id;

-- 4. > ALL: mais velho que TODOS os auxiliares (equivale a > MAX(idade) dos auxiliares)
SELECT nome, idade, departamento
FROM professor
WHERE idade > ALL (
    SELECT idade FROM auxiliar WHERE idade IS NOT NULL
)
ORDER BY id;

-- 5. > ANY: mais velho que PELO MENOS UM auxiliar (equivale a > MIN(idade) dos auxiliares)
SELECT nome, idade, departamento
FROM professor
WHERE idade > ANY (
    SELECT idade FROM auxiliar WHERE idade IS NOT NULL
)
ORDER BY id;

-- 6. = ANY: logicamente equivalente a IN
SELECT nome, idade
FROM professor
WHERE idade = ANY (
    SELECT idade FROM auxiliar WHERE idade IS NOT NULL
);
```

**Verificação manual:**
* Como as idades em `auxiliar` são `22, 26, 30, 24`, o filtro `> ALL` exige `idade > 30` (`Ana = 45`, `Alex = 31`, `Marcos = 32`, `Clara = 38`, `Sem Dept = 40`).
* O filtro `> ANY` exige `idade > 22`, incluindo também `Bruno` (`idade = 28`).

### 2.3. Subconsultas Correlacionadas e `EXISTS` / `NOT EXISTS`

```sql
-- 7. Correlacionada: professores mais velhos que a média de idade dos auxiliares do MESMO departamento
SELECT p.nome, p.idade, p.departamento
FROM professor p
WHERE p.idade > (
    SELECT AVG(a.idade)
    FROM auxiliar a
    WHERE a.departamento = p.departamento
)
ORDER BY p.id;

-- 8. EXISTS: professores em departamentos que têm pelo menos um auxiliar
SELECT p.nome, p.departamento
FROM professor p
WHERE EXISTS (
    SELECT 1
    FROM auxiliar a
    WHERE a.departamento = p.departamento
)
ORDER BY p.id;

-- 9. NOT EXISTS: professores em departamentos SEM nenhum auxiliar (seguro com NULL)
SELECT p.nome, p.departamento
FROM professor p
WHERE NOT EXISTS (
    SELECT 1
    FROM auxiliar a
    WHERE a.departamento = p.departamento
)
ORDER BY p.id;
```

**Verificação manual:**
* Em `7`, no departamento `Matemática`, a média dos auxiliares `Lucas (22)` e `Marina (26)` é `24.0`; os professores de `Matemática` com idade acima de `24.0` são `Ana (45)`, `Alex (31)` e `Marcos (32)`.
* Em `9`, retornam `Clara` (`Física`) e `Sem Dept` (`NULL`), pois nenhum auxiliar está nesses departamentos.

---

## 3. CTEs (`WITH`), Escopo e Recursão (`WITH RECURSIVE`)

### 3.1. Escopo da CTE (válida apenas na instrução imediata)

```sql
-- 1. CTE usada na consulta imediata
WITH departamentos_auxiliares AS (
    SELECT DISTINCT departamento
    FROM auxiliar
    WHERE departamento IS NOT NULL
)
SELECT p.id, p.nome, p.departamento
FROM professor p
WHERE p.departamento IN (SELECT departamento FROM departamentos_auxiliares)
ORDER BY p.id;

-- 2. Tentativa de consultar a CTE em outra instrução (deve gerar ERRO)
SELECT * FROM departamentos_auxiliares;
```
*Comprovação manual:* A segunda consulta retorna `ERROR: relation "departamentos_auxiliares" does not exist`, confirmando que a CTE existe apenas durante a instrução em que foi declarada.

### 3.2. Expansão: CTE Recursiva (`WITH RECURSIVE`) para Sequências e Hierarquias

```sql
WITH RECURSIVE calendario_semana AS (
    SELECT DATE '2026-12-01' AS dia
    UNION ALL
    SELECT (dia + INTERVAL '1 day')::date
    FROM calendario_semana
    WHERE dia < DATE '2026-12-07'
)
SELECT dia, TO_CHAR(dia, 'Day') AS dia_semana
FROM calendario_semana
ORDER BY dia;
```
*Comprovação manual:* Gera os 7 dias de `2026-12-01` a `2026-12-07` sem precisar de tabela auxiliar no banco.

---

## 4. `VIEW` vs. `MATERIALIZED VIEW`

```sql
-- 1. View tradicional (consulta armazenada; reflete mudanças em tempo real)
CREATE OR REPLACE VIEW vw_professores_matematica AS
SELECT id, nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática';

-- 2. Materialized View (persiste resultado em disco; exige REFRESH para refletir novidades)
CREATE MATERIALIZED VIEW mv_professores_matematica AS
SELECT id, nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática';
```

**Verificação manual do comportamento dinâmico vs. estático:**
```sql
-- Insere um novo professor de Matemática
INSERT INTO professor (id, nome, departamento, idade)
VALUES (7, 'Beatriz', 'Matemática', 29);

-- View tradicional já mostra Beatriz imediatamente
SELECT COUNT(*) AS qtd_view FROM vw_professores_matematica;

-- Materialized View ainda mostra a contagem anterior até o REFRESH
SELECT COUNT(*) AS qtd_matview_antes FROM mv_professores_matematica;

-- Atualiza a Materialized View e confere novamente
REFRESH MATERIALIZED VIEW mv_professores_matematica;
SELECT COUNT(*) AS qtd_matview_depois FROM mv_professores_matematica;
```
*Comprovação manual:* `qtd_view` já inclui `Beatriz`, `qtd_matview_antes` mantém o valor antigo e `qtd_matview_depois` passa a incluir `Beatriz` após `REFRESH MATERIALIZED VIEW`.

---

## 5. Stored Procedure (`PL/pgSQL`) com Controle de Fluxo e Transação

No PostgreSQL, uma *stored procedure* em `PL/pgSQL` encapsula regras de negócio e pode executar `COMMIT` / `ROLLBACK` ou validar condições antes de alterar tabelas:

```sql
CREATE OR REPLACE PROCEDURE registrar_venda(
    IN p_produto_id INT,
    IN p_quantidade INT
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_estoque_atual INT;
BEGIN
    IF p_quantidade <= 0 THEN
        RAISE EXCEPTION 'Quantidade deve ser maior que zero (recebido: %)', p_quantidade;
    END IF;

    SELECT estoque
    INTO v_estoque_atual
    FROM produtos
    WHERE id = p_produto_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Produto ID % não encontrado.', p_produto_id;
    END IF;

    IF v_estoque_atual >= p_quantidade THEN
        INSERT INTO vendas (produto_id, quantidade, data_venda)
        VALUES (p_produto_id, p_quantidade, CURRENT_TIMESTAMP);

        UPDATE produtos
        SET estoque = estoque - p_quantidade
        WHERE id = p_produto_id;

        RAISE NOTICE 'Venda registrada com sucesso! Estoque anterior: %, novo estoque: %',
            v_estoque_atual, v_estoque_atual - p_quantidade;
    ELSE
        RAISE EXCEPTION 'Estoque insuficiente para produto ID % (disponível: %, solicitado: %).',
            p_produto_id, v_estoque_atual, p_quantidade;
    END IF;
END;
$$;
```

**Verificação manual da procedure:**
```sql
-- Cenário 1: venda válida de 3 unidades do produto ID 1 (estoque 10 -> 7)
CALL registrar_venda(1, 3);
SELECT id, nome, estoque FROM produtos WHERE id = 1;
SELECT id, produto_id, quantidade FROM vendas WHERE produto_id = 1;

-- Cenário 2: tentativa de venda acima do estoque (deve falhar e não alterar estoque)
CALL registrar_venda(1, 50);
```
*Comprovação manual:* Na venda de `3` unidades, `estoque` cai de `10` para `7` e a venda é gravada em `vendas`; na venda de `50` unidades, o PostgreSQL levanta exceção e mantém `estoque = 7`.

---

## 6. Triggers (`ECA`), `DISABLE` / `ENABLE` e `DROP TRIGGER`

No PostgreSQL, o gatilho segue o modelo **Evento (`AFTER INSERT OR UPDATE`) + Condição (`WHEN`) + Ação (`EXECUTE FUNCTION`)**:

```sql
-- 1. Função de gatilho que replica funcionário permanente para professor (evitando duplicidade)
CREATE OR REPLACE FUNCTION fn_replicar_funcionario_professor()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO professor (id, nome, departamento, idade)
    VALUES (NEW.id + 100, NEW.nome, 'Geral', 30)
    ON CONFLICT (id) DO UPDATE
        SET nome = EXCLUDED.nome;

    RETURN NEW;
END;
$$;

-- 2. Criação do trigger em nível de linha com condição WHEN
CREATE TRIGGER trg_replicar_funcionario_professor
AFTER INSERT OR UPDATE ON funcionario
FOR EACH ROW
WHEN (NEW.tipo_contrato = 'permanente')
EXECUTE FUNCTION fn_replicar_funcionario_professor();
```

**Verificação manual do trigger, desativação (`DISABLE`) e remoção (`DROP`):**
```sql
-- 1. Inserir funcionário permanente dispara o trigger
INSERT INTO funcionario (id, nome, tipo_contrato)
VALUES (3, 'Camila Torres', 'permanente');

SELECT id, nome FROM professor WHERE id = 103;

-- 2. Desativar o trigger temporariamente e testar nova inserção permanente
ALTER TABLE funcionario DISABLE TRIGGER trg_replicar_funcionario_professor;

INSERT INTO funcionario (id, nome, tipo_contrato)
VALUES (4, 'Lucas Mendes', 'permanente');

-- Não deve criar id = 104 em professor enquanto estiver desativado
SELECT id, nome FROM professor WHERE id = 104;

-- 3. Reativar o trigger e testar novamente
ALTER TABLE funcionario ENABLE TRIGGER trg_replicar_funcionario_professor;

UPDATE funcionario
SET tipo_contrato = 'permanente'
WHERE id = 1;

SELECT id, nome FROM professor WHERE id = 101;

-- 4. Remover o trigger e a função associada
DROP TRIGGER IF EXISTS trg_replicar_funcionario_professor ON funcionario;
DROP FUNCTION IF EXISTS fn_replicar_funcionario_professor();
```
*Comprovação manual:* `id = 103` é criado com o trigger ativo; `id = 104` não é criado quando o trigger está `DISABLE`; `id = 101` é criado após `ENABLE`; e ao final o gatilho é removido com `DROP TRIGGER`.

---

## 7. Limpeza Final do Schema de Teste

```sql
DROP SCHEMA IF EXISTS sql_avancado_lab CASCADE;
```

**Verificação final:**
```sql
\dn
```
*Resultado esperado:* `sql_avancado_lab` não aparece mais na lista de schemas.