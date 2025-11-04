# Postech - Fase 4: Tech Challenge (Frontend Mobile)

![React Native](https://img.shields.io/badge/React_Native-0.7x-blue?logo=react)

Este repositório contém o código-fonte do **frontend mobile** para o Tech Challenge da Fase 04 do curso de Pós-Graduação da POSTECH. 

O objetivo deste projeto é desenvolver uma interface gráfica mobile robusta, intuitiva e eficiente utilizando **React Native**

Esta aplicação servirá como interface para o sistema de blogging (cujo back-end em Node.js e front-end web em React foram desenvolvidos em fases anteriores), permitindo que docentes e estudantes interajam com os diversos endpoints REST já implementados.

# ✨ Funcionalidades Implementadas

A interface gráfica mobile inclui as seguintes páginas e funcionalidades

## Posts (Público)
- **Página Principal**: Exibe uma lista de todos os posts disponíveis, mostrando título, autor e breve descrição.
- **Busca**: Campo de busca para filtrar posts por palavras-chave.
- **Leitura de Post**: Exibe o conteúdo completo de um post selecionado.

## Gerenciamento (Docentes)
- **Autenticação**: Implementação de login para professores.
- **Criação de Postagens**: Formulário para que professores possam criar novas postagens (título, conteúdo, autor).
- **Edição de Postagens**: Formulário para que docentes possam editar postagens existentes.
- **Página Administrativa**: Exibe uma lista de todas as postagens com opções para editar e excluir cada post.
- **Autorização**: Apenas usuários autenticados (docentes) podem acessar as páginas de criação, edição e administração.

# CRUD de Usuários
**Professores**: <br>
      - Formulário para cadastro de outros professores. <br>
      - Formulário para edição de docentes cadastrados. <br>
      - Listagem paginada de professores com botões de editar e excluir. <br><br>
**Estudantes**: <br>
      - Funcionalidades de CRUD (Criar, Editar, Listar com paginação, Excluir) replicadas para a gestão de alunos.

# 🔗 Integração com Back-End

A aplicação mobile realiza chamadas aos endpoints REST do back-end para:

  - Autenticação (Login).
  - Obter, criar, editar e excluir posts.
  - Obter, criar, editar e excluir alunos.
  - Obter, criar, editar e excluir professores.
  - Validar permissões (docentes podem modificar, alunos podem visualizar).

# 🏛️ Arquitetura da Aplicação
*(Conforme solicitado no item 4 da documentação )*

**[Esta seção deve ser preenchida pelo grupo]**

> Descreva aqui a estrutura de pastas do projeto (ex: `/src/screens`, `/src/components`, `/src/contexts`, `/src/services`, etc.).>
> Explique as decisões de arquitetura (ex: "Utilizamos a Context API para gerenciar o estado de autenticação do usuário...").>
> Detalhe como a estilização foi organizada.>
> Mencione como a comunicação com a API foi estruturada.

# 🚀 Como Rodar o Projeto

Siga as instruções abaixo para configurar e executar o projeto em seu ambiente de desenvolvimento.

## Pré-requisitos
* [Node.js](https://nodejs.org/en/) (v18 ou superior)
* [Yarn](https://yarnpkg.com/) ou [NPM](https://www.npmjs.com/)
* Ambiente de desenvolvimento React Native configurado (Android Studio / Xcode).
* Acesso ao servidor back-end da aplicação.

## Guia de Uso (Setup Inicial)
*(Conforme solicitado no item 4 da documentação)*

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/carol-moreira/TC4-frontend-fiap.git
    cd TC4-frontend-fiap
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    # ou
    yarn install
    ```

3.  **Configure as variáveis de ambiente:**
    1. Crie um arquivo `.env` na raiz do projeto.
    2. Adicione a URL base da sua API de back-end:
    ```
    API_URL=[http://seu-backend-em-node.com/api](http://seu-backend-em-node.com/api)
    ```

4.  **Inicie o Metro Bundler:**
    ```bash
    npx react-native start
    ```

5.  **Execute o aplicativo (em outra janela do terminal):**

    * **Para Android:**
        ```bash
        npx react-native run-android
        ```
    * **Para iOS:**
        ```bash
        npx react-native run-ios
        ```

# 👥 Equipe & Créditos

Este projeto foi desenvolvido em grupo por:

  - [Bruna da Silva Moura]
  - [Carolina de Sousa Rodrigues Moreira]
  - [Fernanda Vieira Magalhães]

# 🚀 Lições Aprendidas
  - **PREENCHER**
  - **PREENCHER**
  - **PREENCHER**
  - **PREENCHER**
  - **PREENCHER**
