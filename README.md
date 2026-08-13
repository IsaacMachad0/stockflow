# StockFlow

Sistema de gerenciamento de estoque desenvolvido com **ASP.NET Core, Entity Framework Core, SQL Server e Blazor**.

## Sobre o projeto

O **StockFlow** é um projeto pessoal desenvolvido com o objetivo de praticar e demonstrar conhecimentos em desenvolvimento de software utilizando o **ecossistema .NET**.

O projeto busca oferecer uma solução simples e prática para gerenciamento de estoque, com foco em operações CRUD, persistência de dados, organização do código e evolução da arquitetura da aplicação.

## Funcionalidades

* Cadastro de produtos
* Listagem de produtos
* Busca de produtos
* Atualização de produtos
* Exclusão de produtos
* Controle de quantidade em estoque
* Filtros
* Paginação

## Tecnologias utilizadas

* **C#**
* **ASP.NET Core**
* **Entity Framework Core**
* **SQL Server**
* **Blazor**

## Arquitetura

O projeto utiliza uma estrutura organizada para separar responsabilidades e facilitar a manutenção e evolução da aplicação.

As principais camadas são:

* **Domain** — Entidades e regras de negócio
* **Application** — Lógica da aplicação e casos de uso
* **Infrastructure** — Acesso ao banco de dados e dependências externas
* **Presentation** — Interface da aplicação e endpoints

> A arquitetura poderá evoluir conforme o desenvolvimento do projeto.

## Como executar o projeto

### Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

* [.NET SDK](https://dotnet.microsoft.com/download)
* SQL Server
* Visual Studio ou Visual Studio Code

### Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/stockflow.git
```

Entre no diretório do projeto:

```bash
cd stockflow
```

### Restaurar as dependências

```bash
dotnet restore
```

### Configurar o banco de dados

Configure a string de conexão do SQL Server no arquivo de configuração da aplicação.

Exemplo:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=StockFlow;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

> Altere a string de conexão de acordo com a configuração do seu SQL Server.

### Aplicar as migrations

Caso as migrations do Entity Framework Core estejam configuradas:

```bash
dotnet ef database update
```

### Executar a aplicação

```bash
dotnet run
```

A aplicação estará disponível no endereço informado pelo terminal.

## Roadmap

* [x] Configuração inicial do projeto
* [ ] CRUD de produtos
* [ ] Gerenciamento de estoque
* [ ] Filtros
* [ ] Paginação
* [ ] Testes automatizados
* [ ] Documentação da API com Swagger
* [ ] Logging
* [ ] Versionamento da API
* [ ] Suporte ao Docker

## Status do projeto

🚧 **Em desenvolvimento**

O StockFlow está em desenvolvimento e receberá novas funcionalidades, melhorias e refinamentos arquiteturais ao longo do projeto.

## Objetivo

O StockFlow faz parte do meu portfólio e da minha jornada de aprendizado em **Engenharia de Software**.

O projeto tem como objetivo desenvolver experiência prática com **C#, ASP.NET Core, Entity Framework Core, SQL Server e arquitetura de aplicações .NET**.

## Autor

**Isaac Machado**

Estudante de Engenharia de Software com foco em **desenvolvimento backend e full-stack utilizando .NET**.

---
