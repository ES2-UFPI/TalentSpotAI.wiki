# Prettier Tutorial

![image](https://www.mundojs.com.br/wp-content/uploads/2020/02/prettier.png)

## 1. Instalação:

* Abra o terminal na raiz do seu projeto. 
* Certifique-se de ter o npm instalado. Você pode verificar digitando npm --version no terminal.
* Execute o seguinte comando: `npm install --save-dev --save-exact prettier`

## Configuração:

* Após a instalação, crie um arquivo de configuração chamado '.prettierrc' na raiz do seu projeto. Este arquivo será usado para definir as configurações de formatação do Prettier. Aqui está um exemplo básico de configuração:
```python
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "printWidth": 80
}
```
## Execução:

* Você pode executar o Prettier manualmente em arquivos específicos ou em todo o projeto. Para formatar um único arquivo, use o comando: `npx prettier --write caminho/do/seu/arquivo.js`
* Para formatar todos os arquivos do projeto, você pode usar: `npx prettier --write .`


