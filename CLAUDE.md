# Calendário 2027 para colorir — guia para agentes

Landing page de venda do calendário 2027 ilustrado da artista @brubregas (Bru Bregas Arts, Lisboa). Vende duas versões através de **Stripe Payment Links**. Não tem backend.

## Arquitetura
- Um único ficheiro, `index.html`, sem build nem dependências. CSS, JS e imagens (em base64) estão embutidos nele. O ficheiro tem cerca de 700 KB: **não o leia inteiro**. Procure com `grep -n -F` e leia só as linhas de que precisa.
- Publicado pelo GitHub Pages a partir da `main`, na raiz, com HTTPS obrigatório: https://brubregas.github.io/calendario-2027/. Cada merge na `main` vai para produção em cerca de 1 minuto.
- Bilingue PT/EN. O PT está no HTML (`data-t="chave"`). O EN está no objeto de traduções dentro do `<script>`, com as mesmas chaves. Blocos longos (termos, privacidade) usam `data-lang="pt"` e `data-lang="en"`. **Qualquer mudança de texto tem de ser feita nas duas línguas.**
- Os links de pagamento estão em `STRIPE_LINKS`, no início do `<script>`. Se um link estiver vazio, o botão mostra o aviso `noLink`.

## Regras de negócio atuais
| | Impresso | Digital (PDF) |
|---|---|---|
| Preço | 26,90 € | 12 € |
| Envio | fixo de 4 €, só para PT e os 27 países da UE | — |
| Entrega | em até 7 dias úteis, a partir de 15/12/2026 | link do Proton Drive com senha na página de confirmação do Stripe, e também por email em até 2 h |
| Payment Link | `plink_1UgSIdHlx6fsePRQcHsfa83K` (`buy.stripe.com/28E00j…`) | `plink_1UgSu9Hlx6fsePRQMu3fveZy` (`buy.stripe.com/4gM00j…`) |

- O Brasil e o resto do mundo compram **só o digital**. Não volte a pôr "envio para o Brasil": isso já foi revertido por engano uma vez (commit `4f7c825`).
- Os chips de pagamento do site têm de corresponder ao que está ativo na conta: Cartão, MB WAY, Pix e Apple Pay. O Google Pay **não** está disponível.
- O preço, os países e o envio têm de estar iguais **no site e no Stripe**. Se mudar um, mude o outro.

## Stripe
- Conta live: `acct_1UgRwWHlx6fsePRQ`. Existe também um sandbox com dados antigos, que não refletem a produção.
- Há um MCP do Stripe disponível (`claude mcp add --scope user --transport http stripe https://mcp.stripe.com`). Use `list_available_accounts_or_orgs` para confirmar se está em live ou em teste.
- **Escritas em live** (editar links, preços, reembolsos) só com pedido explícito do utilizador. Leia o estado antes de alterar.
- A senha e o link do PDF ficam **só** na mensagem de confirmação do Payment Link do digital. Nunca os ponha no repositório.
- Reembolsos: pelo painel (Payments → Refund) ou pela API (`PostRefunds` com o `payment_intent`). A taxa do Stripe não é devolvida.

## Estatísticas (PostHog)
- Projeto PostHog na região EU (eu.posthog.com), id `373853`. A chave `phc_…` está no snippet do `<head>`. É **pública por natureza** (só envia eventos), por isso pode estar no repositório. Nunca ponha aqui uma `phx_…` (personal API key).
- **Sem cookies e sem banner:** `cookieless_mode: "always"`, IP descartado, session replay e surveys desligados. Não guarde nada no dispositivo do visitante além da preferência de língua (`cal-lang`) e do opt-out (`cal-analytics-off`). Se mudar isto, a política de privacidade (PT e EN) tem de mudar também, e pode passar a ser preciso um banner de consentimento.
- O PostHog não carrega em `file://`, em `localhost`, com "Do Not Track" ligado, nem se o visitante clicou em "Não quero ser medido" (botão `[data-analytics-toggle]` na política de privacidade).
- Use sempre `track(evento, props)`. Este helper não faz nada quando as estatísticas estão desligadas e nunca quebra o site.
- Eventos personalizados:
  - `buy_clicked` (product, price_eur, checkout_ref, source_section)
  - `cta_clicked` (hero_print / hero_digital / locked_tile)
  - `section_viewed`
  - `carousel_navigated`
  - `faq_opened`
  - `language_changed`
  - `legal_opened`
  - `checkout_returned` (voltou do Stripe com "voltar")
  - A super-propriedade `lang` acompanha todos os eventos. Pageview, pageleave (tempo e scroll) e autocapture são automáticos.
- Em cada clique de compra, o site gera um `checkout_ref` aleatório e envia-o ao Stripe como `client_reference_id`. Isso permite cruzar cliques com vendas quando a fonte Stripe for ligada no PostHog (ainda não está). Quem estiver em EN recebe também `locale=en` no checkout.
- Em testes headless, o PostHog descarta os eventos por detetar um bot. Para testar, injete `opt_out_useragent_filter: true` só no teste, nunca no site.

## Segurança
- O repositório é público e o site é estático: **tudo o que estiver aqui é visível para qualquer pessoa**. Os Payment Links são públicos por natureza.
- Nunca faça commit de chaves (`sk_`, `rk_`, `whsec_`), senhas, `.env` ou dados de clientes. Este projeto não precisa de chaves de API. Se um dia for preciso backend (por exemplo, entrega automática do PDF por webhook), ele tem de ficar fora do GitHub Pages, com as chaves em variáveis de ambiente desse serviço.
- O risco real está nas contas (Stripe, GitHub, email): alguém que entre numa delas pode trocar os links. Mantenha a 2FA ativa.

## Fluxo de trabalho
- A `main` é produção. Trabalhe num branch e abra um PR. A conta `vlsouza` não tem permissão de push no repositório da artista: use o fork `vlsouza/calendario-2027` e abra o PR contra `brubregas/calendario-2027`.
- Commits e textos do site em **português europeu/brasileiro**, como no resto do site. Termos de venda e privacidade são texto legal (PT, consumidor UE): não os altere sem pedido.
- Para testar localmente, abra `index.html` no navegador. Depois do merge, clique nos dois botões, em PT e em EN, e confirme o checkout.

## Pendências conhecidas (fora do código)
- **Teste em produção em curso (até 06/12/2026):** os dois Payment Links têm `allow_promotion_codes: true` e existem códigos de teste com `metadata.purpose = teste-producao` (cupões `StSeklqC` e `zXANmmWi`). Depois dos testes: desativar os códigos, apagar os cupões e voltar a pôr `allow_promotion_codes: false`.
- A verificação de identidade da artista está "unverified" no Stripe. É preciso reenviar o documento.
- Ativar no painel do Stripe as notificações de venda e os recibos para o comprador.
- As faturas têm de ser emitidas em software certificado pela AT, porque o recibo do Stripe não serve como fatura.
