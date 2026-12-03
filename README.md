# Precificação MONTBAGS

Calculadora de precificação de bolsas de crochê para as artesãs do treinamento MONTBAGS.

**App:** [index.html](index.html) — arquivo único, sem instalação, sem servidor. Funciona offline depois de aberto.

## O que ela calcula

| Entra | Sai |
|---|---|
| Fios (preço e peso do novelo, gramas usados) | Preço de venda sugerido |
| Aviamentos, embalagem e frete rateado | Custo total (preço mínimo) |
| Horas trabalhadas (cronômetro embutido) | Lucro em R$ e em % |
| Custos fixos do mês ÷ peças por mês | Ganho real por hora |
| Margem de lucro | Preço para revendedora |
| Taxa da venda (Pix, cartão, Shopee, Mercado Livre) | Quanto a comissão consome |

A taxa da venda entra por **markup divisor** — o preço sobe o suficiente para a comissão não sair do lucro da artesã.

## Abas

- **Calcular** — a precificação da peça, com cronômetro que sobrevive ao fechar o app
- **Leads** — funil de contato em 4 etapas (Contato 1 → 2 → 3 → Vendeu), com cartões
  arrastáveis, mensagem pronta por etapa e link direto para WhatsApp ou Direct
- **Clientes** — nome, WhatsApp e data da última compra, com alerta de quem passou de 90 dias
- **Negócio** — custos fixos mensais, valor da hora e backups em CSV

### Funil de leads

Cada lead guarda nome, origem (WhatsApp ou Instagram), contato, interesse e a etapa.
O arraste usa Pointer Events com um clone flutuante e rolagem automática perto das bordas,
porque HTML5 drag-and-drop não funciona em toque. Todo cartão também tem um botão `›`
de avançar — o caminho confiável para quem não se dá bem com arrastar.

As mensagens por etapa aceitam `{nome}`, trocado pelo primeiro nome da pessoa.
No WhatsApp o texto vai pronto na URL (`wa.me/...?text=`). O Instagram não aceita texto
pronto em link, então o app copia a mensagem para a área de transferência e abre o Direct.

## Dados

Tudo fica no `localStorage` do aparelho da artesã. Nada é enviado para servidor nenhum.
A aba **Meu negócio** exporta as clientes em CSV para backup.

## App no celular (PWA)

Instalável na tela de início, com ícone próprio, tela cheia e funcionamento offline.

- `manifest.webmanifest` — nome, ícones, cor da marca, modo `standalone`
- `sw.js` — service worker: rede primeiro para a página (garante atualização),
  cache como reserva (garante o offline)
- Ícones gerados a partir do símbolo da marca sobre `#023535`

**Ao publicar uma nova versão, suba o número em `VERSAO` dentro de `sw.js`.**
Sem isso, aparelhos que já instalaram continuam abrindo a versão antiga do cache.

## Publicação

Hospedado no GitHub Pages a partir da branch `main`, pasta raiz.

    git add -A && git commit -m "..." && git push

O Pages reconstrói sozinho em cerca de 30 segundos.
