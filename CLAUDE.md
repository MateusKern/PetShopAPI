# CLAUDE.md

Contexto do projeto para o Claude Code. Responda e escreva (código, commits, mensagens de validação) em **português do Brasil**, seguindo os nomes já usados no código.

## Visão geral

API REST do pet shop **DogStyle** (clientes e seus pets, colaboradores, produtos, serviços, cobranças e login com JWT).

- **Stack:** C# / ASP.NET Core **.NET 7** (`net7.0`), Entity Framework Core 7 (SQL Server), Flunt (validações/notificações), AutoMapper, JWT Bearer e Swagger (Swashbuckle).
- **Deploy:** GitHub Actions (`.github/workflows/master_petshop-dogstyle-api.yml`) publica no Azure Web App `petshop-dogstyle-api` a cada push na `master`. Documentação: https://petshop-dogstyle-api.azurewebsites.net/documentation
- **Repositório público** — nunca commitar connection strings, senhas ou chaves reais.
- Front-end relacionado: https://github.com/MateusKern/PetShopFrontEnd

## Comandos

```bash
dotnet restore
dotnet build                                   # compila a solução PetShop.sln
dotnet run --project PetShop.API               # https://localhost:7077 / http://localhost:5077
# Swagger em /documentation (não em /swagger)

# Migrations (ficam no PetShop.Infra; o startup é o PetShop.API)
dotnet ef migrations add <Nome> --project PetShop.Infra --startup-project PetShop.API
dotnet ef database update      --project PetShop.Infra --startup-project PetShop.API
```

- Não há projeto de testes.
- Rodar localmente exige um SQL Server (connection string `SqlServerConnection` em `PetShop.API/appsettings.json`, hoje `localhost\SQLEXPRESS` com autenticação do Windows).
- A pipeline usa `dotnet-version: '6.0.x'`, mas os projetos são `net7.0` — atenção ao mexer em versões.

## Arquitetura

Três projetos, com dependência `PetShop.API → PetShop.Infra → PetShop.Domain`:

| Projeto | Conteúdo |
|---------|----------|
| `PetShop.Domain` | `Entities`, `Commands` (entrada), `Handler` (regras de negócio), `Validations` (contratos Flunt + constantes de tamanho), `Interfaces` (repositórios, serviços, `IHandler<T>`), `Results` (DTOs de saída), `Enums`, `Utils/Extensions.cs` |
| `PetShop.Infra` | `Data/DatabaseContext.cs`, `Configurations` (Fluent API por entidade), `Repositories` (`BaseRepository<T>` + específicos), `Mapper/MapperProfile.cs`, `Services/TokenService.cs`, `Migrations` |
| `PetShop.API` | `Program.cs` (DI, JWT, CORS, Swagger), `Controllers` (herdam `BaseController`), `Filters/ExceptionFilter.cs` |

### Fluxo de uma requisição

1. **Controller** (`[Route("api/<recurso>")]`, `[Authorize]`) recebe um **Command** no body.
   - Leitura (GET) vai direto ao repositório e é embrulhada em `new ResultComand(retorno)`.
   - Escrita (POST/PUT/DELETE) chama `handler.HandlerAsync(command)`.
   - Sempre responde via `ReturnActionResult(result)`: `200 OK` se `IsValid`, senão `400 BadRequest` com as notificações.
2. **Handler** implementa `IHandler<TCommand>` (uma sobrecarga `HandlerAsync` por command):
   `command.Validate()` → se inválido, `result.AddNotifications(command)` e retorna → busca/cria a entidade → `result.AddNotifications(entidade)` → se válido, `Adicionar`/`Atualizar`/`Remover` + `Commit()`.
3. **Repositório** (`BaseRepository<T>`) só faz `Add/Update/Remove`; a gravação acontece em `Commit()` (`SaveChangesAsync`).
4. Exceções não tratadas viram `500` com mensagem genérica (`ExceptionFilter`).

### Convenções

- **Sem namespaces** na maioria dos arquivos (tipos no namespace global); as exceções são `PetShop.Domain.Results` e `PetShop.Infra.Mapper`. Siga o padrão do arquivo/pasta onde estiver mexendo.
- Nomes de domínio, métodos e mensagens em português (`ObterPorId`, `Adicionar`, `EditarCliente`, "Cliente não encontrado"). Commands seguem `New<Entidade>Command` / `Edit<Entidade>Command`; exclusão usa o `DeleteCommand` compartilhado (Id no body).
- `ResultComand` (com essa grafia) carrega `Retorno` + notificações Flunt. Não renomear sem ajustar todos os usos.
- **Entidades** herdam `EntityBase` (`Notifiable<Notification>`), têm setters privados, um construtor privado para o EF e métodos de alteração (`EditarCliente`, …). Coleções são `List<T>` privada exposta como `IReadOnlyCollection<T>`.
- **Validações:** cada entidade tem um `<Entidade>Validation` estático com as constantes de tamanho (`NOME_MAXLENGTH`…) e o `Contract<Notification>`. As `Configurations` do EF reutilizam essas constantes em `HasMaxLength` — ao mudar um tamanho, mude a constante e gere migration.
- Listas de commands filhos são validadas com `Extensions.ValidateListCommand(lista, "Chave")` (gera chaves como `Pets.0.Nome`).
- CPF e telefone são guardados sem máscara (`RemoveSpecialCharacters` no setter do command) e formatados na saída pelo AutoMapper (`ReturnFormattedCpf`, `ReturnFormattedPhone`).
- `Usuario.Acessos` (`ETipoAcesso`) é salvo como texto separado por vírgula (conversão em `UsuarioConfiguration`). Criar um `Cliente` cria junto um `Usuario` não verificado com acesso `Cliente`.

### Ao adicionar um novo recurso

1. Entidade + `Validation` + Commands em `PetShop.Domain`.
2. Interface do repositório em `Domain/Interfaces/Repositories` e implementação em `Infra/Repositories`.
3. `IEntityTypeConfiguration` em `Infra/Configurations` e registro em `DatabaseContext.OnModelCreating`.
4. Handler em `Domain/Handler`.
5. Registrar repositório e handler (`AddScoped`) em `PetShop.API/Program.cs`.
6. Controller herdando `BaseController`; mapeamentos de saída em `MapperProfile`.
7. Gerar a migration.

## Cuidados

- `PetShop.API/Program.cs` está em **ISO-8859-1 (Latin-1)**, não UTF-8 (os acentos da descrição do Swagger aparecem quebrados). Ao editar, não corromper o arquivo; se for converter para UTF-8, faça isso num commit separado e conferindo os acentos.
- Os demais `.cs` são UTF-8 **com BOM**; manter.
- Segurança conhecida (não "consertar" sem combinar): chave JWT fixa em `appsettings.json` (`AppSettings:Token`), senhas comparadas em texto puro (`UsuarioRepository.GetByLoginSenhaAsync`), `EnableSensitiveDataLogging()` ligado e CORS liberado para qualquer origem.
- Não editar à mão os arquivos de `PetShop.Infra/Migrations`; gere novas migrations.

## Pendências (repositório `anotacoes`, arquivo `projetos.md`, item 6)

- **Trocar o banco** para o **Supabase (PostgreSQL)**, plano gratuito: pacote `Npgsql.EntityFrameworkCore.PostgreSQL` no lugar do `Microsoft.EntityFrameworkCore.SqlServer`, `UseNpgsql` no lugar do `UseSqlServer`, refazer as migrations (as atuais são do SQL Server) e guardar a connection string fora do repositório (User Secrets / variável de ambiente).
- **Atualizar** o projeto e os pacotes para uma versão atual do .NET (e alinhar a versão do workflow).
- Depois da troca do banco, conferir se o PetShop FrontEnd continua funcionando.
