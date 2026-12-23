# GestaoLocadorasCarros — Sistema de Gestão de Locadora de Carros

Aplicação web para gerenciar uma locadora de carros: frota, clientes, reservas, retirada e devolução
de veículos, proteções e adicionais, cupons, manutenção, vistorias, multas e **pagamentos simulados**
(PIX, débito, crédito, dinheiro, boleto e outros).

- **Pacote base:** `br.com.javaricci`
- **Banco de dados:** `gestaolocadorascarros` (PostgreSQL)
- **Idioma:** todo o código (classes, métodos, constantes, variáveis, mensagens) e a interface estão em **português do Brasil**.
- **Manual do usuário:** veja [`manual.md`](manual.md).

---

## 1. Tecnologias

| Item | Versão / escolha |
|---|---|
| Linguagem | Java 21 |
| Build | Maven (Spring Boot parent 3.5.0) |
| Framework | Spring Boot (Web, Validation, JDBC, Thymeleaf) |
| Acesso a dados | `JdbcTemplate` (sem JPA/Hibernate) |
| Banco | PostgreSQL 14+ |
| Front-end | Thymeleaf + CSS/JS próprios, responsivo (menu lateral recolhível no celular, tema claro/escuro automático) |
| Lombok | **Não utilizado** (getters/setters escritos) |
| Testes | JUnit 5 (regras de domínio puras) |

## 2. Como executar

### 2.1 Pré-requisitos
JDK 21, Maven 3.9+ e PostgreSQL com o utilitário `psql`.

### 2.2 Banco de dados
```bash
# Linux/macOS
./banco/executar_tudo.sh postgres

# Windows
banco\executar_tudo.bat postgres
```
Ou, manualmente:
```bash
psql -U postgres -f banco/01_criar_banco.sql
psql -U postgres -d gestaolocadorascarros -f banco/02_criar_tabelas.sql
psql -U postgres -d gestaolocadorascarros -f banco/03_popular_dados.sql
```
| Script | Função |
|---|---|
| `01_criar_banco.sql` | Cria o banco `gestaolocadorascarros` (recria se já existir) |
| `02_criar_tabelas.sql` | Cria as 33 tabelas, chaves, índices e restrições |
| `03_popular_dados.sql` | Carga inicial: **10 registros por tabela** (datas relativas a `now()`, então a demonstração fica sempre atual) |

**Se utilizar o DUMP que está na pasta banco "gestaolocadorascarros.sql" não precisa executar os script acima, exceto a criação do database.**

### 2.3 Configuração
Edite `src/main/resources/application.properties` se o usuário/senha do PostgreSQL forem diferentes:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gestaolocadorascarros
spring.datasource.username=postgres
spring.datasource.password=postgres
```

### 2.4 Subir a aplicação
```bash
mvn spring-boot:run
# ou
mvn clean package && java -jar target/gestao-locadoras-carros-1.0.0.jar
```
Acesse **http://localhost:8080**.

## 3. Modelo de dados (33 tabelas)

**Tabelas de apoio (substituem os `enums`)** — todas com `id`, `codigo`, `descricao`, `ativo`:
`situacao_veiculo`, `situacao_reserva`, `situacao_locacao`, `situacao_pagamento`, `forma_pagamento`,
`tipo_pagamento`, `tipo_combustivel`, `tipo_cambio`, `categoria_cnh`, `tipo_manutencao`,
`situacao_manutencao`, `gravidade_infracao`, `tipo_vistoria`, `situacao_cliente`.

As regras de negócio referenciam o **código** (ex.: `DISPONIVEL`, `PIX`), nunca o id numérico, por meio das
constantes de `CodigosApoio`. Assim, o usuário pode renomear descrições e criar novos itens sem alterar o código.

**Tabelas principais:** `agencia`, `grupo_veiculo`, `marca`, `modelo`, `veiculo`, `cliente`, `adicional`,
`protecao`, `cupom`, `nivel_combustivel`, `parametro_sistema`, `reserva`, `locacao`, `locacao_protecao`,
`locacao_adicional`, `pagamento`, `manutencao`, `infracao`, `vistoria`.

Relacionamentos principais: `modelo → marca, grupo_veiculo` · `veiculo → modelo, agencia` ·
`reserva → cliente, grupo, agências, cupom` · `locacao → reserva?, cliente, veículo, agências, cupom?` ·
`pagamento → locacao` · `manutencao/infracao/vistoria → veículo/locação`.

## 4. Arquitetura (Clean Architecture / Hexagonal)

```
br.com.javaricci
├── dominio                      ← regras puras, sem dependência de framework web/banco
│   ├── modelo                   entidades (Cliente, Veiculo, Locacao, Pagamento...)
│   ├── constante                CodigosApoio, TabelaApoio, ChavesParametro
│   ├── excecao                  RegraNegocioExcecao, RecursoNaoEncontradoExcecao
│   ├── validacao                ValidadorCpf, ValidadorCartao (Luhn)
│   └── servico                  CalculoDiarias
├── aplicacao                    ← casos de uso
│   ├── porta.entrada            interfaces dos casos de uso (ClienteCasoDeUso, LocacaoCasoDeUso...)
│   ├── porta.saida              interfaces de repositório (ClienteRepositorio...)
│   ├── servico                  implementações dos casos de uso (ClienteServico, LocacaoServico...)
│   ├── preco                    cadeia de regras de preço
│   ├── pagamento                estratégias de pagamento simulado
│   ├── evento                   eventos de domínio e observadores
│   └── dto                      formulários e resumos
├── infraestrutura
│   └── persistencia             adaptadores JDBC (JdbcTemplate)
└── apresentacao
    ├── controlador              controladores Spring MVC (Thymeleaf)
    └── visao                    metadados de telas (CampoTela, ColunaTela...)
```
Dependências sempre apontam para dentro: `apresentacao → aplicacao → dominio` e
`infraestrutura → aplicacao (portas de saída)`. Controladores falam com **portas de entrada**; serviços
falam com **portas de saída**; o JDBC é só um adaptador.

> Pragmatismo: as entidades usam anotações do Bean Validation (`jakarta.validation`) para validar formulários;
> é uma dependência de especificação, não de framework web.

### 4.1 SOLID aplicado
- **S**ingle Responsibility — cada regra de preço é uma classe; `ValidadorElegibilidadeCliente` só valida o condutor.
- **O**pen/Closed — nova forma de pagamento = nova classe `@Component`; nova cobrança = nova `RegraPreco`, sem editar o código existente.
- **L**iskov — toda `EstrategiaPagamento` e `RegraPreco` é substituível pela interface.
- **I**nterface Segregation — portas pequenas por caso de uso.
- **D**ependency Inversion — serviços dependem de interfaces (`*Repositorio`), implementadas na infraestrutura.

### 4.2 Padrões de projeto utilizados
| Padrão | Onde |
|---|---|
| **Template Method** | `ServicoCrudBase`, `RepositorioJdbcBase`, `ControladorCrudBase`, `EstrategiaPagamentoBase` |
| **Strategy** | `EstrategiaPagamento` (PIX, débito, crédito, dinheiro, boleto, TED, carteira, voucher, pré-autorização, depósito) |
| **Factory** | `FabricaEstrategiaPagamento` escolhe a estratégia pelo código da forma de pagamento |
| **Chain of Responsibility** | `CalculadoraPreco` executa `RegraPreco` em ordem (`@Order`): diárias → proteções → adicionais → outra agência → cupom → atraso → combustível → avarias |
| **Builder** | `SolicitacaoPagamento.construtor()` |
| **Observer** | `LocacaoEncerradaEvento` → `LiberarCaucaoAoEncerrarLocacao` |
| **Repository / Ports & Adapters** | `*Repositorio` (porta) + `*RepositorioJdbc` (adaptador) |
| **Registry** | `TabelaApoio` (lista segura de tabelas de apoio, evita SQL injection) |
| **Facade** | `PainelServico`, `LocacaoServico` (orquestram vários repositórios e regras) |
| **DTO** | `FormularioAberturaLocacao`, `FormularioDevolucao`, `FormularioPagamento`, `ResumoPainel` |
| **Singleton** | beans do Spring |
| **Metadata-driven UI** | telas de cadastro montadas a partir de `CampoTela`/`ColunaTela` |

### 4.3 Operações separadas de persistência
Todo repositório possui métodos distintos: `inserir`, `atualizar`, `excluir`, `listar` (e `buscarPorId`),
cada um com seu SQL próprio (`sqlInsercao`, `sqlAtualizacao`, `sqlExclusao`, `sqlSelecao`). Na UI existem
rotas separadas: `/novo` (inserir), `/{id}/editar` + `/salvar` (atualizar), `/{id}/excluir` (excluir) e a listagem.

## 5. Regras de negócio implementadas

**Elegibilidade do condutor** (reserva e locação): cliente em situação *Ativo/VIP/Corporativo*; idade mínima
(parâmetro, 21 anos); CNH com categoria que habilita automóvel (B, C, D, E, AB, AC, AD, AE) e **válida até o
fim da locação**; apenas **uma locação aberta por cliente**.

**Reservas:** estados Pendente → Confirmada → Convertida; cancelamento (Pendente/Confirmada) e *no-show*
(só após o horário previsto). Valor estimado calculado pela mesma cadeia de preço. Período máximo (30 diárias).

**Locação — abertura:** veículo precisa estar *Disponível*; cálculo de diárias (cada 24h ou fração = 1 diária);
proteções e adicionais por diária; taxa de devolução em outra agência; desconto de cupom (vigência, ativo, limite de usos);
**caução via pré-autorização no cartão de crédito** (valor do grupo) — se recusada, a locação não é aberta;
veículo passa a *Alugado*; reserva vira *Convertida*; vistoria de retirada criada automaticamente.

**Locação — devolução:** hora extra após tolerância (60 min), 20% da diária por hora, limitado a 1 diária/24h;
reposição de combustível (litros faltantes × preço do litro + taxa de serviço); avarias limitadas ao *custo
pré-fixado de limite de danos* da proteção contratada (0 = sem custo; proteção sem limite não cobre o veículo);
atualização de km e agência do veículo; veículo vai para *Manutenção* se houve avaria, senão *Disponível*;
vistoria de devolução; caução liberada (evento).

**Pagamentos (simulados):** saldo = valor da locação − pagamentos *Aprovados/Pendentes* da finalidade "Locação";
não é possível pagar mais que o saldo. Crédito parcela em até 12x (3x sem juros; acima, juros compostos mensais).
Boleto, TED e depósito ficam *Pendentes* até "Confirmar compensação". Aprovados podem ser *Estornados*.
Cartão com final **0000** é recusado (para testar o fluxo de recusa); números são validados por Luhn.

**Manutenção:** ao iniciar (*Em andamento/Aguardando peça*) o veículo vira *Em manutenção*; ao concluir/cancelar volta a
*Disponível*; veículo alugado não pode entrar em oficina.

**Painel:** locações abertas/atrasadas, reservas em aberto, manutenções, pagamentos pendentes, receita do mês,
frota por situação e receita por forma de pagamento.

## 6. Telas

Painel · Reservas · Locações (retirada, detalhe, devolução, cancelamento) · Pagamentos (novo, comprovante) ·
Veículos · Manutenções · Vistorias · Infrações e multas · Clientes · Agências · Grupos de veículos · Marcas ·
Modelos · Proteções · Adicionais · Cupons · Níveis de combustível · Parâmetros do sistema · Tabelas de apoio (14).

## 7. Testes
```bash
mvn test
```
`RegrasDominioTest` cobre CPF, Luhn e contagem de diárias.

## 8. Limitações conhecidas e evolução sugerida
- Pagamentos são **simulações**; para produção integrar um gateway (a interface `EstrategiaPagamento` já isola essa troca).
- Adicionais são contratados com quantidade 1 na tela de retirada (a estrutura já suporta quantidade).
- Sem paginação nas listagens (há filtro rápido no navegador); para grandes volumes, paginar nas consultas.
- Documentos de contrato em PDF e envio de e-mails não foram incluídos.
