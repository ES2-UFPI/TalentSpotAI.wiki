Nesta página estão os tutoriais acerca das tecnologias usadas no desenvolvimento do TalentSpot AI

# PostgreSQL

![image](https://github.com/ES2-UFPI/TalentSpotAI/assets/91901787/6c45026f-9cff-4ee9-9c80-73d49183f0ac)

## 1. Preparação do Ambiente de Trabalho

Para começar a trabalhar com PostgreSQL, é necessário configurar o ambiente de desenvolvimento. Aqui estão os passos básicos:

### Instalação do PostgreSQL:

1. Baixe e instale o PostgreSQL de acordo com seu sistema operacional. Você pode encontrar o instalador no site oficial do PostgreSQL: [https://www.postgresql.org/download/](https://www.postgresql.org/download/).

2. Durante a instalação, defina uma senha para o usuário administrador (postgres) quando solicitado.

3. Após a instalação, verifique se o PostgreSQL está em execução. Você pode fazer isso procurando o serviço "postgresql-x64-{versão}" na lista de serviços do sistema operacional.

4. Para verificar se o PostgreSQL foi instalado corretamente, abra o console do PostgreSQL (psql) ou utilize uma ferramenta gráfica como pgAdmin para se conectar ao servidor.

## 2. Integração com o Render

A definir

## 3. Exemplos de Como Usar

### Exemplo Básico (Hello World em SQL):

```sql
-- Criação de uma tabela simples
CREATE TABLE exemplo (
    id SERIAL PRIMARY KEY,
    mensagem TEXT
);

-- Inserindo dados na tabela
INSERT INTO exemplo (mensagem) VALUES ('Olá, mundo!');

-- Selecionando todos os dados da tabela
SELECT * FROM exemplo;
```

### Exemplo de Persistência (local e servidor):

#### Persistência Local (Utilizando psql):

1. Abra o console do PostgreSQL (psql).
2. Conecte-se ao servidor digitando `\c nome_do_banco_de_dados`.
3. Execute comandos SQL para interagir com o banco de dados.

#### Persistência no Servidor (Utilizando uma linguagem de programação, como Python com psycopg2):

```python
import psycopg2

# Conectando ao banco de dados
conn = psycopg2.connect(
    dbname="nome_do_banco_de_dados",
    user="nome_do_usuario",
    password="sua_senha",
    host="localhost"
)

## #  Criando um cursor para executar comandos SQL
cur = conn.cursor()

# Exemplo de inserção de dados
cur.execute("INSERT INTO exemplo (mensagem) VALUES (%s)", ("Olá, mundo!",))

# Exemplo de consulta de dados
cur.execute("SELECT * FROM exemplo")
rows = cur.fetchall()
for row in rows:
    print(row)

# Fechando a conexão
conn.commit()
cur.close()
conn.close()
```

### Exemplo que envolva comunicação com servidor:

Para um exemplo de comunicação com o servidor, considere uma aplicação web que interage com o PostgreSQL para armazenar e recuperar dados de usuários. Aqui está um exemplo simplificado em Python utilizando Flask e psycopg2:

```python
from flask import Flask, request, jsonify
import psycopg2

app = Flask(__name__)

# Conexão com o banco de dados
conn = psycopg2.connect(
    dbname="nome_do_banco_de_dados",
    user="nome_do_usuario",
    password="sua_senha",
    host="localhost"
)

# Endpoint para adicionar um usuário
@app.route('/usuario', methods=['POST'])
def adicionar_usuario():
    data = request.get_json()
    nome = data['nome']
    email = data['email']
    cur = conn.cursor()
    cur.execute("INSERT INTO usuarios (nome, email) VALUES (%s, %s)", (nome, email))
    conn.commit()
    cur.close()
    return jsonify({'message': 'Usuário adicionado com sucesso'})

# Endpoint para obter todos os usuários
@app.route('/usuarios', methods=['GET'])
def obter_usuarios():
    cur = conn.cursor()
    cur.execute("SELECT * FROM usuarios")
    rows = cur.fetchall()
    usuarios = [{'id': row[0], 'nome': row[1], 'email': row[2]} for row in rows]
    cur.close()
    return jsonify(usuarios)

if __name__ == '__main__':
    app.run(debug=True)
```

## 4. Outros Comandos Presentes no PostgreSQL

Os comandos a seguir são aqueles mais comumente usados.

1. **Conectar ao Banco de Dados**:
   ```sql
   psql -U nome_do_usuario -d nome_do_banco_de_dados -h host -p porta
   ```

2. **Criar um Banco de Dados**:
   ```sql
   CREATE DATABASE nome_do_banco_de_dados;
   ```

3. **Excluir um Banco de Dados**:
   ```sql
   DROP DATABASE nome_do_banco_de_dados;
   ```

8. **Criar uma Tabela**:
   ```sql
   CREATE TABLE nome_da_tabela (
       coluna1 tipo_de_dado1,
       coluna2 tipo_de_dado2,
       ...
   );
   ```

9. **Excluir uma Tabela**:
   ```sql
   DROP TABLE nome_da_tabela;
   ```

10. **Inserir Dados em uma Tabela**:
    ```sql
    INSERT INTO nome_da_tabela (coluna1, coluna2, ...) VALUES (valor1, valor2, ...);
    ```

11. **Selecionar Dados de uma Tabela**:
    ```sql
    SELECT * FROM nome_da_tabela;
    ```

12. **Atualizar Dados em uma Tabela**:
    ```sql
    UPDATE nome_da_tabela SET coluna1 = novo_valor WHERE condição;
    ```

13. **Excluir Dados de uma Tabela**:
    ```sql
    DELETE FROM nome_da_tabela WHERE condição;
    ```

14. **Criar um Índice**:
    ```sql
    CREATE INDEX nome_do_indice ON nome_da_tabela (coluna);
    ```

15. **Excluir um Índice**:
    ```sql
    DROP INDEX nome_do_indice;
    ```

16. **Criar uma Sequência (Serial)**:
    ```sql
    CREATE SEQUENCE nome_da_sequencia START valor_inicial;
    ```

17. **Alterar uma Sequência (Serial)**:
    ```sql
    ALTER SEQUENCE nome_da_sequencia RESTART WITH novo_valor;
    ```

18. **Renomear uma Tabela**:
    ```sql
    ALTER TABLE nome_da_tabela RENAME TO novo_nome;
    ```

19. **Renomear uma Coluna**:
    ```sql
    ALTER TABLE nome_da_tabela RENAME COLUMN nome_antigo TO novo_nome;
    ```

20. **Adicionar uma Coluna**:
    ```sql
    ALTER TABLE nome_da_tabela ADD nome_da_coluna tipo_de_dado;
    ```

# Vídeos
### Link do vídeo PostgreSQL: Não consegui executar na minha máquina, tentarei mais tarde
