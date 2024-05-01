# Django

![image](https://github.com/ES2-UFPI/TalentSpotAI/assets/99369195/4fdf7727-8ee6-438a-8f69-4255e82af8af)

## 1. Preparação do Ambiente de Trabalho

Para começar a trabalhar com Django, é necessário configurar o ambiente de desenvolvimento, ou seja, instalar o Python. Aqui estão os passos básicos:

### 1.1 Instalação do Python

### 1.1.1 Windows

1. Baixe o Python de acordo com seu sistema operacional. Você pode encontrar o instalador no site oficial do Python: [https://www.python.org/](https://www.python.org/).

2. Ao instalar, selecione a oplão "Add Python to PATH".

![image](https://github.com/ES2-UFPI/TalentSpotAI/assets/99369195/751c82b2-6fe3-42f3-b99b-56a55c4ab252)

3. Para verificar se a instalação foi bem sucedida, abra o cmd.

![image](https://github.com/ES2-UFPI/TalentSpotAI/assets/99369195/f246e6cc-99a8-4db9-a2a9-db098d6470f0)

Digite o comando: 

```cmd
python --version
```

![image](https://github.com/ES2-UFPI/TalentSpotAI/assets/99369195/aeac2e0f-f16d-4f74-852a-e799344a4e1e)

### 1.1.2 Linux

Para instalação no linux, será utilizado os seguintes comandos:

```cmd
sudo apt-get update
sudo apt-get install python3
```

Para verifucar se a instalação foi bem sucedida, digite no prompt de comando: 

```cmd
python --version
```

### 1.2 Instalação do Django

1. Abra o cmd (com permissão de adminstrador) e digite o comando:

```cmd
pip install django
```

2. Para verificar se o Django foi instalado corretamente basta seguir esses seguintes comandos:

```cmd
python
```

```cmd
import Django
django.VERSION
```

## 2. Principais comandos no Django

### 2.1 Criar Projeto

1. Para a criação de um projeto no Django utiliza-se o comando:

```cmd
django-admin startproject nome_do_projeto
```

### 2.2 Criar Aplicação

1. Com o Projeto criado, é possivel criar uma ou várias aplicação ao projeto utilizando o seguinte comando:

```cmd
python manage.py startapp nome_da_app
```

### 2.3 Criar Migração

1. Ao determinar as entidades do projeto, é necessário criar tabelas que representem essas entidades no banco de dados. O comando para essa criação é o seguinte:

```cmd
python manage.py makemigrations
```

Esse comando irá mostrar a estrutura de classes definidas no arquivo models.py e criará arquivos de migração de cada classe.

### 2.4 Executar Migrações

1. Com a criação dos arquivos que definem a estrutura de cada entidade no banco de dados é possivel executar essas migrações com o seguinte comando:

```cmd
python manage.py migrate
```

### 2.5 Executar Servidor de Desenvolvimento

1. Para a execução do servidor de desenvolvimento do Django utiliza-se o seguinte comando:

```cmd
python manage.py runserver
```

2. Será aberto um servidor no endereço http://localhost:8000.

### 2.6 Limpar Banco de Dados

1. Ao desenvolver nossa aplicação, é frequente a necessidade de limpar todos os dados do banco de dados para realizar novos testes. Para isso, utiliza-se o seguinte comando:

```cmd
python manage.py flush
```

# Vídeos
### Link do vídeo PostgreSQL:

<iframe width="560" height="315" 
src="https://youtu.be/4MZ3_xv4h4U"  
frameborder="0"  
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"  
allowfullscreen></iframe> 