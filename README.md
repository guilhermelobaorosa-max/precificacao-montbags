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
- **Leads** — funil de contato em 5 etapas (Contato 1 → 2 → 3 → Base de contatos → Vendeu),
  com cartões arrastáveis, mensagem pronta por etapa e link direto para WhatsApp ou Direct
- **Clientes** — nome, WhatsApp e data da última compra, com alerta de quem passou de 90 dias
- **Negócio** — custos fixos mensais, valor da hora e backups em CSV

### Funil de leads

Cada lead guarda nome, origem (WhatsApp ou Instagram), contato, interesse e a etapa.

A **Base de contatos** (etapa 3) é o destino de quem passou pelos três contatos e não
comprou: a pessoa fica guardada ali para as ofertas futuras, e depois de 30 dias parada
o cartão ganha o selo "pronto para oferta". Quem fecha a venda segue para **Vendeu**
(etapa 4) e de lá pode virar cliente.

O índice da etapa fica salvo em cada lead, então inserir uma etapa no meio exige migrar
os dados de quem já usa o app: `migrarFunil()` roda uma vez (controlada por `mb_funil_v`)
e empurra quem estava em "Vendeu" da etapa 3 para a 4, levando também a mensagem dela.

O arraste usa Pointer Events com um clone flutuante e rolagem automática perto das bordas,
porque HTML5 drag-and-drop não funciona em toque. Todo cartão também tem um botão `›`
de avançar — o caminho confiável para quem não se dá bem com arrastar.

As mensagens por etapa aceitam `{nome}`, trocado pelo primeiro nome da pessoa.
No WhatsApp o texto vai pronto na URL (`wa.me/...?text=`). O Instagram não aceita texto
pronto em link, então o app copia a mensagem para a área de transferência e abre o Direct.

## Aparência

O app é **sempre escuro**, não importa o tema do celular — o verde profundo com o
dourado é a identidade MONTBAGS e separa melhor os cartões do fundo. Antes ele seguia
o `prefers-color-scheme` do aparelho, então cada aluna via uma coisa diferente.

A paleta clara continua no arquivo, em `:root[data-theme="light"]`: para voltar a ela
basta pôr `data-theme="light"` no `<html>`. Quem mexer nos tokens precisa conferir o
contraste nos dois — o `--ink-3` e o `✓` da etapa "Vendeu" já falharam nessa troca.

## Dados

Tudo fica no `localStorage` do aparelho da artesã. Nada é enviado para servidor nenhum.
A aba **Negócio** exporta as clientes e os leads em CSV para backup.

Datas são gravadas no fuso do aparelho (`hojeISO()`), não em UTC — com `toISOString()`
cru, depois das 21h no Brasil o app gravava a data de amanhã e o selo dos cartões
aparecia como "há -1 dias".

## App no celular (PWA)

Instalável na tela de início, com ícone próprio, tela cheia e funcionamento offline.

- `manifest.webmanifest` — nome, ícones, cor da marca, modo `standalone`
- `sw.js` — service worker: rede primeiro para a página (garante atualização),
  cache como reserva (garante o offline)
- Ícones gerados a partir do símbolo da marca sobre `#023535`

**Ao publicar uma nova versão, suba o número em `VERSAO` dentro de `sw.js`.**
Sem isso, aparelhos que já instalaram continuam abrindo a versão antiga do cache.

### Como a atualização chega no celular da aluna

Ela só abre o app, com internet. O service worker busca a página na rede, troca o
cache e apaga o antigo; os dados em `localStorage` não são tocados. Não precisa
desinstalar nem reinstalar — só é preciso reinstalar se os ícones ou o manifesto
mudarem.

As três buscas envolvidas **têm de furar o cache HTTP do navegador**, porque o
GitHub Pages manda `Cache-Control: max-age=600`: o `fetch` do `navigate`, o do
`install` e a verificação do próprio `sw.js` (`updateViaCache:'none'`). Sem isso,
por até 10 minutos depois de publicar a aluna abria o app e recebia a versão
anterior — e o service worker gravava essa página velha dentro do cache novo,
onde ela ficaria até a busca seguinte dar certo. Já aconteceu de verdade aqui.

## Publicação

Hospedado no GitHub Pages a partir da branch `main`, pasta raiz.

    git add -A && git commit -m "..." && git push

O Pages reconstrói sozinho em cerca de 30 segundos.
