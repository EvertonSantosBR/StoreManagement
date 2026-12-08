# StoreManagement — Sistema de Gestão de Mercado

Sistema em Java para a operação de um pequeno mercado: estoque, vendas no caixa (PDV), usuários, fornecedores e controle financeiro, com acesso diferente para administradores e funcionários.

> Projeto acadêmico entregue como Avaliação 3 (A3) da disciplina **Programação de Soluções Computacionais** (UNIFACS, 2025).

## O problema

Mercados de bairro costumam controlar estoque, caixa e contas a pagar em cadernos ou planilhas soltas. Uma venda não baixa o estoque, a compra de reposição não vira despesa e ninguém sabe ao certo o saldo do mês. O StoreManagement junta essas rotinas num só sistema: cada venda atualiza o estoque e lança a entrada no financeiro.

## Funcionalidades

**Administrador**
- Cadastro, listagem, atualização e remoção de produtos
- Cadastro de funcionários e administradores; gestão de usuários
- Cadastro e gestão de fornecedores
- Registro de entradas e saídas financeiras, despesas pendentes e relatório financeiro
- Compra de reposição para produtos com estoque baixo
- Registro e listagem de vendas; painéis (dashboards)

**Funcionário**
- Gestão de produtos, registro e listagem de vendas e painéis

**Regras e registros**
- Cada venda baixa o estoque e lança a entrada no financeiro automaticamente
- Persistência local em arquivos `.db` por serialização de objetos Java
- Logs de usuários, fornecedores, vendas e financeiro em `logs/`

## Tecnologias

- Java 8+ e Programação Orientada a Objetos (herança: `Usuario` → `Administrador` / `Funcionario`)
- Java Swing (telas de login, PDV, estoque, fornecedores, usuários e financeiro)
- Maven
- Serialização de objetos (`Serializable`) para persistência

## Arquitetura

O código segue uma divisão em camadas no estilo MVC:

```
src/main/java/com/quatrocentosquatro/storemanagement/
├── Main.java        # versão em console: login e menus por perfil
├── model/           # Produto, Venda, ItemVenda, Usuario, Administrador, Funcionario, Fornecedor, Despesa, Financeiro
├── controller/      # GerenciarEstoque, ProcessamentoDeVendas, GerenciarUsuarios, GerenciarFornecedores, Financeiro, LoginController
├── service/         # Estoque
├── views/           # telas Swing (TelaLogin, TelaHome, TelaPDV, TelaEstoque, TelaFinanceiro...)
├── database/        # arquivos .db gerados pela aplicação
└── logs/            # registros de operações
```

## Como executar

Pré-requisitos: JDK 8 ou superior e Maven (opcional).

```bash
git clone https://github.com/EvertonSantosBR/StoreManagement.git
cd StoreManagement
```

**Pela IDE (recomendado):** abra a pasta no IntelliJ, Eclipse ou VS Code (Extension Pack for Java) e execute `Main.java` (versão em console) ou `views/TelaLogin.java` (interface gráfica).

**Pelo terminal:**

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src/main/java -name "*.java")
java -cp out com.quatrocentosquatro.storemanagement.Main
```

Execute sempre a partir da raiz do repositório: os caminhos dos arquivos `.db` e de log são relativos a ela.

> A tela de login gráfica usa credenciais de teste fixas no `LoginController` (somente para demonstração).

## Demonstração

<!-- Substitua pelos prints das telas -->
| Login | PDV | Estoque |
|---|---|---|
| ![Login](docs/login.png) | ![PDV](docs/pdv.png) | ![Estoque](docs/estoque.png) |

## Equipe

- Cauã Sacramento
- Everton Santos
- Gilmar Brito
- João M. Chervinski
- Kaio A. Souza
- Renata Lima
