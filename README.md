# 🚗 CarConnect - Sistema de Gerenciamento de Concessionária

## 📋 Visão Geral do Projeto

O **CarConnect** é um sistema desenvolvido como parte do projeto **A3** da faculdade. O objetivo principal da aplicação é otimizar e automatizar o gerenciamento das atividades cotidianas de uma concessionária de veículos, tornando os processos mais práticos, organizados e eficientes.

A aplicação oferece um ambiente integrado para o controle de estoque, gestão de usuários por perfil de acesso, agendamento de visitas e registro de vendas com baixa automática de estoque, aplicando conceitos avançados de **Programação Orientada a Objetos (POO)**, **Java Generics**, padrões de projeto (*Factory* e *Template Method*) e persistência relacional via JDBC.

---

## 🚀 Principais Funcionalidades

- **Controle de Acesso por Perfil (RBAC):** Telas e permissões adaptadas dinamicamente para **Gestor**, **Vendedor** e **Cliente**.
- **Inicialização Automática e Primeiro Acesso Seguro:**
  - Criação automática de um **Gestor Administrador Inicial** caso o banco de dados esteja vazio.
  - Cadastros internos realizados por gestores/vendedores definem o **CPF como senha provisória**, exigindo troca obrigatória de senha no primeiro login.
- **Gestão Unificada de Pessoas:** Cadastro, edição, listagem e exclusão de Clientes, Vendedores e Gestores.
- **Catálogo e Controle de Estoque de Veículos:** Gestão completa de automóveis (marca, modelo, ano, combustível, condição, preço e quantidade em estoque).
- **Agendamento de Visitas:** Marcação, remarcação e cancelamento de visitas entre clientes e vendedores, com visualização filtrada por usuário logado.
- **Registro de Negociações (Vendas):** Fechamento de vendas com validação de disponibilidade e **baixa automática de 1 unidade** no estoque do veículo.
- **Interface Gráfica em Java Swing:** Navegação fluida baseada em `CardLayout` e componentes padronizados.

---

## 🏗️ Arquitetura do Projeto

O projeto está organizado em camadas bem definidas (`Tela → Serviço → DAO`):

```text
src/
├── App.java                 # Ponto de entrada da aplicação
├── banco/                   # Gerenciamento de conexão JDBC (BancoDeDados) e exceções
├── config/                  # Inicialização do sistema e criação do admin padrão (AppConfig)
├── dao/                     # DaoGenerico<T, ID>, DaoFactory e DAOs concretos (INNER JOIN / JDBC)
├── entidades/               # Modelos de domínio (Pessoa, Cliente, Vendedor, Gestor, Veiculo, etc.)
├── servicos/                # Regras de negócio, validações e orquestração (ServicoBase<T, ID>)
└── telas/                   # Interface gráfica Swing (Login, Dashboard, Veículos, Agendamentos, Vendas)
```

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java (JDK 21 / 25+)
- **Interface Gráfica (GUI):** Java Swing
- **Banco de Dados:** MySQL + JDBC (`mysql-connector-j`)

---

## 📦 Como Executar o Projeto

### Pré-requisitos

Certifique-se de ter instalado em sua máquina:

- **Java Development Kit (JDK 21 ou superior)**
- **MySQL Server**
- Uma IDE de sua preferência (**VS Code**, **IntelliJ IDEA**, **Eclipse** ou **NetBeans**)

### Passos para Instalação

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/jean-batista/carconnect.git
   ```

2. **Configure o Banco de Dados:**
   - Crie um banco de dados MySQL (ex: `carconnect_db`).
   - Execute o script SQL de criação das tabelas (`tabela_pessoa`, `tabela_cliente`, `tabela_vendedor`, `tabela_gestor`, `tabela_veiculo`, `tabela_agendamento` e `tabela_negociacao`).

3. **Configure a Conexão (`database.properties`):**
   - Copie o arquivo `database.properties.example` na raiz do projeto e renomeie para `database.properties`.
   - Preencha a URL do banco, usuário e senha do seu MySQL:
     ```properties
     dburl=jdbc:mysql://localhost:3306/carconnect_db?useSSL=false&serverTimezone=UTC
     user=root
     password=sua_senha_aqui
     ```

4. **Execute a Aplicação:**
   - Abra o projeto em sua IDE, localize a classe `src/App.java` e execute o método `main`.

---

## 🔐 Credenciais de Acesso Inicial (Administrador)

Na primeira execução do sistema, caso não exista nenhum gestor cadastrado no banco de dados, a classe `AppConfig` cria automaticamente o usuário administrador padrão:

| Perfil | E-mail | Senha |
| :--- | :--- | :--- |
| **Gestor (Administrador Inicial)** | `administrador@inicial.com` | `admin123` |

> **Observação:** Caso um gestor ou vendedor cadastre novos usuários internamente pelo sistema, a senha provisória será o **CPF (apenas números)** do usuário cadastrado, e o sistema solicitará a criação de uma senha definitiva no primeiro login.
