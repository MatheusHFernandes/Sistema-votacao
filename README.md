# 🗳️ Sistema de Votação em Java — POO, Banco de Dados e SOLID

Sistema de votação desenvolvido em **Java** utilizando conceitos de **Programação Orientada a Objetos (POO)**, **conexão com banco de dados** e princípios **SOLID**.

O projeto foi desenvolvido em conjunto por **Matheus Henrique Fernandes Martins** e **Leandro Davi Borges Costa**, com o objetivo de aplicar conceitos de orientação a objetos na construção de um sistema funcional de criação de enquetes, votação e consulta de resultados.

## 🎯 Objetivo

O principal objetivo do projeto foi desenvolver um sistema de votação capaz de armazenar suas informações de forma persistente em um **banco de dados**, permitindo criar enquetes, cadastrar opções de resposta, registrar votos e consultar os resultados.

Além da implementação das funcionalidades, o projeto buscou aplicar conceitos de **POO, SOLID e padrões de projeto**, proporcionando uma estrutura mais organizada e modular.

## ⚙️ Funcionalidades

O sistema possui as seguintes funcionalidades principais:

* Criar novas enquetes;
* Cadastrar múltiplas opções de resposta;
* Salvar enquetes no banco de dados;
* Carregar enquetes armazenadas no banco;
* Listar enquetes disponíveis;
* Realizar votação;
* Identificar a enquete pelo seu ID;
* Registrar o nome do eleitor;
* Verificar a existência da enquete antes da votação;
* Impedir votos duplicados através da camada de proteção;
* Armazenar os votos no banco de dados;
* Consultar os resultados das enquetes;
* Exibir um relatório geral de votação.

## 🧱 Estrutura do projeto

O projeto foi organizado seguindo uma divisão de responsabilidades entre diferentes pacotes:

```text
src/
├── app/
│   └── Main.java
│
├── Controller/
│   └── ProxyProtecao.java
│
├── Interfaces/
│   └── IRegistroDeVoto.java
│
├── Model/
│   ├── Enquete.java
│   ├── RegistroDeVotos.java
│   └── RegistroEmBd.java
│
└── View/
    └── Resultado.java
```

Essa organização separa as responsabilidades do sistema, evitando concentrar toda a lógica em uma única classe.

## 🧩 Programação Orientada a Objetos

O projeto utiliza diversos conceitos de **Programação Orientada a Objetos**, incluindo:

### Encapsulamento

As informações das classes são manipuladas através de atributos e métodos, mantendo o controle sobre o acesso aos dados.

### Abstração

Interfaces e classes são utilizadas para representar responsabilidades específicas do sistema, evitando que a aplicação principal precise conhecer todos os detalhes internos de cada componente.

### Polimorfismo

A utilização de interfaces permite trabalhar com diferentes implementações de uma mesma responsabilidade, tornando o sistema mais flexível.

### Separação de responsabilidades

As classes foram divididas de acordo com suas funções, como gerenciamento das enquetes, persistência no banco, proteção dos votos e apresentação dos resultados.

## 🧠 Princípios SOLID

Durante o desenvolvimento também foram utilizados princípios do **SOLID** para melhorar a organização e manutenção do código.

### S — Single Responsibility Principle

As classes possuem responsabilidades específicas. Por exemplo:

* `Enquete` representa uma enquete;
* `RegistroDeVotos` gerencia as enquetes e votos;
* `RegistroEmBd` é responsável pela persistência no banco;
* `Resultado` trabalha com a apresentação dos resultados;
* `ProxyProtecao` atua na camada de proteção da votação.

### O — Open/Closed Principle

A utilização de interfaces e componentes separados permite ampliar funcionalidades sem precisar modificar diretamente toda a estrutura existente.

### L — Liskov Substitution Principle

As abstrações utilizadas no projeto permitem que implementações compatíveis possam ser utilizadas de acordo com suas interfaces.

### I — Interface Segregation Principle

As interfaces são utilizadas para representar responsabilidades específicas, evitando a criação de contratos desnecessariamente grandes.

### D — Dependency Inversion Principle

O sistema utiliza abstrações, como a interface `IRegistroDeVoto`, para reduzir o acoplamento entre os componentes.

## 🛡️ Proxy de proteção

Um dos elementos utilizados no projeto é a classe:

```text
ProxyProtecao
```

Ela funciona como uma camada intermediária para a realização dos votos.

Antes de registrar uma votação, o sistema utiliza essa camada para realizar verificações relacionadas à votação duplicada e, posteriormente, registrar o voto no banco de dados.

O fluxo pode ser representado de forma simplificada:

```text
Eleitor
   ↓
Sistema de Votação
   ↓
ProxyProtecao
   ↓
Verificação
   ↓
RegistroEmBd
   ↓
Banco de Dados
```

Essa abordagem permite separar a lógica de proteção da lógica principal do sistema.

## 🔄 Singleton

O gerenciamento das enquetes utiliza:

```java
RegistroDeVotos.getInstance();
```

Esse mecanismo implementa o padrão **Singleton**, garantindo a utilização de uma única instância do gerenciador de enquetes durante a execução da aplicação.

## 📢 Observer

O sistema também possui um mecanismo de notificação utilizado para atualizar a visualização dos resultados.

A tela `Resultado` é inscrita como observadora:

```java
gerenciadorEnquetes.notificador.inscrever(tela);
```

Dessa forma, o sistema utiliza o conceito do padrão **Observer**, permitindo que componentes interessados sejam notificados quando ocorrerem alterações relevantes nos dados.

## 🗄️ Banco de Dados

Uma das principais características do projeto é a utilização de **persistência em banco de dados**.

As enquetes e votos não ficam somente armazenados em memória. O sistema possui uma classe específica para trabalhar com o banco:

```text
RegistroEmBd
```

Entre as operações realizadas estão:

* Salvar novas enquetes;
* Carregar enquetes existentes;
* Registrar votos;
* Verificar registros relacionados à votação;
* Recuperar informações para apresentação dos resultados.

Ao iniciar o programa, o sistema tenta carregar as enquetes armazenadas:

```java
gerenciadorEnquetes.inicializarDadosDoBanco();
```

Isso permite que os dados continuem disponíveis mesmo após o encerramento da aplicação.

## 🗳️ Fluxo de votação

O funcionamento básico da votação ocorre da seguinte maneira:

```text
1. Usuário escolhe "Votar"
        ↓
2. Sistema lista as enquetes
        ↓
3. Usuário informa o ID da enquete
        ↓
4. Sistema verifica se a enquete existe
        ↓
5. Usuário informa seu nome
        ↓
6. Usuário informa sua escolha
        ↓
7. ProxyProtecao realiza as verificações
        ↓
8. Voto é registrado
        ↓
9. Dados são persistidos no banco
```

## 📊 Consulta de resultados

A opção **Ver Resultados** recarrega os dados do banco e apresenta um relatório geral:

```java
gerenciadorEnquetes.inicializarDadosDoBanco();

tela.mostrarRelatorioGeral();
```

Isso garante que os resultados apresentados estejam baseados nos dados persistidos.

## 🛠️ Tecnologias e conceitos utilizados

* **Java**
* **Programação Orientada a Objetos**
* **SOLID**
* **Banco de Dados**
* **JDBC**
* **Singleton**
* **Proxy**
* **Observer**
* **Interfaces**
* **Coleções Java**
* **NetBeans**

## 🚀 Como executar

### Pré-requisitos

* Java JDK instalado;
* NetBeans ou outra IDE compatível com Java;
* Banco de dados configurado;
* Driver JDBC correspondente ao banco utilizado;
* Banco de dados em execução.

### Execução

1. Clone ou baixe o repositório.
2. Abra o projeto no NetBeans.
3. Configure a conexão com o banco de dados.
4. Verifique as credenciais utilizadas pela aplicação.
5. Inicie o banco de dados.
6. Execute a classe:

```text
Main.java
```

7. Utilize o menu apresentado no terminal.

## 📚 Aprendizados

O desenvolvimento deste projeto permitiu colocar em prática conceitos importantes de **Java e Programação Orientada a Objetos**, principalmente na criação de uma aplicação dividida em diferentes componentes.

Entre os principais aprendizados estão:

* Estruturação de aplicações Java;
* Organização por responsabilidades;
* Criação e utilização de interfaces;
* Aplicação dos princípios SOLID;
* Utilização de padrões de projeto;
* Persistência de dados em banco de dados;
* Integração entre Java e banco de dados;
* Controle de votação;
* Separação entre modelo, controle e visualização;
* Desenvolvimento de uma aplicação com dados persistentes.

## 🎓 Contexto acadêmico

Este projeto foi desenvolvido como atividade acadêmica com foco na aplicação prática de **Programação Orientada a Objetos, SOLID, padrões de projeto e persistência em banco de dados**.

A proposta foi além da criação de um sistema funcional, buscando aplicar conceitos de arquitetura e organização de software em uma aplicação real de votação.

## 👨‍💻 Autores

**Matheus Henrique Fernandes Martins**

**Leandro Davi Borges Costa**

---

⭐ Projeto desenvolvido durante meus estudos em **Java, Programação Orientada a Objetos, SOLID e Banco de Dados**.
