# VerdeHubSkills — MVP

Plataforma de empregabilidade verde e digital, para **qualquer empresa, em qualquer cidade**.

O talento aprende em trilhas curtas, faz um micro-desafio prático, tem a entrega validada e vira competência comprovada. A empresa publica a vaga e recebe um ranking por Skill Match, com triagem inicial às cegas.

Canoas e Esteio (RS) são apenas a origem dos dados de demonstração, não o limite do mercado.

## Testar em 2 minutos (sem instalar nada)

```bat
testar.bat
```

Isso abre `http://localhost:8080` com o front completo e uma API de demonstração em Python (só biblioteca padrão). Não precisa de Maven, Java ou PostgreSQL.

Fluxo para testar: Início → Arena de Desafios (enviar uma entrega) → Vagas → Ranking (triagem às cegas, top 3: #087 95,5%, #042 86,7%, #115 86,5%) → Solicitar entrevista (desbloqueia o nome) → Entrevistas (Kanban).

## Testar com o back Java real

1. Instale JDK 17+ e Maven, e o PostgreSQL.
2. Crie o banco `verdehubskills` e rode, nesta ordem: `database/schema.sql`, `database/seed.sql`, `database/seed_demo_20_por_estado.sql` (opcional).
3. Em `backend/`, rode `mvn spring-boot:run`.
4. Teste: `GET http://localhost:8080/actuator/health` deve responder `{"status": "UP"}`.
5. Abra `frontend/index.html` — o front detecta a API online e usa ela, em vez dos dados de demonstração.

Ver o passo a passo completo em `TESTAR.md`.

## Estrutura

- `frontend/` — front completo: `index.html`, `app.js`, `styles.css` (Design System v1.0, branco por padrão, botão Modo escuro)
- `backend/` — API Java 17 + Spring Boot 3.3.5, pacote `com.verdehubskills.api`, 5 endpoints do contrato + submissão e entrevista
- `database/` — `schema.sql`, `seed.sql`, `seed_demo_20_por_estado.sql`, `queries.sql` (9 tabelas)
- `data/seed.json` — 100 talentos fictícios de demonstração: 3 do seed + 97 gerados, 20 por estado (RS, SP, RJ, PR, PE)
- `server/mock_api.py` — API de demonstração em Python, mesmos endpoints do contrato
- `docs/` — regras de negócio, contrato de API, dados, tarefas, prompts, design system e diagrama do produto

## Contrato de API (5 endpoints)

- `GET /actuator/health` → `{"status": "UP"}`
- `GET /api/talentos/{id}`
- `GET /api/desafios`
- `GET /api/vagas`
- `GET /api/ranking?vaga={id}` — nunca devolve nome, foto, gênero ou CEP

Extras, já implementados: `POST /api/submissoes`, `POST /api/recrutamento/solicitar-entrevista`, `GET /api/vagas/{id}/candidatos`.

Skill Match = média das proficiências validadas. Validação é manual, por mentor.

## Dados de demonstração

Todos os talentos são fictícios, personas de demonstração. Ninguém é usuário real.
