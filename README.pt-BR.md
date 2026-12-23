# Spring Security Login

[English](README.md) | **Português**

Uma aplicação pequena em Spring Boot, com uma página pública, uma página protegida e uma tela de login própria. É um projeto de estudo, feito a partir do guia oficial do Spring [Securing a Web Application](https://spring.io/guides/gs/securing-web).

## Como funciona

A página inicial é aberta a todos, e a `/hello` pede login. Quem tenta abri-la sem entrar vai para a tela de login e, depois de entrar, cai na página que queria.

Existe um único usuário, guardado em memória: `guest`, com a senha `guest`. A tela de login mostra os dois, já que não há dados reais aqui para proteger.

## Como rodar

É preciso ter o JDK 25 ou mais recente. O Maven vem com o projeto, pelo Maven Wrapper (no Windows, use `.\mvnw.cmd`):

```bash
./mvnw spring-boot:run
```

Depois, abra http://localhost:8080.

## Estrutura do projeto

```
src/main
├── java/com/willclbsn/springsecuritylogin
│   ├── SpringSecurityLoginApplication.java    liga a aplicação
│   ├── MvcConfig.java                         liga cada endereço a uma página
│   └── WebSecurityConfig.java                 regras de acesso, codificador de senha e usuário guest
└── resources/templates                        páginas home, login e hello
```

## Licença

[Apache License 2.0](LICENSE)
