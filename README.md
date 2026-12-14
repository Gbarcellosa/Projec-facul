# EcoDenúncia

O **EcoDenúncia** é uma aplicação para registrar descarte irregular de resíduos e encontrar opções de coleta próximas.

O projeto combina um **frontend PWA em HTML, CSS e JavaScript** com uma **API REST em Java e Spring Boot**. O usuário pode informar uma descrição, o tipo de resíduo, uma localização, um contato opcional e uma foto opcional. As denúncias são armazenadas em PostgreSQL e podem ser consultadas pela interface ou pelos endpoints da API.

## Funcionalidades

- Cadastro de denúncias com descrição, tipo de resíduo e localização.
- Inclusão opcional de foto, contato e data/hora de criação.
- Tipos de resíduo aceitos pela API: `Reciclável`, `Comum` e `Entulho`.
- Consulta das 50 denúncias mais recentes.
- Consulta individual de uma denúncia e de sua foto.
- Busca de endereço por CEP com a API pública ViaCEP.
- Links para pesquisar pontos de reciclagem, ecopontos e locais de descarte no Google Maps.
- Interface responsiva com instalação como PWA e cache de arquivos estáticos pelo Service Worker.

> O sistema atual registra o status inicial `PENDENTE`, mas não inclui uma tela ou endpoint para alterar o status de uma denúncia.

## Tecnologias

### Frontend

- HTML5 e CSS3
- JavaScript
- Manifesto PWA e Service Worker
- API ViaCEP
- Google Maps, por meio de links de busca
- Phosphor Icons

### Backend

- Java 17
- Spring Boot 3.3
- Spring Web
- Spring Data JPA / Hibernate
- Bean Validation
- Lombok
- PostgreSQL
- H2 para testes
- Spring Actuator

### Desenvolvimento e infraestrutura

- Maven Wrapper
- Docker e Docker Compose
- GitHub Actions

## Como usar

1. Abra a página `denun.html` em um servidor estático.
2. Na tela inicial, acompanhe as denúncias recentes e as estatísticas carregadas pela API.
3. Clique em **Fazer Denúncia** e preencha:
   - descrição;
   - tipo de resíduo;
   - localização;
   - contato opcional;
   - foto opcional.
4. Use **Ver Pontos de Coleta** para informar um CEP e abrir pesquisas de pontos próximos no Google Maps.

## Executar localmente

### Pré-requisitos

- Java 17
- Docker e Docker Compose, para a opção recomendada
- Maven não é obrigatório quando o Maven Wrapper estiver disponível

### Opção 1: Docker Compose

Na raiz do projeto, crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Defina pelo menos `POSTGRES_PASSWORD` e ajuste as demais variáveis. Depois execute:

```bash
docker compose up --build
```

A aplicação ficará disponível em:

- Frontend: `http://localhost:8080` se o frontend for servido por um servidor estático
- API: `http://localhost:8080`
- PostgreSQL: porta `5432`

Observação: o `docker-compose.yml` sobe o backend e o PostgreSQL, mas não inclui um servidor para os arquivos HTML. Use uma opção separada de servidor estático para o frontend.

### Opção 2: Maven com PostgreSQL

Configure o banco PostgreSQL e copie o arquivo de ambiente:

```bash
cp .env.example .env
```

No Linux ou macOS, execute:

```bash
./mvnw spring-boot:run
```

No Windows:

```bat
mvnw.cmd spring-boot:run
```

Em outro terminal, sirva o frontend:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000/denun.html`.

### Opção 3: testes com H2

Os testes usam um banco H2 em memória:

```bash
./mvnw test
```

No Windows:

```bat
mvnw.cmd test
```

## Variáveis de ambiente

| Variável | Uso |
|---|---|
| `DB_URL` | URL JDBC do PostgreSQL |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `POSTGRES_DB` | Nome do banco no Docker Compose |
| `POSTGRES_USER` | Usuário do PostgreSQL no Docker Compose |
| `POSTGRES_PASSWORD` | Senha do PostgreSQL no Docker Compose |
| `CORS_ORIGINS` | Origens permitidas pelo CORS, separadas por vírgula |
| `PORT` | Porta do backend |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | Estratégia de atualização do schema JPA |

Em produção, configure `CORS_ORIGINS` com os domínios reais do frontend. O arquivo `.env.example` usa `*` apenas como exemplo de desenvolvimento.

## API REST

A API usa o caminho base `/denuncia`.

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/denuncia` | Cria uma denúncia usando `multipart/form-data` |
| `GET` | `/denuncia` | Lista as 50 denúncias mais recentes |
| `GET` | `/denuncia/{id}` | Busca uma denúncia pelo identificador |
| `GET` | `/denuncia/{id}/foto` | Retorna a foto armazenada para a denúncia |
| `GET` | `/actuator/health` | Retorna o estado de saúde da aplicação |

Campos esperados no `POST`:

| Campo | Obrigatório | Tipo |
|---|---:|---|
| `descricao` | Sim | texto, até 1000 caracteres |
| `tipoResiduo` | Sim | `Reciclável`, `Comum` ou `Entulho` |
| `localizacao` | Sim | texto, até 300 caracteres |
| `contato` | Não | texto, até 100 caracteres |
| `foto` | Não | imagem JPEG, PNG, WebP ou GIF, até 5 MB |

Exemplo simplificado com `curl`:

```bash
curl -X POST http://localhost:8080/denuncia \
  -F "descricao=Lixo acumulado na calçada" \
  -F "tipoResiduo=Comum" \
  -F "localizacao=Rua Exemplo, Centro" \
  -F "contato=(11) 99999-9999"
```

## Estrutura do projeto

```text
.
├── css/                         # Estilos das páginas
├── icons/                       # Ícones do PWA
├── script/                      # JavaScript do frontend
├── src/
│   ├── main/
│   │   ├── java/com/lixozero/backend/
│   │   │   ├── config/          # CORS e tratamento global de erros
│   │   │   ├── controller/      # Endpoints REST
│   │   │   ├── model/           # Entidades Denuncia e FotoDenuncia
│   │   │   ├── repository/      # Repositórios JPA
│   │   │   └── service/         # Regras de cadastro e consulta
│   │   └── resources/           # Configuração da aplicação
│   └── test/
│       ├── java/                # Testes unitários e de integração
│       └── resources/           # Configuração H2 dos testes
├── denun.html                   # Tela inicial
├── denuncia.html                # Formulário de denúncia
├── pontos.html                 # Busca de pontos por CEP
├── detalhes.html               # Detalhes de um ponto selecionado
├── sucesso.html                # Confirmação após envio
├── manifest.json                # Manifesto PWA
├── service-worker.js            # Cache offline dos recursos estáticos
├── Dockerfile                   # Build em etapas da aplicação Java
├── docker-compose.yml           # Backend e PostgreSQL
├── pom.xml                      # Dependências e plugins Maven
└── mvnw / mvnw.cmd              # Maven Wrapper
```

## Testes

O projeto inclui testes para inicialização da aplicação, serviço de denúncias e controller REST.

```bash
./mvnw test
```

Para executar uma classe específica:

```bash
./mvnw test -Dtest=DenunciaServiceTest
./mvnw test -Dtest=DenunciaControllerTest
```
