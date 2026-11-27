# API de pesagem neonatal

API REST desenvolvida em iniciação científica na Unifesp para registrar pesagens e acompanhar pacientes e balanças. A aplicação utiliza Java, Spring Boot, Spring Data JPA e MySQL.

## Recursos da API

- `GET /balancas`
- `GET /pacientes/{id}`
- `POST /pesos`
- `GET /log-pacientes`
- `GET /log-balancas`

## Executar localmente

Use o JDK 21. Crie o banco MySQL `incubadora` e configure a URL, o usuário e a senha para o seu ambiente. As configurações ficam em [src/main/resources](src/main/resources).

No PowerShell, execute na raiz:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS, use `sh mvnw spring-boot:run`. Para hospedagem, planeje um serviço com runtime Java e configure a conexão com o banco no ambiente de destino.
