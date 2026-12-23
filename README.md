# Spring Security Login

**English** | [Português](README.pt-BR.md)

A small Spring Boot application with a public page, a protected page and its own login screen. It is a study project, made by following the official Spring guide [Securing a Web Application](https://spring.io/guides/gs/securing-web).

## How it works

The home page is open to everyone, and `/hello` asks for a login. Anyone who tries to open it without signing in is sent to the login page and, after signing in, lands on the page they asked for.

There is a single user, kept in memory: `guest`, with the password `guest`. The login page shows both, since there is no real data here to protect.

## How to run

You need JDK 25 or newer. Maven comes with the project, through the Maven Wrapper (on Windows, use `.\mvnw.cmd`):

```bash
./mvnw spring-boot:run
```

Then open http://localhost:8080.

## Project structure

```
src/main
├── java/com/willclbsn/springsecuritylogin
│   ├── SpringSecurityLoginApplication.java    starts the application
│   ├── MvcConfig.java                         links each address to a page
│   └── WebSecurityConfig.java                 access rules, password encoder and guest user
└── resources/templates                        home, login and hello pages
```

## License

[Apache License 2.0](LICENSE)
