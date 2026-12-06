# CASHPLAN

Aplicação de consola desenvolvida em **Java** no âmbito da disciplina de Programação Orientada a Objetos (POO), construída de forma **colaborativa em equipe**. O **CASHPLAN** permite cadastrar utilizadores, autenticá-los, gerenciar lançamentos financeiros (`Despesa` e `Receita`) com controle de limite de orçamento e status, e gerar relatórios (completo, mensal e anual), além de contar com perfil administrativo para gestão de utilizadores.

> **Repositório original da equipe:** `git@github.com:arturhenrique-dev/Reposit-rio-ofc-Trabalho-POO-JAVA.git`

---

## Índice

1. [Visão geral e colaboração](#visão-geral-e-colaboração)
2. [Minhas contribuições no projeto (`Walisonjos3`)](#minhas-contribuições-no-projeto-walisonjos3)
3. [Conceitos de POO aplicados](#conceitos-de-poo-aplicados)
4. [Arquitetura e diagrama de classes](#arquitetura-e-diagrama-de-classes)
5. [Descrição das classes e interfaces](#descrição-das-classes-e-interfaces)
6. [Fluxo de execução](#fluxo-de-execução)
7. [Como compilar e executar](#como-compilar-e-executar)
8. [Exemplo de utilização](#exemplo-de-utilização)
9. [Regras de negócio e validações](#regras-de-negócio-e-validações)
10. [Estado atual e limitações conhecidas](#estado-atual-e-limitações-conhecidas)
11. [Registo de correções e melhorias](#registo-de-correções-e-melhorias)
12. [Checklist de revisão](#checklist-de-revisão)
13. [Autores e equipe](#autores-e-equipe)

---

## Visão geral e colaboração

Este é um **projeto colaborativo** desenvolvido em equipe para a disciplina de POO em Java. Este fork reúne o projeto na minha conta para manter a participação visível no meu perfil junto com o detalhamento das classes, integrações e testes pelos quais fui responsável.

| Item | Detalhe |
|------|---------|
| Linguagem | Java |
| Tipo | Aplicação de consola (terminal) |
| Entrada de dados | `Scanner` (`System.in`) |
| Persistência | Em memória (os dados perdem-se ao encerrar o programa) |
| Paradigma | Programação Orientada a Objetos |
| Organização | `Main` como ponto de entrada (`sistema.iniciar()`) e `Sistema` coordenando o fluxo da aplicação |

### Funcionalidades

- Cadastro de utilizadores com saldo inicial e limite de orçamento (bloqueando e-mails duplicados)
- Login com e-mail e senha, além de validação de código de acesso para `Administrador`
- Cadastro de lançamentos financeiros (`Despesa` e `Receita`) com código manual único e validação de dados
- Listagem, confirmação, cancelamento e exclusão de lançamentos (`PENDENTE`, `CONFIRMADO`, `CANCELADO`)
- Geração de relatórios financeiros (completo por status/dia da semana/balanço geral, mensal e anual)
- Operações administrativas (listar e excluir utilizadores cadastrados) e logout

---

## Minhas contribuições no projeto (`Walisonjos3`)

Como membro colaborador da equipe neste projeto, atuei diretamente nas seguintes entregas:

- **Classes do núcleo de lançamentos e datas:** implementei e estruturei **`LancamentoFinanceiro`**, **`Despesa`**, **`Receita`** e **`DiaSemana`**, definindo atributos encapsulados, validações de entrada, controle de status (`confirmar()` e `cancelar()`), cálculo polimórfico de impacto no saldo (`calcularImpactoNoSaldo()`) e conversão de datas em dias da semana.
- **Implementação e integração das classes na etapa de testes:** participei da implementação e integração das classes do sistema durante a fase de validação prática, assegurando a comunicação correta entre `Main`, `Sistema`, `ContaPlanejamento`, `RelatorioFinanceiro` e os lançamentos.
- **Execução e roteiro de testes do sistema:** fui responsável por conduzir os testes funcionais da aplicação (cadastros, bloqueio de duplicidade, fluxo de despesas e receitas, relatórios completo/mensal/anual e ações administrativas) e elaborar o roteiro lógico de testes para apresentação.

---

## Conceitos de POO aplicados

| Conceito | Onde aparece |
|----------|--------------|
| **Encapsulamento** | Atributos `private` com validações em setters/métodos em `LancamentoFinanceiro`, `Usuario`, `Administrador`, `ContaPlanejamento` e `Sistema` |
| **Abstração e Herança** | `LancamentoFinanceiro` (classe abstrata) estendida por `Despesa` e `Receita`; `Administrador` estendendo `Usuario` |
| **Interface** | `Autenticavel`, implementada por `Usuario` e `Administrador` |
| **Sobrescrita de métodos** | Implementação de `calcularImpactoNoSaldo()` em `Despesa` e `Receita`, e sobrescrita de `autenticar(String)` em `Administrador` |
| **Polimorfismo** | Manipulação de coleções de `LancamentoFinanceiro` e `Usuario`, além da verificação de tipo (`instanceof Administrador`, `instanceof Despesa`) em tempo de execução |
| **Enums e Coleções** | `DiaSemana`, `StatusLancamento` e coleções (`List` / `ArrayList` / `Collections.unmodifiableList`) |
| **Tratamento de exceções** | Tratamento e lançamento de `IllegalArgumentException`, `IllegalStateException` e `NumberFormatException` |

---

## Arquitetura e diagrama de classes

```text
+-----------------------------------+
|               Main                |
|-----------------------------------|
| + main(args : String[]) : void    | ---> instancia Sistema e chama sistema.iniciar()
+-----------------------------------+

            +-----------------------+
            |     <<interface>>     |
            |     Autenticavel      |
            |-----------------------|
            | + autenticar(senha)   |
            +-----------^-----------+
                        |
                        | implements
            +-----------+-----------+
            |        Usuario        |
            |-----------------------|
            | - nome                |
            | - email               |
            | - senha               |
            | - conta               |
            |-----------------------|
            | + autenticar(senha)   |
            | + getNome()           |
            | + getEmail()          |
            | + getConta()          |
            +-----------^-----------+
                        |
                        | extends
            +-----------+-----------+
            |     Administrador     |
            |-----------------------|
            | - codigoAcesso        |
            |-----------------------|
            | + autenticar(senha)   |  (override)
            | + getCodigoAcesso()   |
            +-----------------------+

         +----------------------------------+
         |     <<abstract>> Lancamento      |
         |           Financeiro             |
         |----------------------------------|
         | - nome, descricao, codigo, valor |
         | - data, diaSemana, status        |
         |----------------------------------|
         | + calcularImpactoNoSaldo()*      |
         | + confirmar() / cancelar()       |
         +-------^------------------^-------+
                 |                  |
           extends                  extends
        +--------+-------+  +-------+--------+
        |    Despesa     |  |    Receita     |
        |----------------|  |----------------|
        | - categoria    |  | - origem       |
        | - taxaAdicional|  | - frequencia   |
        +----------------+  +----------------+

  +----------------------------------------+
  |                Sistema                 |
  |----------------------------------------|
  | - usuarios : List<Usuario>             |
  | - usuarioLogado : Usuario              |
  | - scanner : Scanner                    |
  |----------------------------------------|
  | + iniciar()                            |
  | + realizarLogin()                      |
  | + cadastrarUsuario()                   |
  | - exibirMenuUsuarioComum()             |
  | - exibirMenuAdministrador()            |
  | - cadastrarLancamento()                |
  | - listarLancamentos()                  |
  | - confirmarLancamento()                |
  | - cancelarLancamento()                 |
  | - excluirLancamento()                  |
  | - gerarRelatorios()                    |
  | - listarUsuariosCadastrados()          |
  | - excluirUsuario()                     |
  +----------------------------------------+
        coordena Usuario -> ContaPlanejamento -> LancamentoFinanceiro / RelatorioFinanceiro
```

---

## Descrição das classes e interfaces

### `Main` (Classe de inicialização)

Ponto de entrada da aplicação (`public static void main(String[] args)`). Responsável apenas por instanciar `Sistema` e iniciar a execução com `sistema.iniciar()`, mantendo a separação entre inicialização e regras de coordenação.

### `Sistema` (Classe coordenadora)

Gerencia o ciclo de execução no terminal, mantendo a lista de utilizadores (incluindo o administrador padrão `admin@cashplan.com`), a sessão ativa (`usuarioLogado`) e o `Scanner`. Conduz os fluxos de login, cadastro, menus específicos para utilizador comum e administrador, operações sobre lançamentos e geração de relatórios.

### `Autenticavel` (Interface)

Define o contrato de autenticação da aplicação (`boolean autenticar(String senha)`).

### `Usuario` e `Administrador` (Classes de utilizador)

`Usuario` implementa `Autenticavel` e mantém os dados cadastrais e a sua `ContaPlanejamento`. `Administrador` estende `Usuario`, acrescentando `codigoAcesso` e sobrescrevendo `autenticar(String)`.

### `LancamentoFinanceiro` (Classe abstrata — *contribuição de Walisonjos3*)

Classe base que concentra os atributos comuns (`nome`, `descricao`, `codigo`, `valor`, `data`, `diaSemana`, `status`), validações obrigatórias, transições de estado (`confirmar()` e `cancelar()`) e o contrato abstrato `calcularImpactoNoSaldo()`.

### `Despesa` e `Receita` (Classes filhas — *contribuição de Walisonjos3*)

Especializam `LancamentoFinanceiro`: `Despesa` adiciona `categoria` e `taxaAdicional` (impacto negativo no saldo), enquanto `Receita` adiciona `origem` e `frequencia` (impacto positivo no saldo).

### `DiaSemana` e `StatusLancamento` (Enums)

- **`DiaSemana`** *(contribuição de Walisonjos3)*: converte a data (`LocalDate`) do lançamento no dia da semana correspondente para exibição e agrupamento nos relatórios.
- **`StatusLancamento`**: controla o ciclo de vida do lançamento (`PENDENTE`, `CONFIRMADO`, `CANCELADO`).

### `ContaPlanejamento` e `RelatorioFinanceiro`

Gerenciam o saldo, o limite de orçamento, o registo/cancelamento/exclusão de lançamentos (impedindo códigos duplicados) e a emissão dos relatórios completo, mensal e anual.

---

## Fluxo de execução

```text
Main.main() -> sistema.iniciar()
  |
  v
Menu principal ---- 1. Realizar login --------> realizarLogin()
  |                                                  |
  |                                        sucesso? --não--> volta ao menu
  |                                                  |sim
  |                                                  v
  |                                    Menu do Utilizador / Administrador
  |                                     1. Cadastrar lançamento (Despesa / Receita)
  |                                     2. Listar lançamentos
  |                                     3. Confirmar lançamento
  |                                     4. Cancelar lançamento
  |                                     5. Excluir lançamento
  |                                     6. Gerar relatórios (Completo / Mensal / Anual)
  |                                     7. Listar utilizadores (Admin)
  |                                     8. Excluir utilizador (Admin)
  |                                     0. Logout (usuarioLogado = null)
  |
  +--------- 2. Cadastrar utilizador ---------> cadastrarUsuario()
  |
  +--------- 0. Sair -------------------------> encerra o programa
```

---

## Como compilar e executar

**Requisitos:** JDK 17 ou superior (devido ao uso de *switch expressions* e *pattern matching* com `instanceof`).

```bash
# Clonar este fork (ou o repositório original do grupo)
git clone git@github.com:Walisonjos3/Reposit-rio-ofc-Trabalho-POO-JAVA.git
cd Reposit-rio-ofc-Trabalho-POO-JAVA

# Compilar os arquivos-fonte Java
javac -d out $(find src -name "*.java")

# Executar a classe Main
java -cp out Main
```

Também é possível abrir o projeto numa IDE (IntelliJ IDEA, VS Code, Eclipse ou NetBeans) e executar a classe `Main`.

---

## Exemplo de utilização

```text
=== CASHPLAN ===
1 - Realizar login
2 - Cadastrar usuario
0 - Sair
Escolha uma opcao: 2

--- Cadastro de Usuario ---
Nome: Ana
Email: ana@teste.com
Senha: 123
Saldo inicial (ex: 1000.00): 1000,00
Limite de orcamento (ex: 4000.00): 600,00
Usuario cadastrado com sucesso! Limite de orcamento: R$ 600,00
```

---

## Regras de negócio e validações

| # | Regra | Local |
|---|-------|-------|
| RN01 | Não é permitido cadastrar dois utilizadores com o mesmo e-mail | `Sistema.cadastrarUsuario()` |
| RN02 | A comparação de e-mail no login ignora maiúsculas/minúsculas e valida `codigoAcesso` para `Administrador` | `Sistema.realizarLogin()` |
| RN03 | O código do lançamento deve ser maior que zero e único na conta | `LancamentoFinanceiro` / `ContaPlanejamento` |
| RN04 | Lançamento `CANCELADO` não pode ser confirmado nem cancelado novamente | `LancamentoFinanceiro` |
| RN05 | Entradas decimais aceitam `,` ou `.` como separador | `Sistema` |
| RN06 | Opções de menu não numéricas são tratadas sem interromper a execução | `Sistema` |
| RN07 | Administrador não pode excluir a própria conta enquanto estiver logado | `Sistema.excluirUsuario()` |

---

## Estado atual e limitações conhecidas

| ID | Ponto de atenção | Prioridade sugerida |
|----|------------------|---------------------|
| L01 | Os dados são mantidos apenas em memória (sem ficheiro ou base de dados) | Média |
| L02 | Senhas armazenadas em memória sem hash criptográfico (ex.: BCrypt / SHA-256 com *salt*) | Alta |
| L03 | Ausência de suíte automatizada de testes unitários (JUnit) | Média |
| L04 | Interface em modo consola (`Scanner`), sem interface gráfica ou API REST | Baixa |

---

## Registo de correções e melhorias

| Data | ID | Descrição da alteração | Classe(s) afetada(s) | Responsável | Estado |
|------|----|------------------------|----------------------|-------------|--------|
| — | M01 | Implementação de `LancamentoFinanceiro`, `Despesa`, `Receita` e `DiaSemana` | `LancamentoFinanceiro`, `Despesa`, `Receita`, `DiaSemana` | Walisonjos3 | Concluído |
| — | M02 | Separação de responsabilidades entre `Main` (inicialização) e `Sistema` (fluxo) | `Main`, `Sistema` | Equipe | Concluído |
| — | M03 | Implementação/integração das classes na etapa de testes e execução dos testes funcionais | Classes do sistema | Walisonjos3 | Concluído |

**Convenção de estados:** `Pendente` · `Em andamento` · `Concluído` · `Descartado`

---

## Checklist de revisão

- [x] `Main` apenas instancia `Sistema` e executa `sistema.iniciar()`
- [x] Classes `LancamentoFinanceiro`, `Despesa`, `Receita` e `DiaSemana` implementadas e testadas
- [x] Cadastro de utilizadores, bloqueio de e-mail/código duplicado e controle de status validados
- [x] Relatórios completo, mensal e anual testados
- [x] Fluxo administrativo (listar e excluir utilizador) validado
- [x] Participação colaborativa e responsabilidades documentadas no `README.md`

---

## Autores e equipe

Projeto desenvolvido de forma **colaborativa** por:
- **arturhenrique-dev**
- **Walisonjos3** — responsável pelo desenvolvimento de `LancamentoFinanceiro`, `DiaSemana`, `Despesa` e `Receita`, pela implementação/integração das classes na fase de testes e pela condução dos testes do sistema.
- **diogeniscandeia-create**
