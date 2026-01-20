# Atividade 1 - TypeScript com Yarn

Projeto TypeScript gerenciado com Yarn que demonstra instalação, configuração e compilação básica.

## 📋 Pré-requisitos

- Node.js instalado (v20 ou superior)
- Yarn 4.9.1+ (já configurado no projeto via `packageManager`)

## 🚀 Instalação

1. Clone o repositório
2. Instale as dependências:

```bash
yarn install
```

## 📦 Dependências

- **readline-sync**: Para leitura interativa de entrada do usuário
- **typescript**: Compilador TypeScript
- **@types/readline-sync**: Tipos TypeScript para readline-sync

## 🔧 Comandos Disponíveis

### Compilar o código TypeScript

```bash
yarn build
```

Compila `index.ts` e gera o arquivo `index.js`

### Executar o programa

```bash
yarn start
```

Executa o arquivo JavaScript compilado

### Compilar e executar em um único comando

```bash
yarn dev
```

Compila o TypeScript e executa automaticamente

## ⚠️ Importante: Yarn PnP

Este projeto usa **Yarn Plug'n'Play (PnP)**, que não cria a pasta `node_modules`. Por isso:

✅ **Execute sempre com Yarn:**

```bash
yarn node index.js
# ou
yarn start
```

❌ **NÃO funciona diretamente:**

```bash
node index.js  # Erro: Cannot find module 'readline-sync'
```

## 📝 Estrutura do Projeto

```
atividade1_jadson/
├── index.ts           # Código-fonte TypeScript
├── index.js           # Código compilado JavaScript (gerado)
├── package.json       # Configuração do projeto e dependências
├── tsconfig.json      # Configuração do TypeScript
└── yarn.lock          # Lock file das dependências
```

## 🎯 Exemplo de Uso

```bash
$ yarn dev
Digite o nome: Paulo
Digite a idade: 25
Olá mundo de DEVs!!!
O nome digitado foi:  Paulo
A idade digitada foi:  25
```

## 📚 Referências

- [TypeScript Oficial](https://www.typescriptlang.org/)
- [TypeScript no VS Code](https://code.visualstudio.com/docs/languages/typescript)
- [Yarn PnP](https://yarnpkg.com/features/pnp)
