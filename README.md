# Site da 2ª Igreja Batista de Areias

Site institucional da 2IBA, igreja em Areias, Recife.

**No ar:** https://2ibaweb.vercel.app

## Funcionalidades

- Agenda, boletim, ministérios, missões e contribuições
- Transmissão mais recente, buscada na API do YouTube
- Galeria de fotos a partir do Google Drive
- Páginas de pedido de oração e de visita

## Tecnologias

Next.js (App Router), React, TypeScript, Tailwind CSS e Supabase. Publicado na Vercel.

## Como rodar

```bash
npm install
npm run dev
```

Crie um arquivo `.env.local` com:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
YOUTUBE_API_KEY=
```

## Estrutura

```
src/app/         páginas e rotas de API
src/components/  componentes de layout, página inicial e interface
src/data/        conteúdo editável em JSON (agenda, boletim, ministérios)
src/lib/         cliente do Supabase e utilitários
```
