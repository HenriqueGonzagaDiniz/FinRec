# Pirangueiro

O Pirangueiro é um aplicativo de finanças pessoais para ajudar você a organizar seu dinheiro de forma simples e tranquila.

## Como rodar o projeto

### 1. Instale o Node.js e o npm

Use o **Node.js v26.14.0** e o **npm 11.21.3**.

No Windows, você pode usar o instalador `.msi` da versão indicada ou instalar pelo Prompt de Comando (CMD) com o NVM for Windows. [Download do Node.js](https://nodejs.org/en/download) · [NVM for Windows](https://github.com/nvm-windows/nvm)

Com o NVM for Windows instalado, abra um novo Prompt de Comando como administrador e execute:

```bat
nvm install 26.14.0
nvm use 26.14.0
```

Confira as versões instaladas:

```bat
node --version
npm --version
```

O resultado esperado é `v26.14.0` para o Node.js e `11.21.3` para o npm. Se o npm mostrar outra versão, instale a versão do projeto e confira novamente. [Documentação do npm install](https://docs.npmjs.com/cli/v11/commands/npm-install/)

```bat
npm install --global npm@11.21.3
npm --version
```

### 2. Instale as dependências do projeto

Com o Git instalado, clone o repositório e entre na pasta `Pirangueiro`. Se você já tem o projeto, abra o terminal nessa pasta e execute apenas o último comando.

```bash
git clone https://github.com/SrPedro29/Pirangueiro.git
cd Pirangueiro

npm ci --include=dev
```

O comando instala **Next.js**, **React** (`react`), **React DOM** (`react-dom`) e o **Prettier** (`prettier`), que é uma dependência de desenvolvimento. As versões são as registradas no [`package-lock.json`](package-lock.json). [Documentação do npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/)

### 3. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) ou use o endereço exibido no terminal. Para encerrar o servidor, pressione `Ctrl+C`.

## Configuração do VS Code

Abra a pasta `Pirangueiro` no VS Code. Na aba **Extensões** (`Ctrl+Shift+X` no Windows), procure pelo identificador de cada extensão e clique em **Instalar**.

- `esbenp.prettier-vscode` formata o código. [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- `editorconfig.editorconfig` aplica as regras do [`.editorconfig`](.editorconfig), que define a indentação de dois espaços. [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

No VS Code, abra **Configurações** (`Ctrl+,` no Windows) e selecione a aba **Espaço de Trabalho**. Na busca, defina **Editor: Default Formatter** como **Prettier - Code formatter**, ative **Editor: Format On Save** e defina **Files: Auto Save** como `off`. [Configurações do VS Code](https://code.visualstudio.com/docs/configure/settings)

### Formatação pelo terminal

```bash
npm run lint:check  # Verifica a formatação
npm run lint:fix    # Formata os arquivos
```
