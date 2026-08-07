# Agenda de Vistorias — Frontend

App de agendamento (tela que o vistoriador e o administrador usam). Já está
configurado para falar com o backend publicado em:

```
https://agenda-vistorias-798s.onrender.com
```

## Rodar localmente (opcional, para testar antes de publicar)

```bash
npm install
npm run dev
```

## Publicar de verdade (Vercel)

1. Suba esta pasta inteira para um novo repositório no GitHub (mesmo processo
   que você já fez com o backend: criar repositório → "uploading an existing
   file" → arrastar todos os arquivos e pastas → Commit).
2. Acesse vercel.com e faça login com sua conta do GitHub.
3. Clique em "Add New..." → "Project".
4. Selecione o repositório que você acabou de criar.
5. A Vercel detecta sozinha que é um projeto Vite (framework preset
   "Vite"). Não precisa mudar nada — Build Command já vem como
   `vite build` / `npm run build` e Output Directory como `dist`.
6. Clique em "Deploy". Em 1-2 minutos você recebe uma URL pública, tipo
   `https://agenda-vistorias.vercel.app` — esse é o site que você vai
   compartilhar com os vistoriadores.

Se um dia precisar apontar para outro backend, edite a constante
`API_BASE_URL` no topo do arquivo `src/App.jsx` e suba a alteração no
GitHub — a Vercel republica sozinha a cada commit.
