# Selenium Intro

## Sobre o estudo

Após a introdução a testes automatizados com JUnit e Rest-Assured, iniciei os estudos sobre testes End-To-End com Selenium.

A aplicação possui uma tela simples apenas para interação, o projeto segue todas as regras de Orientação a Objeto com um banco de dados em memória utilizando H2. A tela está implementada no próprio back-end apenas para fins didáticos da interação do back com a tela.

A construção dos testes segue o máximo das boas práticas incentivadas pela própria equipe do Selenium utilizando Page Objects, Linguagem de Domínio, Navegador por teste, etc.

## Tecnologias utilizadas para testes

- Java 8
- Spring Boot
- Maven
- Database H2
- JUnit 5
- Selenium

## Como executar o projeto

Pré-requisitos: JDK 8 e Maven instalados.

```bash
# clonar repositório
git clone https://github.com/amosAbner/selenium-intro.git
# entrar na pasta do projeto
cd selenium-intro
# executar o projeto
mvn spring-boot:run
```

A aplicação sobe em `http://localhost:8080`.

O banco H2 em memória usa, por padrão, o usuário `sa` e senha vazia. Para trocar, defina as variáveis de ambiente `DB_USERNAME` e `DB_PASSWORD` antes de executar.

## Como executar os testes

```bash
mvn test
```

Os testes End-To-End com Selenium abrem um navegador real durante a execução.
