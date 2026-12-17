# Omni-Api — Backend do OmniMarket

API do projeto acadêmico **OmniMarket**, marketplace desenvolvido como TCC do curso Técnico em Desenvolvimento de Sistemas na ETEC Professor Horácio Augusto da Silveira.

Este repositório contém uma versão independente do backend. A solução integrada com frontend, backend e documentação está em [Omnimarket](https://github.com/Lschanhi/Omnimarket).

## Recursos

- Autenticação JWT, gestão de usuários e endereços.
- Catálogo de produtos, lojas, carrinho e pedidos.
- Rotinas financeiras e geração de comprovantes PDF (de caráter informativo).
- Persistência de dados relacionais, migrations e projeto de testes.
- Integração com Azure Blob Storage.

## Tecnologias

ASP.NET Core 9 · C# · Entity Framework Core 9 · SQL Server · JWT · Swagger/OpenAPI · QuestPDF · Azure Blob Storage.

## Estrutura

| Pasta | Responsabilidade |
| --- | --- |
| `Controllers/` | Endpoints HTTP |
| `Services/` | Lógica de negócio |
| `Models/` | Modelos de domínio e dados |
| `Data/`, `Migrations/`, `Database/` | Persistência e scripts SQL |
| `Omnimarket.Api.Tests/` | Testes automatizados |

## Executar localmente

Requisitos: SDK .NET 9 e instância SQL Server exclusiva para desenvolvimento. Antes de compilar e executar, configure a conexão de desenvolvimento e os parâmetros de autenticação por variáveis de ambiente ou armazenamento seguro de segredos. Não use credenciais reais em arquivos versionados.

```bash
git clone https://github.com/Lschanhi/Omni-Api.git
cd Omni-Api
dotnet restore Omnimarket.Api.sln
dotnet build Omnimarket.Api.sln
dotnet test Omnimarket.Api.sln
dotnet run --project OmniMarket.API.csproj
```

Revise as configurações de banco e serviços externos antes de executar testes.

## Links

- [Projeto integrado](https://github.com/Lschanhi/Omnimarket)
- [Frontend independente](https://github.com/Lschanhi/Omni-Web)
- [Documentação financeira](README_FINANCEIRO_TCC.md)
- [Documentação de arquitetura](https://github.com/Lschanhi/Omnimarket/blob/main/docs/ARQUITETURA.md)

Projeto acadêmico desenvolvido em equipe. O fluxo de deploy para Azure está configurado no GitHub Actions; alterações na branch `main` podem iniciar a publicação.
