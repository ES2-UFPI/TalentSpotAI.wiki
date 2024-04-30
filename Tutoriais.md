Nesta página estão os tutoriais acerca das tecnologias usadas no desenvolvimento do TalentSpot AI

# PostgreSQL

## 1. Preparação do Ambiente de Trabalho

Para começar a trabalhar com PostgreSQL, é necessário configurar o ambiente de desenvolvimento. Aqui estão os passos básicos:

### Instalação do PostgreSQL:

1. Baixe e instale o PostgreSQL de acordo com seu sistema operacional. Você pode encontrar o instalador no site oficial do PostgreSQL: [https://www.postgresql.org/download/](https://www.postgresql.org/download/).

2. Durante a instalação, defina uma senha para o usuário administrador (postgres) quando solicitado.

3. Após a instalação, verifique se o PostgreSQL está em execução. Você pode fazer isso procurando o serviço "postgresql-x64-{versão}" na lista de serviços do sistema operacional.

4. Para verificar se o PostgreSQL foi instalado corretamente, abra o console do PostgreSQL (psql) ou utilize uma ferramenta gráfica como pgAdmin para se conectar ao servidor.

## 2. Exemplos (Como Usar)

#### Exemplo Básico (Hello World em SQL):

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

#### Exemplo de Persistência (local e servidor):

##### Persistência Local (Utilizando psql):

1. Abra o console do PostgreSQL (psql).
2. Conecte-se ao servidor digitando `\c nome_do_banco_de_dados`.
3. Execute comandos SQL para interagir com o banco de dados.

##### Persistência no Servidor (Utilizando uma linguagem de programação, como Python com psycopg2):

```python
import psycopg2

# Conectando ao banco de dados
conn = psycopg2.connect(
    dbname="nome_do_banco_de_dados",
    user="nome_do_usuario",
    password="sua_senha",
    host="localhost"
)

### #  Criando um cursor para executar comandos SQL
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

#### Exemplo que envolva comunicação com servidor:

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

Certifique-se de adaptar esses exemplos às suas necessidades específicas, como nomes de tabelas, campos e configurações de conexão. Além disso, lembre-se de praticar a segurança, como a utilização de prepared statements para evitar ataques de injeção de SQL.