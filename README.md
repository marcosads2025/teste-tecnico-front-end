# Painel de Gestão de Eventos

Projeto desenvolvido como teste técnico: um dashboard para acompanhar eventos, ver detalhes e controlar o check-in dos participantes.

## O que faz

- Lista de eventos com busca e detalhes
- Check-in de participantes direto na tabela
- Dashboard com check-ins, erros e taxa de entrada recalculados a cada interação

## Regras de check-in

- **Evento encerrado** (`closed`): bloqueia qualquer check-in
- **Participante normal**: entra uma única vez; nova tentativa mostra erro informando que o check-in já foi feito
- **Participante VIP**: pode fazer check-in e check-out várias vezes, com status alternando entre dentro (`inside`) e fora (`outside`)

## Tecnologias

- Next.js (App Router), React 19 e TypeScript
- Tailwind CSS e Recharts (gráficos)
- JSON Server como API simulada (`db.json`)

## Como rodar

Pré-requisito: Node.js instalado. É preciso rodar o front-end e a API ao mesmo tempo, em dois terminais:

```bash
npm install
```

Terminal 1 — API simulada (em `http://localhost:3001`):

```bash
npm run api
```

Terminal 2 — front-end (em `http://localhost:3000`):

```bash
npm run dev
```

## Estrutura

```
.
├── app/            # Páginas (App Router)
├── services/api.ts # Chamadas HTTP à API
├── types/          # Tipagens
└── db.json         # Dados da API simulada
```
