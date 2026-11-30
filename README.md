## Explicação das Classes e Interfaces

Esta secção descreve a camada de autenticação e a coordenação da aplicação no terminal: a interface `Autenticavel`, os utilizadores (`Usuario` e `Administrador`) e a classe `Sistema`, que controla os menus e o fluxo do programa.

### Visão rápida

| Classe | Tipo | Responsabilidade |
|--------|------|------------------|
| `Autenticavel` | Interface | Contrato de autenticação por senha |
| `Usuario` | Classe | Utilizador do CASHPLAN, com a sua conta de planeamento |
| `Administrador` | Classe (estende `Usuario`) | Utilizador com código de acesso e permissões administrativas |
| `Sistema` | Classe | Menus, login, cadastro e ligação entre o utilizador, a conta e os relatórios |

### Diagrama (autenticação e sistema)

```
        +---------------------------+
        |  <<interface>>            |
        |  Autenticavel             |
        |---------------------------|
        | + autenticar(senha)       |
        +-------------^-------------+
                      | implements
        +-------------+-------------+
        |          Usuario          |
        |---------------------------|
        | - nome, email, senha      |
        | - conta : ContaPlanejamento
        |---------------------------|
        | + autenticar(senha)       |
        | + getNome() getEmail()    |
        | + getSenha() getConta()   |
        +-------------^-------------+
                      | extends
        +-------------+-------------+
        |       Administrador       |
        |---------------------------|
        | - codigoAcesso (final)    |
        |---------------------------|
        | + getCodigoAcesso()       |
        +---------------------------+

   Sistema ---- gere (0..*) ----> Usuario
   Sistema ---- guarda ---------> usuarioLogado : Usuario
   Sistema ---- usa -------------> ContaPlanejamento, RelatorioFinanceiro
```

---

### `Autenticavel` (Interface)

Define o contrato de autenticação da aplicação. Declara o método `boolean autenticar(String senha)`, que estabelece a validação de senha para as classes que a implementam.

### `Usuario` (Classe)

Representa o utilizador do CASHPLAN e implementa a interface `Autenticavel`.

- **Atributos privados:** `nome`, `email`, `senha` e `conta` (uma `ContaPlanejamento`, que guarda os lançamentos financeiros do utilizador).
- **Construtor:** `Usuario(nome, email, senha, limiteOrcamento, saldoInicial)`. Valida e guarda os dados através de setters privados e cria a `ContaPlanejamento` do utilizador (composição: a conta pertence ao utilizador).
- **`autenticar(String senha)`:** devolve `false` se a senha recebida ou a armazenada for nula; caso contrário compara-as com `Objects.equals`, que evita `NullPointerException`.
- **Getters:** `getNome()`, `getEmail()`, `getSenha()` e `getConta()`.
- **Validações (setters privados):** `nome`, `email` e `senha` são obrigatórios; nome e e-mail são guardados sem espaços nas pontas, e a senha é guardada tal como foi digitada. Os valores inválidos lançam `IllegalArgumentException`.
- **Lançamentos:** são registados e consultados através da conta, por exemplo `getConta().registrarLancamento(lancamento)`.

### `Administrador` (Classe)

Estende `Usuario` e, por herança, também é `Autenticavel`.

- **Atributo privado:** `codigoAcesso` (`final`), exposto por `getCodigoAcesso()`.
- **Construtor:** `Administrador(nome, email, senha, limiteOrcamento, saldoInicial, codigoAcesso)`. Inicializa os dados herdados com `super(nome, email, senha, limiteOrcamento, saldoInicial)` e valida o código de acesso, que é obrigatório e guardado sem espaços nas pontas (`IllegalArgumentException` se for nulo ou vazio).
- **Autenticação:** herda `autenticar(String senha)` de `Usuario`. O código de acesso é pedido e conferido pelo `Sistema` durante o login.

### `Sistema` (Classe)

Coordena a execução interativa no terminal.

- **Constante:** `LIMITE_PADRAO = 4000.0`, o limite de orçamento atribuído a cada utilizador novo.
- **Estado interno:** `List<Usuario> usuarios` (`ArrayList`), `usuarioLogado` (o utilizador com sessão iniciada, ou `null`) e um `Scanner` para a leitura do teclado.
- **Construtor:** inicializa a lista e adiciona um `Administrador` padrão, para que exista sempre um acesso administrativo.

**Menu principal e acesso**

| Método | O que faz |
|--------|-----------|
| `iniciar()` | Mostra o menu principal (1 login, 2 cadastrar utilizador, 0 sair) em ciclo. Entradas não numéricas são tratadas com `NumberFormatException`. Fecha o `Scanner` ao sair |
| `realizarLogin()` | Pede e-mail e senha e percorre os utilizadores comparando o e-mail (ignorando maiúsculas/minúsculas) e chamando `autenticar`. Se o utilizador for `Administrador`, pede ainda o código de acesso. Em falha, mostra uma mensagem genérica |
| `cadastrarUsuario()` | Pede nome e e-mail, impede e-mail duplicado, pede a senha e o saldo inicial (aceita vírgula ou ponto) e cria um `Usuario` com o `LIMITE_PADRAO`. Erros de validação são mostrados ao utilizador |

**Menus do utilizador autenticado**

| Método | O que faz |
|--------|-----------|
| `exibirMenuUsuario()` | Escolhe o menu conforme o tipo do utilizador (`instanceof Administrador`) |
| `exibirMenuUsuarioComum()` | 1 cadastrar lançamento, 2 listar, 3 confirmar, 4 cancelar, 5 excluir, 6 gerar relatórios, 0 logout |
| `exibirMenuAdministrador()` | As mesmas opções do menu comum, mais 7 listar utilizadores e 8 excluir utilizador |

O logout coloca `usuarioLogado` a `null`.

**Operações administrativas** (verificam se o utilizador é `Administrador` e, caso contrário, mostram "Acesso restrito a administradores")

- `listarUsuariosCadastrados()`: mostra nome, e-mail e tipo (Administrador ou Usuário) de cada utilizador.
- `excluirUsuario()`: remove o utilizador com o e-mail indicado; não permite excluir o administrador que está com sessão iniciada nem e-mails inexistentes.

**Operações sobre lançamentos** (atuam sobre a conta do utilizador autenticado)

| Método | O que faz |
|--------|-----------|
| `cadastrarLancamento()` | Pergunta o tipo (1 Despesa, 2 Receita), o nome, a descrição, o código e o valor (vírgula ou ponto). Para despesa pede categoria e taxa adicional; para receita pede origem e frequência. Cria a `Despesa` ou `Receita` e regista-a na conta |
| `listarLancamentos()` | Mostra código, tipo, nome, descrição, valor base e status de cada lançamento, ou informa que não há nenhum |
| `confirmarLancamento()` | Confirma o lançamento com o código indicado |
| `cancelarLancamento()` | Cancela o lançamento através da conta |
| `excluirLancamento()` | Exclui o lançamento através da conta, respeitando as regras de negócio |
| `lerCodigo()` / `buscarLancamentoPorCodigo()` | Auxiliares: leem e validam o código e procuram o lançamento |

**Relatórios**

- `gerarRelatorios()`: cria um `RelatorioFinanceiro` com a conta do utilizador e oferece três opções: 1 relatório completo (resumo por status, gastos por dia da semana e balanço geral), 2 relatório mensal (pede mês e ano) e 3 relatório anual (pede o ano). Entradas inválidas e erros de validação são tratados e mostrados em mensagem.

**Getters:** `getUsuarioLogado()`, `getUsuarios()` (devolve uma lista **não modificável**) e `getScanner()` (privado).

---

### Conceitos de POO nesta parte

| Conceito | Onde aparece |
|----------|--------------|
| **Interface** | `Autenticavel`, implementada por `Usuario` |
| **Herança** | `Administrador` estende `Usuario` |
| **Polimorfismo** | Um `Administrador` é guardado e tratado como `Usuario` na `List<Usuario>`; o `Sistema` distingue-os com `instanceof` |
| **Encapsulamento** | Atributos `private`, setters privados com validação e lista de utilizadores devolvida como não modificável |
| **Composição** | Cada `Usuario` cria e é dono da sua `ContaPlanejamento` |
| **Coleções** | `List<Usuario>` (`ArrayList`) no `Sistema` |
| **Tratamento de exceções** | `NumberFormatException` nas leituras numéricas; `IllegalArgumentException` e `IllegalStateException` nas validações |

### Pontos a rever (base para correções futuras)

| ID | Classe | Observação | Prioridade |
|----|--------|------------|------------|
| S01 | `Usuario` | A senha é guardada em texto simples e `getSenha()` é público; o ideal é guardar um *hash* (SHA-256 com *salt* ou BCrypt) e não expor a senha | Alta |
| S02 | `Sistema` | As credenciais e o código de acesso do administrador padrão estão escritos diretamente no construtor | Alta |
| S03 | `Sistema` | `exibirMenuUsuarioComum()` e `exibirMenuAdministrador()` repetem quase todo o código; pode unificar-se num único menu com as opções extra para administradores | Média |
| S04 | `Sistema` | `confirmarLancamento()` procura o lançamento e chama `confirmar()` diretamente, em vez de usar `conta.confirmarLancamento(codigo)` como as outras operações; `buscarLancamentoPorCodigo()` duplica `conta.buscarPorCodigo()` | Média |
| S05 | `Sistema` | O limite de orçamento é fixo (`LIMITE_PADRAO`) e não pode ser escolhido no cadastro | Baixa |
| S06 | `Usuario` | Não há validação do formato do e-mail | Baixa |
| S07 | `Sistema` | `lerCodigo()` usa `-1` como valor de erro; devolver `Optional<Integer>` seria mais claro | Baixa |
| S08 | `Sistema` | `listarLancamentos()` mostra o valor base, sem a taxa adicional das despesas | Baixa |
| S09 | Projeto | Os dados ficam apenas em memória e perdem-se ao encerrar o programa | Média |
