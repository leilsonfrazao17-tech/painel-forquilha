# Painel de Vendas — Loja 198 Forquilha (Eletro Mateus)

Página estática, somente para visualização, do painel de vendas da Loja 198 — Forquilha.
Sem login, sem cadastro e sem edição. O acesso é apenas por link enviado pelo gerente;
a página não é divulgada em buscadores.

## Dados

Dados de dezembro de 2026, carregados da planilha "VENDAS MÊS DEZEMBRO":

- Meta da loja: R$ 1.250.000,00
- Meta por consultor: R$ 250.000,00
- Meta de serviços (GA): R$ 20.000,00 por consultor / R$ 100.000,00 da loja
- Total da loja: R$ 289.782,64 (Faturamento GM R$ 74.823,70 + Delivery R$ 214.958,94)
- Serviços: R$ 13.300,04 — 4,59% (dados CredNosso até 09/12/2026)

% de Serviços = Serviços ÷ (Faturamento GM + Delivery) × 100.

Regra de cor do % de serviços: abaixo de 6% vermelho, acima de 6% até 7% amarelo,
acima de 7% verde.

Ranking de dezembro por total vendido: 1º Robegilson, 2º Mayra, 3º Laiane, 4º Jaime,
5º Elisiane.

## Base de dados (Supabase)

A base de dados viva do painel é o projeto Supabase **painel-forquilha**:

https://xippgeqfqullwrrzavmb.supabase.co

Tabelas: `consultants`, `goals`, `daily_sales` (mesma data + consultor substitui
o lançamento anterior, sem duplicar) e `audit_log`. Nenhuma chave de API ou segredo
é guardada neste repositório.

## Visual

Layout redesenhado em dezembro de 2026, mantendo todos os dados e regras: cabeçalho
em azul-marinho com destaque vermelho da marca, cartões de resumo da loja com
barras de progresso da meta, ranking com destaque para o 1º lugar, cartões
individuais por consultor e tabela completa. Responsivo para celular e computador,
sem dependências externas (sem fontes ou scripts de fora).

## Instalar como aplicativo (PWA)

O painel é um aplicativo instalável, sem loja de aplicativos. O link continua
o mesmo: https://painel-forquilha.vercel.app/

**No iPhone (Safari):** abra o link no Safari, toque em Compartilhar e depois
em **Adicionar à Tela de Início**. O ícone "Painel Forquilha" aparece na tela
inicial e abre em tela cheia, como um aplicativo.

**No Android (Chrome):** abra o link no Chrome, toque no menu (⋮) e depois em
**Instalar aplicativo** (ou **Adicionar à tela inicial**). O ícone
"Painel Forquilha" aparece na tela inicial e abre em tela cheia.

O aplicativo funciona mesmo sem internet depois da primeira abertura, graças
ao service worker (`sw.js`), que guarda o painel em cache e baixa a versão
mais nova sempre que o site é atualizado. Os arquivos do aplicativo são
`manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` e
`apple-touch-icon.png`.

## Deploy na Vercel

Importe este repositório na Vercel como site estático. O `index.html` está na raiz;
não há etapa de build.
