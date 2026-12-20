<p align="center">
  <img src="docs/assets/logo.svg#gh-light-mode-only" alt="Logo WaitOrBuy" width="220">
  <img src="docs/assets/logo-dark.svg#gh-dark-mode-only" alt="Logo WaitOrBuy" width="220">
</p>

<p align="center">
  <img src="docs/assets/wordmark.svg#gh-light-mode-only" alt="WaitOrBuy" width="420">
  <img src="docs/assets/wordmark-dark.svg#gh-dark-mode-only" alt="WaitOrBuy" width="420">
</p>

<p align="center">
  <strong>Compare preços de jogos de PC em reais, acompanhe o histórico e descubra se vale esperar.</strong>
</p>

<p align="center">
  <a href="https://waitorbuy.guaxim.com"><img alt="Acessar o WaitOrBuy" src="https://img.shields.io/badge/Acessar%20o%20WaitOrBuy-waitorbuy.guaxim.com-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

<p align="center">
  <a href="#início-rápido">Início rápido</a> ·
  <a href="#funcionalidades">Funcionalidades</a> ·
  <a href="#arquitetura">Arquitetura</a> ·
  <a href="#honestidade-dos-dados">Honestidade dos dados</a> ·
  <a href="#documentação">Documentação</a>
</p>

---

## Sobre

O **WaitOrBuy** mostra o mesmo jogo em várias lojas, em reais, do mais barato ao mais caro. Ele guarda o histórico de preços, avisa quando o jogo chega ao preço desejado e responde à pergunta central: **"vale esperar?"**, comparando o preço atual com o histórico e as grandes liquidações.

Projeto de Integração de Dados: PostgreSQL + MongoDB + Firebase, ETL em Python, API FastAPI e frontend React.

## Funcionalidades

- **Comparação em R$** entre lojas, do mais barato ao mais caro.
- **Busca de qualquer jogo de PC**: jogos fora do banco são descobertos ao vivo (Steam, Epic, GOG e CheapShark em paralelo), cadastrados e já saem com preços. Só entram jogos-base de PC, sem DLC, trilha ou jogo só de console.
- **Veredito "vale esperar?"** com confiança, motivos e liquidações sazonais.
- **Histórico de preços** com gráfico.
- **Wishlist e alertas** de preço, com aviso na plataforma e e-mail (KNIME).
- **Login** com Firebase Auth.

## Início rápido

Pré-requisitos: Docker Desktop (Compose v2), `make` (no Windows, use `bash scripts/demo.sh`) e internet para o ETL real. Sem internet, o script usa o snapshot offline.

```bash
git clone <repo> && cd waitorbuy
cp .env.example .env      # opcional: o demo.sh copia sozinho
make demo                 # sobe tudo, migra, roda o ETL, gera histórico simulado e cria o usuário demo
```

Abra <http://localhost:5173> (login: `demo@waitorbuy.test` / `demo-123456`).

Para ver só as telas, sem subir a stack: `cd frontend && npm install && npm run dev:mock` (dados fictícios).

| Serviço | Endereço |
|---|---|
| Frontend | `http://localhost:5173` |
| API / Swagger | `http://localhost:8001/docs` |
| PostgreSQL | `localhost:5433` (só loopback) |
| MongoDB | `localhost:27018` (só loopback) |
| Firestore / Auth Emulator | `:8080` / `:9099` |

### Comandos

| Alvo | O que faz |
|---|---|
| `make demo` / `make demo-offline` | Sobe tudo / restaura o snapshot sem internet (`db/demo_snapshot.sql`). O ETL real leva alguns minutos. |
| `make verify` | `ruff` + `pytest` no backend em execução. |
| `make test-emulator` | Suíte completa (inclui Auth/Firestore) contra o Firebase Emulator. |
| `make e2e` | Fluxo ponta a ponta usando o emulador. |
| `make alerts-eval` | Avalia os alertas agora. |
| `make reset` | `docker compose down -v` (**apaga os dados**). |

Passo a passo manual: `make up && make migrate && make etl && make seed-demo`.

## Configuração

### Firebase: dois modos, escolhidos no `.env`

1. **Emulador** (padrão de um clone novo, sem conta Google): `docker-compose.emulator.yml`, projeto `demo-waitorbuy`.
2. **Firebase real**: `COMPOSE_FILE=docker-compose.yml,docker-compose.real.yml`, `FIREBASE_CREDENTIALS=/run/secrets/firebase.json` e a credencial em `firebase/credentials.json` (no `.gitignore`). O frontend usa as chaves de `frontend/.env`.

A avaliação de alertas usa o índice `firebase/firestore.indexes.json`. Se ele ainda não foi publicado (`firebase deploy --only firestore:indexes`), o backend filtra em memória e registra um aviso.

### Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `DATABASE_URL`, `MONGO_URL` | Conexões com PostgreSQL e MongoDB |
| `RAWG_API_KEY` | Opcional: gêneros e tempo de jogo reais |
| `ETL_INTERVAL_HOURS` / `ETL_PAUSE_SECONDS` | Intervalo do ciclo (4) e pausa entre chamadas (1,5) |
| `ADMIN_TOKEN` | **Troque fora de dev** |
| `AFFILIATE_TAG` | Tag de afiliado |
| `FRONTEND_ORIGIN` | Origem permitida no CORS |
| `FIREBASE_PROJECT_ID`, `FIRESTORE_EMULATOR_HOST`, `FIREBASE_AUTH_EMULATOR_HOST` | Firebase / emuladores |
| `FIREBASE_CREDENTIALS` | Opcional: push FCM |
| `RATE_LIMIT_PER_MIN` | Limite por IP (300) |

## Arquitetura

```
Lojas / APIs públicas ──► ETL (Python) ──► PostgreSQL (preços, histórico)
                                      └──► MongoDB    (catálogo)
                                                │
Firebase (Auth, Firestore) ◄──► API FastAPI ◄───┘
                                      │
                               Frontend React
```

| Pasta | Conteúdo |
|---|---|
| `etl/` | Jobs e clientes por fonte |
| `backend/app/` | API FastAPI |
| `db/migrations/` | SQL versionado |
| `frontend/` | Interface React/Vite |
| `firebase/` | Emuladores, regras e índices |
| `hop/` | Pipeline Apache Hop (PTAX → Postgres) |
| `knime/` | Workflow de e-mail da wishlist e guias |
| `scripts/`, `tests/`, `docs/` | Automação, testes e documentação |

### Lojas conectadas

- **Preço real em R$:** Steam, GOG, Epic, Nuuvem e Instant Gaming.
- **Estimativa via CheapShark:** Humble Store, Fanatical, GreenManGaming, Gamesplanet, GamersGate, GameBillet, IndieGala, WinGameStore (e Ubisoft/DreamGame quando têm oferta).
- **Auxiliares:** Banco Central (PTAX), Steam appdetails e RAWG (opcional).

A lista viva está em `GET /api/platforms` e na tela **Lojas**. Fontes descartadas: [docs/API_NOTES.md](docs/API_NOTES.md).

### Integração visual

- **Apache Hop:** pipeline da cotação PTAX, pronto e testado (`bash scripts/hop_fx.sh`, ver [hop/README.md](hop/README.md)).
- **KNIME:** o workflow `wf4_wishlist_email` envia um e-mail por pessoa com os jogos da wishlist em bom preço (veredito "comprar agora"). Roda sob demanda, fora do Docker. Veja [uso](knime/COMO_E_USADO.md), [montagem](knime/COMO_FOI_FEITO.md) e [por que é integração de dados](knime/POR_QUE_INTEGRACAO.md).

## Honestidade dos dados

- **Preço real em R$:** `steam_brl`, `gog_brl`, `epic_brl`, `nuuvem_brl` e `instantgaming_brl`, lidos de páginas/APIs públicas. GOG e Epic usam endpoints **não oficiais**; se falharem, o jogo mantém a estimativa da CheapShark.
- **Estimativa:** nas demais lojas, USD da CheapShark × PTAX de venda do Banco Central (`converted_usd`). Pode divergir do preço real.
- **Histórico:** só acumula com o tempo. `make seed-demo` gera 180 dias **simulados** (`is_simulated=true`), e o dado real nunca é sobrescrito.
- **Catálogo:** sem `RAWG_API_KEY`, gêneros e tempo de jogo vêm de fixtures (`is_fixture=true`).
- Datas de liquidações sazonais são aproximadas.

## Documentação

[API](docs/API.md) · [Arquitetura](docs/ARCHITECTURE.md) · [Contratos](docs/CONTRACTS.md) · [Dicionário de dados](docs/DATA_DICTIONARY.md) · [Notas das fontes](docs/API_NOTES.md) · [Apresentação](docs/APRESENTACAO.md) · [Roteiro da demo](docs/DEMO_SCRIPT.md) · [Checklist de requisitos](docs/CHECKLIST_REQUISITOS.md) · [Revisão jurídica](docs/REVISAR_JURIDICO.md)

## Licença

**Licença proprietária. Todos os direitos reservados à Guaxim.** O WaitOrBuy é uma obra da **Guaxim**, com os direitos exercidos integralmente por **Henrique Molinari** e **João Augusto de Freitas**. Todos os direitos sobre o código, o design, o nome, a ideia e o conceito do projeto são nossos e **ninguém pode copiar ou plagiar**. Não é software livre nem de código aberto.

| Você **pode** | Você **não pode** |
|---|---|
| Usar o site <https://waitorbuy.guaxim.com> como usuário final | Copiar, plagiar ou reaproveitar o código, a ideia, o conceito, a marca ou a identidade visual para criar produto igual ou semelhante |
| Ler o código para conhecer ou avaliar | Modificar, criar obras derivadas ou redistribuir |
| Citar o projeto, com a autoria dos autores | Hospedar uma cópia ou oferecê-lo como serviço |
| Reportar vulnerabilidades de boa-fé ([SECURITY.md](SECURITY.md)) | Fazer scraping em massa, treinar modelos de IA com o conteúdo ou fazer engenharia reversa |

**Sanções:** o uso indevido sujeita o infrator a ação de abstenção com multa e indenização por perdas e danos (Leis nº 9.609/1998 e nº 9.610/1998), além de responsabilização penal (art. 12 da Lei nº 9.609/1998: detenção de 6 meses a 2 anos ou multa, e reclusão de 1 a 4 anos e multa se a cópia for para fins de comércio; art. 184 do Código Penal).

O texto completo, com titularidade, usos proibidos, componentes de terceiros, foro e aviso em inglês, está no arquivo [LICENSE](LICENSE).

## Segurança

Veja a [Política de segurança](SECURITY.md).

### Como reportar uma vulnerabilidade

Não abra uma issue pública. Use a aba **Security** do repositório e clique em **Report a vulnerability** para enviar um relatório privado, com a descrição, os passos para reproduzir e o impacto. A meta é responder em até 5 dias úteis. Detalhes em [SECURITY.md](SECURITY.md).

## Pendências

- Passos manuais: chave gratuita da RAWG no `.env`; credenciais Firebase reais apenas para push FCM (não verificado).
- Revisão jurídica das fontes: [docs/REVISAR_JURIDICO.md](docs/REVISAR_JURIDICO.md).
