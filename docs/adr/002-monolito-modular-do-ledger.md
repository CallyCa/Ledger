# ADR: Definir arquitetura do Ledger: Monolito Modular
Essa decisão será tomada devido a  a necessidade de registrar como os projetos serão organizados, quais responsabilidades pertencem
a cada módulo e como eles vão se comunicar, assim orientando o desenvolvimento do código de negócio posterior.


## Decisão 
O projeto  Ledger utilizará a arquitetura Monólito Modular com ASP.NET Core (.NET 10), executado em um único processo, através de Minimal APIs, Dependency Injection, EF Core/Npgsql e PostgreSQL. Os módulos serão separados por projetos e responsabilidades, sem introduzir microsserviços ou mensageria nesta etapa.

## Justificativa
Essa primeira versão funcionará usando um único processo pelos seguintes motivos:

* Simplicidade, maior velocidade de desenvolvimento e facilidade de debug, devido a comunicação entre os módulos estar dentro do mesmo processo as chamadas são em memória, apesar de a comunicação por rede ser mantida com o PostgreSQL e, posteriormente, outros serviços;
* Deploy, monitoramento e rollbacks mais simples devido a ter um único artefato;
* Sem risco de falhas de rede parciais entre módulos ou complexidade vinculada a transações distribuídas;
* Por ter apenas um banco de dados físico e um único processo, facilita o uso de transações locais e garantir ACID, uma exigência para implementar a lógica double-entry do Ledger;

Porém existem sinais que devem ser observadas, e a partir de uma análise decidir se é possível corrigir dentro da estrutura atual ou reavaliar a arquitetura, como:

* Gargalos de escala (CPU, memória, I/O), carga de escrita/leitura muito distinta entre os módulos;
* Crashes recorrentes ou *memory leaks* em um módulo podem comprometer a disponibilidade do processo inteiro;
* Mudança em um módulo frequentemente quebrando outros, enfraquecimento de fronteiras entre módulos ou com responsabilidades misturadas, aumenta o acoplamento e custo de manutenção ou testes que exijam subir muitos módulos;
* SLO (Service Level Objective) de latência ou disponibilidade que o processo único com banco compartilhado deixe de atender;
* Necessidade regulatória ou de segurança de isolamento de dados;
 
A primeira versão utilizará Minimal APIs por sua simplicidade, não sendo necessário a criação de controllers, diminuindo a quantidade de código *boilerplate*. Facilita a prototipagem e criação do MVP do projeto. Também possui uma curva de aprendizado mais leve, com menos cerimônia, um endpoint é uma função com parâmetrosd injetados via DI, sem controller e sem herança.

O projeto utilizará um banco de dados relacional devido à necessidade de consistência forte, e o PostgreSQL fornece transações ACID por padrão, como todas operações do Ledger exigem alterar pelo menos duas pontas (crédito e débito), o Ledger exigirá um controle de concorrência maior. O PostgreSQL supre essa necessidade através do Multi-Version Concurrency Control (MVCC), que permite a múltiplas transações lerem e escreverem dados concorrentemente sem bloquear uma a outra, ou seja leituras não bloqueiam escritas (e vice-versa).

A escolha por usar EF Core/Npgsql se deve a escolha anterior de usar o PostgreSQL como sistema de gerenciamento de banco de dados, o EF Core atuará como o mapeador objeto-relacional (ORM) e o Npgsql fornece o driver específico para se comunicar com o PostgreSQL. Comparado com o uso puro de Npgsql, o EF Core traz queries LINQ checadas em compile-time, change tracking e fornece migrations que será utilizado pelo módulo `Ledger.Persistence (#25)`, assim reduzindo  a quantidade de SQL escrito manualmente. Porém também adiciona uma camada a mais de abstração, determinados caminhos críticos ainda podem exigir raw SQL.



## Projetos:
 - `Ledger.Api`: sua responsabilidade será endpoints, autenticação e autorização, DTOs, Problem Details, OpenAPI e composição por DI.
Será permitida dependência com `Ledger.Accounts` e `Ledger.Persistence`

 - `Ledger.Accounts`: sua responsibilidade será `AccountName`, tipos de conta, caso de uso de cadastro e interface de persistência.
Será permitida dependência com bibliotecas de domínio, sem ASP.NET Core ou EF Core.    

 - `Ledger.Persistence`: responsável por `LedgerDbContext`, mappings, migrations e implementação das interfaces. Terá dependência apenas com módulos de domíninio necessários, começando apenas com `Ledger.Accounts`.

 - `Ledger.Transactions`: responsável por valores em centavos, double-entry, transactions e postings. Depedência com interfaces de persistência implementadas em `Ledger.Persistence`


## Referência de uma chamada de API
 Aqui usamos a chamada HTTP `POST /accounts` como exemplo
   - `Autenticação (Ledger.Api)`: em homologação e produção, é necessário fazer o login para criar uma conta. A API valida a sessão do cliente.
   - `Entrada e nome (Ledger.Api)`: a API recebe o payload `{"name":"  Conta A  "}` e obtém o titular do `ClaimsPrincipal`;
   - `Validação de Domínio (Ledger.Accounts)`: `Ledger.Accounts` executa `Trim()` e valida o nome de 1 a 100 caracteres visíveis;
   - `Persistência (Ledger.Persistence)`: Gera o UUID da conta e executa o `INSERT` na tabela `accounts` com `id`, `owner_id`, `name` normalizado (`"Conta A"`), moeda `BRL`, saldo inicial `0` (sem posting de abertura) e data de criação;
   - `Resposta (Ledger.Api)`: Somente após a confirmação do commit, a API retorna `201 Created` com o header `Location: /accounts/{accountId}` (correspondente ao UUID persistido) e o corpo JSON da conta criada.

## Exemplos da falhas


## Status
[Proposta]


## Consequências

### Positivas


### Negativas


## Referências 


## Data da consulta
21/07/2026