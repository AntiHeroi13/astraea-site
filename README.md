# Astraea — site (v1, gratuito)

Primeira versão do site da Astraea, montada em 24/12/2026. Arquivos estáticos,
sem custo, prontos para hospedagem gratuita. **Ainda não publicado** — a publicação
é decisão do Anti.

A ideia é a "engrenagem": conteúdo (Instagram/TikTok) traz gente → vitrine de
achadinhos vende com link oficial de afiliado → página Astraea Tech transforma
visita em cliente de automação. Anúncio (AdSense) entra depois, quando houver
tráfego e aprovação da rede; o espaço já está reservado na página.

## Arquivos

- `index.html` — página única (CSS e JS embutidos, responsiva, mobile-first)
- `assets/emblema.png` — emblema estrela dourada + tentáculos
- `preview.jpg` — prévia ilustrativa do visual (não é captura do navegador)

## O que tem na página

1. **Achadinhos (afiliado)** — cards com aviso "Publicidade — links de afiliado".
   - Tênis Kappa Pulse Rx: R$ 119,99 (22/12/2026), link oficial ativo.
   - Cicaplast Baume B5+: R$ 73,81 no Pix (23/12/2026), botão "em breve" (sem link ainda).
   - Creatina, meias Puma e balança: preços de referência de 17/12/2026, "em breve".
   - Shopee: seção "em análise", sem link.
   - Preços têm data e aviso de que podem mudar. **Reconferir preço e gerar link
     oficial na Central antes de ativar cada card.**
2. **Espaço publicitário** — placeholder discreto, sem código de anúncio.
3. **Astraea Tech** — serviços (automação Python, bots/APIs, planilhas, segurança),
   portfólio honesto de projetos próprios e botão de contato **placeholder**
   (editar o `href` marcado com `data-placeholder="contato"` no `index.html`
   pelo canal real aprovado; não expor e-mail pessoal/telefone sem decisão do dono).

## Como publicar de graça (escolher uma opção)

Nenhuma opção abaixo exige cartão. Todas dão um endereço gratuito no começo;
domínio próprio (ex.: `.com.br`) é opcional e só vale comprar depois da
primeira receita.

### Opção A — Netlify Drop (mais rápido, sem conta de código)
1. Acessar `app.netlify.com/drop` e criar conta gratuita (pode ser com o Gmail da marca).
2. Arrastar a pasta `astraea-site` inteira para a página.
3. O site sobe na hora com endereço tipo `nome-aleatorio.netlify.app`.
4. Em "Site settings → Change site name", trocar para algo como `astraea-achadinhos`.
5. Para atualizar depois: arrastar a pasta de novo (ou conectar um repositório).

### Opção B — GitHub Pages (usa o GitHub que já existe)
1. Criar um repositório público novo, ex.: `astraea-site` (não mexer nos repos atuais).
2. Subir `index.html` e a pasta `assets/` para a raiz do repositório.
3. No repositório: Settings → Pages → Source: branch `main`, pasta `/ (root)` → Save.
4. Endereço fica `AntiHeroi13.github.io/astraea-site`.
   - Atenção: push só com aviso prévio ao Anti, pela regra combinada do GitHub.

### Opção C — Cloudflare Pages ou Vercel
1. Criar conta gratuita, "Create project" → upload direto da pasta (Cloudflare)
   ou importar repositório (Vercel).
2. Sem comando de build; pasta de saída é a raiz.
3. Endereço gratuito `*.pages.dev` ou `*.vercel.app`.

## Depois de publicar (checklist)

- [ ] Trocar o link da bio do Instagram/TikTok pelo endereço do site (com aprovação).
- [ ] Editar o botão de contato da Astraea Tech para o canal real aprovado.
- [ ] Reconferir preços e ativar os cards "em breve" com link oficial gerado na Central.
- [ ] Quando a Shopee aprovar, adicionar os produtos com link oficial.
- [ ] Só pensar em AdSense/domínio próprio depois de tráfego real e primeira receita.

## Limites honestos

- Site sem visita não ganha nada: quem traz gente é a série/posts. A vitrine só
  converte quem já chegou.
- Comissão de afiliado depende de validação de identidade e regras de cada
  programa; nada aqui promete venda ou ganho.
- Esta v1 é uma página só, sem painel: atualizar produto/preço é editar o
  `index.html` e republicar a pasta.
