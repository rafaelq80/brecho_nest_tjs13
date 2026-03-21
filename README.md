# Projeto Brechó - Backend com NestJS

<br />

<div align="center">
    <img src="https://i.imgur.com/icgjsRQ.png" title="source: imgur.com" width="50%"/>
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/github/languages/top/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/github/repo-size/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/github/languages/count/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/github/last-commit/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/github/issues/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/github/issues-pr/rafaelq80/brecho_nest_tjs13?style=flat-square" />
  <img src="https://img.shields.io/badge/status-construção-yellow" alt="Status: Em Construção">
</div>



<br />

## 1. Descrição

O **Brechó** é uma aplicação que permite **gerenciar um catálogo de produtos de moda e itens usados**, possibilitando cadastrar, consultar, atualizar e remover produtos, além de organizá-los por categorias.

Este projeto foi desenvolvido com fins educacionais, simulando o funcionamento de um **sistema de brechó online**, com o objetivo de praticar conceitos de **APIs REST utilizando NestJS e TypeScript**.

Entre os principais recursos de um brechó, destacam-se:

1. Cadastro, consulta, edição e remoção de produtos
2. Classificação dos produtos por categorias (exemplo: Moda Feminina, Calçados, Acessórios)
3. Organização do catálogo por tipo de item
4. Listagem de produtos por categoria

<br />

## 2. Sobre esta API

A API do **Brechó** foi desenvolvida utilizando **TypeScript** e o **framework NestJS**, seguindo princípios de **Arquitetura em Camadas, Injeção de Dependência e APIs REST**.

A aplicação fornece endpoints para gerenciamento dos recursos **Produto** e **Categoria**, permitindo a organização e consulta dos itens disponíveis no brechó.

<br />

### 2.1. Principais funcionalidades da API:

1. Consulta, criação e gerenciamento de categorias
2. Cadastro, edição, listagem e exclusão de produtos
3. Associação de produtos a categorias
4. Listagem de produtos por categoria
5. Estrutura pronta para expansão (exemplo: autenticação futura)  

<br />

## 3. Diagrama de Classes

O **Diagrama de Classes** representa a estrutura do sistema, mostrando classes, atributos e o relacionamento entre **Produto** e **Categoria**.

```mermaid
classDiagram
class Produto {
  - id : number
  - nome : string
  - tamanho : string
  - preco : number
  - foto : string
  - categoria : Categoria
}
class Categoria {
  - id : number
  - departamento : string
  - produtos : Produto[]
}
Categoria --> Produto : classifica
```

## 4. Diagrama Entidade-Relacionamento (DER)

O **DER** representa como os dados estão organizados no banco de dados relacional, incluindo tabelas e relacionamentos.

```mermaid
erDiagram
    tb_categorias ||--o{ tb_produtos : classifica
    tb_categorias {
        int id PK
        varchar departamento
    }
    tb_produtos {
        bigint id PK
        varchar nome
        varchar tamanho
        decimal preco
        varchar foto
        int categoria_id FK
    }
```

## 5. Tecnologias utilizadas

| Item                          | Descrição  |
| ----------------------------- | ---------- |
| **Runtime**                   | Node.js    |
| **Linguagem de programação**  | TypeScript |
| **Framework**                 | NestJS     |
| **ORM**                       | TypeORM    |
| **Banco de dados Relacional** | MySQL      |

## 6. Requisitos

Para executar o projeto localmente, você precisará ter instalado:

- [Node.js](https://nodejs.org/) (versão 18 ou superior)
- [MySQL](https://dev.mysql.com/downloads/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Insomnia](https://insomnia.rest/download)
- [Nest CLI](https://docs.nestjs.com/cli/overview)

Instalação do Nest CLI:

```bash
npm install -g @nestjs/cli
```

## 7. Como Executar o projeto

### 7.1. Clonando o Repositório

Clone o repositório do projeto:

```bash
git clone https://github.com/rafaelq80/brecho_nest_tjs13.git
```

Entre na pasta do projeto:

```bash
cd brecho_nest_tjs13
```

### 7.2. Instalando as dependências

Execute o comando abaixo para instalar as dependências do projeto:

```bash
npm install
```

### 7.3. Executando a aplicação

Para iniciar a aplicação em modo de desenvolvimento:

```bash
npm run start:dev
```

A aplicação será iniciada no endereço:

```
http://localhost:4000
```



## 8. Implementações Futuras

-  Consulta de produtos pelo maior e menor preço
-  Segurança completa da aplicação
-  Cobertura de testes
-  Deploy da aplicação

## 9. Contribuição

Este repositório faz parte de um projeto educacional, mas contribuições são bem-vindas. Caso tenha sugestões, correções ou melhorias, você pode:

- Criar uma **Issue**
- Enviar um **Pull Request**
- Compartilhar com outros desenvolvedores que estejam aprendendo **NestJS** e **APIs REST**

## 10. Contato

Desenvolvido por **Rafael**

Para dúvidas, sugestões ou colaborações, entre em contato via **GitHub** ou abra uma **issue** no repositório.