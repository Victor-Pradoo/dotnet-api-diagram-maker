---
name: diagrama-sequencia-dotnet
description: Gera diagramas de sequência Mermaid de APIs .NET com Dapper e SQL Server, do endpoint até as tabelas e serviços externos (APIs, filas, cache). Use ao pedir fluxo de um endpoint ou controller.
---

# Diagrama de sequência de APIs .NET (Dapper + SQL Server)

Objetivo: a partir do código, gerar um diagrama de sequência em Mermaid que mostre a cadeia completa de uma requisição:

Cliente → Endpoint → Service/Handler → Repository → **tabelas do SQL Server**
                                     ↘ **serviços externos** (APIs HTTP, filas, cache, storage)

Regra de ouro: **nada inventado**. Cada tabela, chamada e serviço externo do diagrama precisa ter vindo de código lido. O que não puder ser resolvido vai para a seção "Pendências" do arquivo, nunca para o diagrama como suposição.

---

## 1. Definir o escopo

- Se o pedido não deixar claro, pergunte: **um endpoint**, **um controller** ou **a API inteira**?
- Para a API inteira: primeiro liste todos os endpoints encontrados (rota + método HTTP + controller) e confirme com o usuário antes de gerar tudo.
- Profundidade: até a tabela ou o serviço externo. Não entre no código de bibliotecas de terceiros.

## 2. Mapear a aplicação (uma vez por sessão)

Antes de rastrear qualquer endpoint, leia:

- `Program.cs` / `Startup.cs` e extensões de DI (`*ServiceCollectionExtensions*`, `DependencyInjection.cs`):
  - registros `AddScoped/AddTransient/AddSingleton<IInterface, Implementacao>` (inclusive varreduras com Scrutor);
  - `AddHttpClient<T>(...)` / `AddHttpClient("nome", ...)` e `AddRefitClient<T>()`, com o `BaseAddress`;
  - configuração de mensageria (MassTransit, Service Bus, RabbitMQ, Kafka), MediatR, cache (Redis), Polly.
- `appsettings*.json`: URLs base, nomes de filas/tópicos/exchanges, nomes de bancos.
  - **Nunca** copie connection strings, senhas, tokens ou chaves para o diagrama ou para os arquivos gerados. Use só nomes lógicos (ex.: `PedidosDb`, `fila pedido-criado`).

Buscas úteis (ripgrep):

```bash
rg -n "Add(Scoped|Transient|Singleton)|AddHttpClient|AddRefitClient|AddMassTransit|AddMediatR|AddStackExchangeRedisCache" --type cs
rg -n "\[(Http(Get|Post|Put|Delete|Patch)|Route)" --type cs
rg -n "Map(Get|Post|Put|Delete|Patch|Group)\(" --type cs
rg -n "\.(Query|QueryAsync|QueryFirst|QueryFirstOrDefault|QuerySingle|QuerySingleOrDefault|QueryMultiple|Execute|ExecuteScalar|ExecuteReader)(Async)?[<(]" --type cs
```

## 3. Encontrar os endpoints

- **Controllers**: classes com `[ApiController]` ou herdando de `ControllerBase`/`Controller`.
  - Rota final = `[Route]` da classe + rota do método (`[HttpPost("...")]`). Substitua `[controller]` e `[action]`. Considere versionamento (`api/v{version}`).
- **Minimal APIs**: `app.MapGet/MapPost/...`, inclusive dentro de `MapGroup("prefixo")`.
- Se houver filtros/middlewares relevantes para o fluxo (autorização customizada, idempotência), represente com uma `Note` no início, sem expandir.

## 4. Rastrear a cadeia de chamadas

Para cada chamada feita pelo método do endpoint, siga recursivamente:

- **Interface → implementação**: resolva pelo registro de DI do passo 2. Se houver mais de uma implementação (ex.: decorator, estratégia por chave), escolha a efetiva e explique numa `Note`; se não der para saber, registre em Pendências.
- **MediatR**: `_mediator.Send(new XCommand(...))` → `IRequestHandler<XCommand, ...>`. `Publish(...)` → todos os `INotificationHandler<T>` (use `par`). Pipeline behaviors relevantes (validação, transação) → `Note`.
- **Repositório genérico / classe base**: resolva o SQL na classe base considerando o tipo `T` concreto (nome da tabela costuma vir de atributo ou convenção).
- **Métodos privados triviais**: incorpore no chamador, não crie mensagem.
- **Ignore**: logging, AutoMapper/mapeamentos manuais, montagem de DTO, guard clauses triviais.
- **Mantenha**: validações de negócio que interrompem o fluxo (viram `alt` com o retorno de erro, ex.: `400`/`404`/`409`) e regras de negócio relevantes (auto-chamada `S->>S: calcularFrete()`).

Mapeamento de estruturas de controle:

| Código | Mermaid |
|---|---|
| `if/else`, `switch` que muda o fluxo | `alt ... else ... end` |
| `if` sem else que adiciona passos | `opt ... end` |
| `foreach` com acesso a banco ou serviço externo | `loop ... end` + `Note` alertando possível N+1 |
| `Task.WhenAll` | `par ... and ... end` |
| `try/catch` com tratamento relevante | `alt Sucesso ... else Falha ... end` ou `break` |
| `IDbTransaction` / `TransactionScope` / `BeginTransaction` | `critical Transação ... end` (com `option Rollback` se houver tratamento) |

## 5. Dapper → tabelas do SQL Server

### 5.1 Localizar o SQL

O SQL de uma chamada Dapper pode estar em:

- string literal na própria chamada ou `const`/campo/propriedade da classe;
- classe estática de queries (ex.: `PedidoQueries.ObterPorId`);
- arquivo `.sql` (embedded resource ou lido do disco);
- construído dinamicamente (`StringBuilder`, `SqlBuilder` do Dapper, interpolação). Nesse caso, reconstrua as variantes possíveis e indique as condicionais com `alt`/`opt` ou numa `Note`.

### 5.2 Extrair as tabelas

Do SQL, identifique a operação e as tabelas:

- `SELECT ... FROM / JOIN` → leitura
- `INSERT INTO` → inserção
- `UPDATE` → atualização (`UPDATE t ... FROM` também lê tabelas do `FROM/JOIN`)
- `DELETE FROM` → exclusão
- `MERGE INTO ... USING` → upsert

Cuidados:

- Mantenha o schema quando existir (`dbo.Pedidos`, `vendas.Itens`).
- CTEs (`WITH x AS`) **não** são tabelas; olhe dentro delas.
- Tabelas temporárias (`#tmp`) e variáveis de tabela (`@t`) não viram participants.
- Views e funções: represente, mas marque o tipo no nome (ex.: `vw_ResumoPedidos (view)`). Se a definição estiver no repositório, liste as tabelas base numa `Note`.
- `QueryMultiple` → uma mensagem por result set/tabela.
- Multi-mapping (`Query<A, B, C>`) → normalmente um `SELECT` com `JOIN`: uma mensagem para cada tabela, ou uma para a principal com `Note` listando as demais (prefira a segunda quando houver mais de 3 tabelas).

### 5.3 Stored procedures

Identifique por `commandType: CommandType.StoredProcedure` ou `EXEC nome`.

1. Procure a definição no repositório (`*.sql`, projeto SSDT `.sqlproj`, migrations, pastas `Database`/`Scripts`).
2. **Achou**: represente a procedure como participant dentro do box do SQL Server e, a partir dela, as mensagens para as tabelas que ela acessa.
3. **Não achou**: represente a procedure como caixa-preta e registre em Pendências ("definição de `dbo.sp_X` não encontrada no repositório").

### 5.4 Representação

- Cada tabela (ou procedure) é um participant dentro de `box SQL Server`.
- Mensagem com a operação e o critério principal: `SELECT por Id`, `INSERT`, `UPDATE Status`, `DELETE por PedidoId`.
- Retorno com `-->>` só quando o dado retornado importa para o fluxo (ex.: `-->>R: Pedido ou null`).
- Se a API usar mais de um banco (outra connection string), crie um `box` separado para cada banco.

## 6. Serviços externos

Identifique pelos padrões abaixo e resolva o destino (host, fila, tópico) pelo `appsettings`/registro de DI:

| Categoria | Padrões no código |
|---|---|
| API HTTP | `HttpClient`, `IHttpClientFactory.CreateClient("nome")`, typed clients (`AddHttpClient<T>`), Refit (interfaces com `[Get]/[Post]...`), RestSharp, Flurl |
| gRPC | clientes gerados `*.XxxClient` |
| MassTransit | `IPublishEndpoint.Publish`, `ISendEndpointProvider` / `ISendEndpoint.Send`, `IBus` |
| Azure Service Bus | `ServiceBusSender.SendMessageAsync` / `SendMessagesAsync` |
| RabbitMQ | `IModel.BasicPublish` / `IChannel.BasicPublishAsync` |
| Kafka | `IProducer<,>.ProduceAsync` / `Produce` |
| AWS | `IAmazonSQS.SendMessageAsync`, `IAmazonSimpleNotificationService.PublishAsync`, `IAmazonS3` |
| Cache distribuído | `IDistributedCache`, `IConnectionMultiplexer` / `IDatabase` (StackExchange.Redis) |
| Storage | `BlobClient` / `BlobContainerClient`, S3 |
| E-mail | `SmtpClient`, SendGrid, etc. |

Observações:

- `IMemoryCache` **não** é externo: omita ou use uma `Note`.
- Polly / `AddStandardResilienceHandler` (retry, circuit breaker, timeout) → `Note` sobre a chamada.
- Chamada **síncrona** (HTTP/gRPC/cache): `->>` com retorno `-->>`, incluindo o status relevante (ex.: `-->>S: 200 + dados` / `alt 404`).
- Publicação em **fila/tópico**: seta assíncrona `-)` e **sem** retorno. Inclua o nome da mensagem/evento: `S-)Q: PedidoCriadoEvent`.
- **Consumidores** da mensagem no mesmo repositório: não expanda por padrão. Cite numa `Note` ("consumido por `PedidoCriadoConsumer`") e ofereça um diagrama separado.
- Agrupe tudo em `box Serviços externos` (ou um box por categoria, se forem muitos).

## 7. Montar o diagrama

Ordem dos participants (da esquerda para a direita):

1. `actor Cliente`
2. Controller / endpoint
3. Handlers / Services (na ordem em que aparecem)
4. Repositories
5. `box Serviços externos`
6. `box SQL Server` (tabelas e procedures)

Regras de sintaxe:

- Comece com `autonumber`.
- Use aliases curtos: `participant PS as PedidoService`.
- Mensagens curtas, no formato `Metodo(param principal)`. Evite `;` dentro de mensagens (use `#59;` se precisar) e não use `{}`.
- Se passar de ~25 mensagens, divida em sub-diagramas por etapa (ex.: "Validação", "Persistência", "Integrações") no mesmo arquivo.

Modelo de referência:

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant PC as PedidoController
    participant PS as PedidoService
    participant PR as PedidoRepository
    participant ER as EstoqueRepository

    box Serviços externos
        participant PAG as API Pagamentos
        participant Q as Fila pedido-criado
    end

    box SQL Server
        participant TP as dbo.Pedidos
        participant TI as dbo.PedidoItens
        participant TE as dbo.Estoque
    end

    Cliente->>PC: POST /api/pedidos
    PC->>PS: CriarAsync(dto)
    PS->>ER: ObterSaldoAsync(produtoIds)
    ER->>TE: SELECT por ProdutoId
    TE-->>ER: saldos
    ER-->>PS: saldos
    alt Estoque insuficiente
        PS-->>PC: erro de validação
        PC-->>Cliente: 409 Conflict
    else Estoque ok
        PS->>PAG: POST /cobrancas
        Note over PS,PAG: Polly: 3 retries
        PAG-->>PS: 201 + cobrancaId
        critical Transação
            PS->>PR: InserirAsync(pedido)
            PR->>TP: INSERT
            loop cada item
                PR->>TI: INSERT
            end
            PR->>TE: UPDATE Quantidade
        end
        PS-)Q: PedidoCriadoEvent
        PS-->>PC: PedidoResponse
        PC-->>Cliente: 201 Created
    end
```

## 8. Arquivo de saída

Salve um arquivo por endpoint em `docs/diagramas/<Controller>/<Metodo>.md` (ou o caminho que o usuário pedir), com esta estrutura:

```markdown
# POST /api/pedidos — PedidoController.Criar

Resumo do fluxo em 1–2 frases.

## Diagrama

(bloco mermaid)

## Tabelas acessadas

| Tabela | Operações | Onde (arquivo:linha) |
|---|---|---|
| dbo.Pedidos | INSERT | Repositories/PedidoRepository.cs:42 |

## Dependências externas

| Serviço | Tipo | Destino | Onde (arquivo:linha) |
|---|---|---|---|
| API Pagamentos | HTTP (typed client) | `Pagamentos:BaseUrl` | Clients/PagamentoClient.cs:18 |

## Pendências

- Itens que não puderam ser resolvidos (SQL dinâmico ambíguo, procedure sem definição no repo, implementação escolhida em runtime etc.).
```

Quando gerar mais de um endpoint, crie ou atualize também `docs/diagramas/README.md` com um índice: rota, método HTTP, link para o arquivo e lista resumida de tabelas e dependências externas de cada um.

## 9. Verificação antes de entregar

- Todo participant declarado aparece em pelo menos uma mensagem; remova os que sobrarem.
- Toda tabela e todo serviço externo das tabelas de resumo têm `arquivo:linha` de onde foram extraídos.
- Nenhuma connection string, senha, token ou chave foi copiada.
- Os blocos `alt/opt/loop/par/critical` estão todos fechados com `end`.
- Se `npx` estiver disponível, valide a sintaxe renderizando com `npx -y @mermaid-js/mermaid-cli -i arquivo.md -o /tmp/teste.svg`. Se falhar, corrija antes de entregar.
- Ao final, informe ao usuário: arquivos gerados, total de tabelas e serviços externos encontrados, e as pendências.
