# Vitrine 3D

Visualizador de produtos em 3D no navegador. Gire, aproxime, troque a cor e o acabamento de cada peça e envie o seu próprio modelo em **STL**, **GLB** ou **glTF**.

## Funcionalidades

- Rotação, zoom e giro automático (OrbitControls)
- Troca de cor por peça: 10 cores prontas + seletor livre
- Acabamentos: original, fosco, acetinado, brilhante e metálico
- Clique numa peça do modelo para selecioná-la
- Upload por botão ou arrastando o arquivo para o visualizador
  - **GLB/glTF:** cada material do arquivo vira uma peça editável
  - **glTF separado:** envie o `.gltf` junto com o `.bin` e as texturas
  - **STL:** uma peça única, com botão para girar 90° (arquivos Z-up)
- Mostra triângulos, número de peças e medidas em mm
- Tema claro e escuro (segue o sistema)

## Tecnologias

- HTML, CSS e JavaScript puros, sem etapa de build
- [Three.js](https://threejs.org) r149 via CDN (jsDelivr), com `OrbitControls`, `STLLoader`, `GLTFLoader` e `RoomEnvironment`
- Fontes Plus Jakarta Sans e JetBrains Mono (Google Fonts)
- Hospedagem estática no Cloudflare Workers

## Estrutura

```
vitrine-3d/
├── public/
│   └── index.html      # aplicação completa
├── wrangler.jsonc      # configuração do Cloudflare Workers
├── package.json
└── README.md
```

## Rodar localmente

Qualquer servidor estático serve:

```bash
npx serve public
```

Ou com o ambiente do Cloudflare:

```bash
npm install
npm run dev
```

## Publicar no GitHub

```bash
git init
git add .
git commit -m "Vitrine 3D: primeira versão"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/vitrine-3d.git
git push -u origin main
```

## Publicar no Cloudflare

### Opção 1: pelo terminal

```bash
npm install
npx wrangler login
npm run deploy
```

O site fica em `https://vitrine-3d.SEU-SUBDOMINIO.workers.dev`.

### Opção 2: deploy automático a partir do GitHub

1. No painel do Cloudflare, vá em **Workers & Pages → Create → Import a repository**.
2. Escolha o repositório `vitrine-3d`.
3. Deixe o comando de deploy como `npx wrangler deploy` (sem comando de build).
4. A cada `git push` na `main`, o site é publicado de novo.

## Limitações conhecidas

- GLB com compressão Draco ainda não é lido.
- Variantes de material (`KHR_materials_variants`) ainda não aparecem como opções.
- O STL não guarda cores nem peças, então vira uma peça só.

## Próximos passos

- [ ] Suporte a Draco e Meshopt
- [ ] Variantes de material do glTF
- [ ] Captura de imagem do modelo configurado
- [ ] Migrar para React + React Three Fiber
