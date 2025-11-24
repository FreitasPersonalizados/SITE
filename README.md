# Freitas - Template (Vercel + Firebase)

Template vazio para você adicionar produtos depois. Layout com cores da sua marca e placeholder para logo.

## O que tem aqui
- Vite + React base
- Tailwind placeholder (configure se desejar)
- Firebase dependency já listada (use .env to configure)
- `/public/logo-placeholder.png` — coloque sua logo com o mesmo nome para substituir
- README com deploy para Vercel

## Como usar localmente

1. Instale dependências:
```bash
npm install
```

2. Copie o arquivo de ambiente:
```bash
cp .env.example .env
# preencha as chaves do Firebase
```

3. Rode em dev:
```bash
npm run dev
```

## Deploy na Vercel

1. Suba este repositório para o GitHub.
2. No Vercel, crie um novo projeto e conecte o repositório.
3. Na seção Environment Variables do projeto Vercel, adicione as variáveis que estão em `.env.example`.
4. Build command: `npm run build`
5. Output directory: `dist`

## Substituir o logo

- Coloque sua imagem em `/public/logo.png` (ou mantenha o placeholder).
- O layout já referencia `/logo.png` no cabeçalho.

## Observações

- O template é propositalmente minimalista para facilitar personalização.
- Se quiser, eu já configuro o Firebase Firestore/Storage e crio páginas de produtos/Painel Admin — peça que eu implemente.
