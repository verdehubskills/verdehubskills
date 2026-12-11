# Como testar o MVP — VerdeHubSkills

## Opção A — Teste imediato, sem instalar nada (recomendado primeiro)

1. Descompacte o zip.
2. No Windows, clique duas vezes em `testar.bat`. No Linux/Mac, rode `sh testar.sh`.
3. Abra `http://localhost:8080` no navegador.
4. Teste o fluxo completo:
   - Landing: hero escuro, estatísticas de demonstração, radar de competências.
   - Entrar como Talento: Painel do Talento (#087, 290 XP, 95,5%), radar, vagas que combinam, minhas trilhas e candidaturas.
   - Área do Recrutador: publicar vaga, ranking às cegas e Kanban de entrevistas.
   - Início: trilhas e Painel do Talento (#087, 290 XP, 95,5%).
   - Arena de Desafios: digite uma URL e clique em "Enviar entrega" — status fica Pendente.
   - Vagas: vaga 10 e vaga 11.
   - Ranking: top 3 tem que ser #087 95,5%, #042 86,7%, #115 86,5%. Só código, cidade, XP e match.
   - Clique em "Solicitar entrevista" em um talento — o nome é desbloqueado e vai para o Kanban.
   - Entrevistas: Kanban Aguardando / Confirmada / Concluída.
   - Clique em "Modo escuro" no topo para testar o tema escuro.

Se a porta 8080 já estiver em uso, feche o outro programa ou edite a porta em `server/mock_api.py`.

## Opção B — Back Java real + PostgreSQL

1. Instale JDK 17 ou superior, Maven e PostgreSQL.
2. Crie o banco:
   ```sql
   CREATE DATABASE verdehubskills;
   ```
3. Rode, nesta ordem, no PostgreSQL:
   - `database/schema.sql`
   - `database/seed.sql`
   - `database/seed_demo_20_por_estado.sql` (opcional, 97 talentos fictícios de demonstração)
4. Em `backend/`, rode:
   ```bat
   mvn spring-boot:run
   ```
   A senha padrão do banco é `postgres` (usuário `postgres`). Para trocar, use as variáveis `DB_URL`, `DB_USER` e `DB_PASSWORD`.
5. Teste os endpoints:
   - `GET http://localhost:8080/actuator/health` → `{"status": "UP"}`
   - `GET http://localhost:8080/api/desafios`
   - `GET http://localhost:8080/api/vagas`
   - `GET http://localhost:8080/api/ranking?vaga=10`
   - `GET http://localhost:8080/api/talentos/2`
6. Com o back no ar, abra `frontend/index.html` ou `http://localhost:8080` — o front vai mostrar "Fonte: API Java em localhost:8080 (online)".

**Atenção:** a compilação do back Java não foi verificada nesta máquina (sem Java/Maven aqui). Se o `mvn spring-boot:run` der erro, copie o erro e teste com a Opção A, que já funciona.

## Subir para um repositório local (git)

```bat
git init
git add .
git commit -m "MVP VerdeHubSkills: front, back, banco e dados de demonstração"
```

Depois é só adicionar o remoto do GitHub e dar `git push`, quando o repositório novo estiver criado.
