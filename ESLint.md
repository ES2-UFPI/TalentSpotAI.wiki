# ESLint Tutorial

***
![image](https://blog.geekhunter.com.br/wp-content/uploads/2020/11/eslint.png)

***
## 1. Instalação:

* Abra o terminal e navegue até o diretório do seu projeto.
* Certifique-se de ter o npm instalado. Você pode verificar digitando npm --version no terminal.
* Em seguida, instale o ESLint localmente no seu projeto executando o seguinte comando: `npm install eslint --save-dev`

## Configuração:

* Após a instalação, configure o ESLint para o seu projeto executando: `npx eslint --init`
* O assistente de configuração irá fazer algumas perguntas sobre suas preferências de configuração. Você pode optar por seguir as configurações recomendadas ou personalizá-las de acordo com suas preferências.

## Execução:

* Após a configuração, você pode executar o ESLint para verificar seu código. Por exemplo, se você deseja verificar o arquivo 'index.js' no diretório do seu projeto, execute: `npx eslint index.js`
    * O ESLint irá analisar o arquivo e exibirá quaisquer problemas de estilo de código que encontrar.
* Se você quiser que o ESLint tente corrigir automaticamente os problemas de estilo de código que encontrar, você pode usar a opção --fix: `npx eslint --fix index.js`
    * Isso tentará corrigir automaticamente os problemas de estilo de código no arquivo 'index.js'.

