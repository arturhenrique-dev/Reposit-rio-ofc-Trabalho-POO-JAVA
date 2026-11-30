# CASHPLAN

Aplicação de consola desenvolvida em **Java** no âmbito da disciplina de Programação Orientada a Objetos (POO). O CASHPLAN permite cadastrar utilizadores, autenticá-los e registar lançamentos financeiros, gerando um relatório com o total movimentado.

> **Repositório:** `git@github.com:arturhenrique-dev/Reposit-rio-ofc-Trabalho-POO-JAVA.git`

---

## Índice

1. [Visão geral](#visão-geral)
2. [Conceitos de POO aplicados](#conceitos-de-poo-aplicados)
3. [Arquitetura e diagrama de classes](#arquitetura-e-diagrama-de-classes)
4. [Descrição das classes e interfaces](#descrição-das-classes-e-interfaces)
5. [Fluxo de execução](#fluxo-de-execução)
6. [Como compilar e executar](#como-compilar-e-executar)
7. [Exemplo de utilização](#exemplo-de-utilização)
8. [Regras de negócio e validações](#regras-de-negócio-e-validações)
9. [Estado atual e limitações conhecidas](#estado-atual-e-limitações-conhecidas)
10. [Registo de correções e melhorias](#registo-de-correções-e-melhorias)
11. [Checklist de revisão](#checklist-de-revisão)
12. [Autor](#autor)

---

## Visão geral

| Item | Detalhe |
|------|---------|
| Linguagem | Java |
| Tipo | Aplicação de consola (terminal) |
| Entrada de dados | `Scanner` (`System.in`) |
| Persistência | Em memória (os dados perdem-se ao encerrar o programa) |
| Paradigma | Programação Orientada a Objetos |

### Funcionalidades

- Cadastro de utilizadores (com bloqueio de e-mail duplicado)
- Login com e-mail e senha
- Registo de lançamentos financeiros (descrição e valor)
- Relatório de lançamentos com data, descrição, valor e total
- Logout

---

## Conceitos de POO aplicados

| Conceito | Onde aparece |
|----------|--------------|
| **Encapsulamento** | Atributos `private` em `Usuario` e `Administrador`, acedidos por getters |
| **Herança** | `Administrador` estende `Usuario` |
| **Interface** | `Autenticavel`, implementada por `Usuario` e `Administrador` |
| **Sobrescrita de métodos** | `Administrador.autenticar(String)` sobrescreve `Usuario.autenticar(String)` |
| **Polimorfismo** | Um `Administrador` pode ser tratado como `Usuario` / `Autenticavel` |
| **Coleções** | `List<Usuario>` em `Sistema` e `List<Lancamento>` (`ArrayList`) em `Usuario` |
| **Tratamento de exceções** | `NumberFormatException` na leitura de opções e valores numéricos |

---

## Arquitetura e diagrama de classes

```
            +-----------------------+
            |  <<interface>>        |
            |  Autenticavel         |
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
            | - lancamentos : List  |
            |-----------------------|
            | + autenticar(senha)   |
            | + getNome()           |
            | + getEmail()          |
            | + getLancamentos()    |
            | + adicionarLancamento |
            +-----------^-----------+
                        |
                        | extends
            +-----------+-----------+
            |    Administrador      |
            |-----------------------|
            | - codigoAcesso        |
            |-----------------------|
            | + autenticar(senha)   |  (override)
            | + getCodigoAcesso()   |
            +-----------------------+

  +----------------------------------------+
  |                Sistema                 |
  |----------------------------------------|
  | - usuarios : List<Usuario>             |
  | - usuarioLogado : Usuario              |
  | - scanner : Scanner                    |
  |----------------------------------------|
  | + iniciar()                            |
  | - realizarLogin()                      |
  | - cadastrarUsuario()                   |
  | - exibirMenuUsuario()                  |
  | - cadastrarLancamento()                |
  | - gerarRelatorios()                    |
  +----------------------------------------+
        usa (1 .. *) Usuario  ->  possui (0 .. *) Lancamento
```

---

## Descrição das classes e interfaces

### `Autenticavel` (Interface)

Define o contrato de autenticação da aplicação.

```java
boolean autenticar(String senha);
```

Qualquer classe que implemente a interface deve fornecer a lógica de validação de senha.

### `Usuario` (Classe)

Representa o utilizador do CASHPLAN e implementa `Autenticavel`.

- **Atributos privados:** `nome`, `email`, `senha`, `lancamentos` (`List<Lancamento>`, inicializada como `ArrayList`).
- **`autenticar(String senha)`:** compara de forma segura a senha recebida com a armazenada.
- **`getNome()`, `getEmail()`, `getLancamentos()`:** acesso de leitura aos dados.
- **`adicionarLancamento(Lancamento lancamento)`:** regista um novo lançamento apenas se o objeto não for nulo.

### `Administrador` (Classe)

Estende `Usuario` e implementa `Autenticavel`.

- **Atributo privado:** `codigoAcesso`, exposto por `getCodigoAcesso()`.
- **Construtor:** inicializa os dados herdados com `super(nome, email, senha)`.
- **`autenticar(String senha)` (sobrescrito):** verifica primeiro se o parâmetro não é nulo e só depois delega a validação para `super.autenticar(senha)`.

### `Lancamento` (Classe)

Representa um lançamento financeiro. Pela utilização no `Sistema`, guarda **data**, **descrição** e **valor**.

> **A confirmar:** a descrição detalhada desta classe (atributos, construtores, validações) deve ser completada a partir do código-fonte.

### `Sistema` (Classe)

Coordena a execução interativa no terminal.

- **Estado interno:** `List<Usuario> usuarios`, `Usuario usuarioLogado` e `Scanner`.
- **`iniciar()`:** apresenta o menu principal (login, cadastrar utilizador, sair). Entradas não numéricas são tratadas com `NumberFormatException`.
- **`realizarLogin()`:** pede e-mail e senha; percorre os utilizadores comparando o e-mail (ignorando maiúsculas/minúsculas) e chamando `autenticar`.
- **`cadastrarUsuario()`:** recolhe nome, e-mail e senha; impede e-mail duplicado e adiciona um novo `Usuario` à lista.
- **`exibirMenuUsuario()`:** menu do utilizador autenticado (cadastrar lançamento, gerar relatórios, logout). O logout limpa `usuarioLogado`.
- **`cadastrarLancamento()`:** lê descrição e valor (aceita vírgula ou ponto como separador decimal), cria um `Lancamento` e associa-o ao utilizador com sessão iniciada.
- **`gerarRelatorios()`:** percorre os lançamentos do utilizador autenticado, mostra data, descrição e valor (duas casas decimais) e o somatório total; informa quando não há lançamentos.

---

## Fluxo de execução

```
Início
  |
  v
Menu principal ---- 1. Login ----------> realizarLogin()
  |                                          |
  |                                  sucesso? --não--> volta ao menu
  |                                          |sim
  |                                          v
  |                                  Menu do utilizador
  |                                   1. Cadastrar lançamento
  |                                   2. Gerar relatórios
  |                                   3. Logout (usuarioLogado = null)
  |
  +--------- 2. Cadastrar utilizador --> cadastrarUsuario()
  |
  +--------- 3. Sair ------------------> encerra o programa
```

---

## Como compilar e executar

**Requisitos:** JDK 8 ou superior (recomendado JDK 17+).

```bash
# Clonar o repositório
git clone git@github.com:arturhenrique-dev/Reposit-rio-ofc-Trabalho-POO-JAVA.git
cd Reposit-rio-ofc-Trabalho-POO-JAVA

# Compilar (ajustar o caminho conforme a estrutura real do projeto)
javac -d out src/*.java

# Executar (substituir <ClassePrincipal> pela classe que contém o main)
java -cp out <ClassePrincipal>
```

> **A confirmar:** caminho dos ficheiros-fonte e nome da classe com o método `main`.

Também é possível abrir o projeto numa IDE (IntelliJ IDEA, Eclipse, NetBeans ou VS Code) e executar a classe principal.

---

## Exemplo de utilização

```
===== CASHPLAN =====
1 - Login
2 - Cadastrar utilizador
3 - Sair
Opção: 2
Nome: Maria
E-mail: maria@email.com
Senha: ****
Utilizador cadastrado com sucesso!

Opção: 1
E-mail: maria@email.com
Senha: ****
Login efetuado!

1 - Cadastrar lançamento
2 - Gerar relatórios
3 - Logout
Opção: 1
Descrição: Mercado
Valor: 150,75
Lançamento registado!

Opção: 2
--- Relatório ---
[data] Mercado ........ 150.75
Total: 150.75
```

> Os textos acima são ilustrativos; ajustar às mensagens reais do programa.

---

## Regras de negócio e validações

| # | Regra | Local |
|---|-------|-------|
| RN01 | Não é permitido cadastrar dois utilizadores com o mesmo e-mail | `Sistema.cadastrarUsuario()` |
| RN02 | A comparação de e-mail no login ignora maiúsculas/minúsculas | `Sistema.realizarLogin()` |
| RN03 | Só se adiciona lançamento se o objeto não for nulo | `Usuario.adicionarLancamento()` |
| RN04 | O valor do lançamento aceita `,` ou `.` como separador decimal | `Sistema.cadastrarLancamento()` |
| RN05 | Opções de menu não numéricas não interrompem o programa | `Sistema.iniciar()` |
| RN06 | Administrador rejeita senha nula antes de validar | `Administrador.autenticar()` |
| RN07 | O relatório apresenta valores com 2 casas decimais e o total | `Sistema.gerarRelatorios()` |

---

## Estado atual e limitações conhecidas

Pontos identificados a partir da descrição do projeto, para servirem de ponto de partida em correções futuras:

| ID | Ponto de atenção | Prioridade sugerida |
|----|------------------|---------------------|
| L01 | Os dados são guardados apenas em memória (sem ficheiro ou base de dados) | Média |
| L02 | Confirmar se a senha é guardada em texto simples; o ideal é usar *hash* (ex.: SHA-256 com *salt* ou BCrypt) | Alta |
| L03 | `Administrador.codigoAcesso` existe mas não parece ser validado em nenhum fluxo | Média |
| L04 | O `Sistema` não indica onde um `Administrador` é criado/utilizado; cadastro cria apenas `Usuario` | Média |
| L05 | Não há validação de formato de e-mail | Baixa |
| L06 | Não há validação de valores negativos/zero em lançamentos, nem distinção entre receita e despesa | Média |
| L07 | Não há opção para editar ou remover lançamentos | Baixa |
| L08 | Relatório limitado a listagem + total (sem filtros por data, categoria ou saldo) | Baixa |
| L09 | A classe `Sistema` concentra interface, leitura de dados e regras; pode ser dividida em camadas | Baixa |
| L10 | Ausência de testes automatizados (JUnit) | Média |

---

## Registo de correções e melhorias

Usar esta tabela para documentar cada alteração futura (acrescentar uma linha por correção).

| Data | ID | Descrição da alteração | Classe(s) afetada(s) | Responsável | Estado |
|------|----|------------------------|----------------------|-------------|--------|
| AAAA-MM-DD | L02 | *(exemplo)* Aplicar hash às senhas | `Usuario` | — | Pendente |
| | | | | | |

**Convenção de estados:** `Pendente` · `Em andamento` · `Concluído` · `Descartado`

---

## Checklist de revisão

Antes de cada entrega ou *commit* importante:

- [ ] O projeto compila sem erros nem *warnings* relevantes
- [ ] Todas as opções dos menus foram testadas (incluindo entradas inválidas e vazias)
- [ ] Cadastro com e-mail duplicado é bloqueado
- [ ] Login com senha errada e com e-mail inexistente falha corretamente
- [ ] Valores com vírgula e com ponto são aceites no lançamento
- [ ] Relatório sem lançamentos mostra a mensagem apropriada
- [ ] Logout limpa a sessão (`usuarioLogado = null`)
- [ ] Atributos continuam `private`, com acesso por métodos
- [ ] README atualizado com as alterações feitas

---

## Autor

Desenvolvido por **arturhenrique-dev** como trabalho de Programação Orientada a Objetos em Java.pattern matching com `instanceof` em `ContaPlanejamento`).
