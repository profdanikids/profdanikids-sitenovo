# Site profdanikids.com — contexto para o Claude

## Quem é o cliente
- Daniel Felipe (Prof. Dani), marca **Daniel Felipe Personal Kids** (@profdani_kids), Florianópolis/SC.
- Educação física infantil: Personal Kids (funcional individual e natação individual, a natação acontece na piscina da residência da família), aulas coletivas em condomínios e escolas, recreação em eventos (clássica e personalizada) e mentoria para profissionais.
- Atende Florianópolis, São José, Palhoça e Biguaçu. Crianças a partir de 2 anos. Aula experimental gratuita. Aulas de 1 a 2x por semana, 40 a 50 min. Responde no WhatsApp em até 12 horas.
- Quem atende é a equipe: escrever "a equipe do Prof. Dani", não "o Prof. Dani vai até sua casa".

## Como trabalhar com ele
- Responder sempre em português do Brasil, linguagem simples (ele não é técnico).
- **Nunca usar travessão (—) em nenhum texto do site.**
- Fazer só o que ele pediu; em tarefa grande, mostrar o plano em poucos passos.
- Conferir o resultado antes de dizer que terminou e dizer o que não conferiu.
- Perguntar uma coisa por vez.
- **Parar e pedir confirmação antes de publicar, enviar ou apagar algo.**

## Estrutura técnica
- Repositório: `profdanikids/profdanikids-sitenovo` (público), branch `main`.
- Hospedagem: Vercel, projeto `profdanikids-sitenovo`. Todo push na `main` publica sozinho.
- Domínio: `www.profdanikids.com` (o domínio sem www redireciona para o www).
- Site estático: `index.html` único com CSS e JS embutidos; fotos na raiz, referenciadas como `./arquivo.jpeg`.
- Outras páginas na mesma conta: `/festa` (inscrição Festa da Família), `/guia`, `/inscricao`, `/equipe`, `/evento`, `/experimental`. Não mexer nelas sem pedido.
- Arquivos de SEO: `robots.txt`, `sitemap.xml`, `404.html`, `privacidade.html`, `og-image.jpg` (prévia de compartilhamento, aprovada pelo Daniel).
- `vercel.json` tem cabeçalhos de segurança (X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy). CSP ficou de fora de propósito.

## O que já está pronto no index.html
- Title: "Educação Física e Recreação Infantil | Florianópolis e Região", meta description, canonical, Open Graph.
- Schema JSON-LD: LocalBusiness (sem endereço de rua, só cidades atendidas) e FAQPage.
- Seção FAQ (`#duvidas`) com 10 perguntas aprovadas pelo Daniel.
- Selos "Respondemos em até 12 horas" no topo, no passo 1, na faixa laranja e no contato.
- Alts descritivos em todas as fotos da galeria.
- Botões de WhatsApp com mensagem automática conforme a origem: atributo `data-wpp` (aula, evento, coletiva, individual, geral) + funções `detectarOrigem()`, `getOrigem()`, `montarMensagem()`, `aplicarLinks()`. Reconhece `utm_source=ig`, `fbclid` (Instagram) e `gclid` (Google); guarda a origem em sessionStorage e limpa a URL após 3s.
- Popup de boas-vindas `#popupBV` (aparece 1x por sessão, flag `popupVisto`).
- Botão da mentoria leva ao formulário https://form.respondi.app/rosxNUSc
- Rastreio de cliques pronto (eventos `clique_whatsapp`, `clique_mentoria`, `clique_instagram`, com tipo e origem), desligado até preencher `window.GA_ID`.

## Pendências
1. **Google Analytics 4:** falta o Daniel mandar o ID `G-XXXXXXX`. Colocar em `window.GA_ID = ''` no `<head>`.
2. **Google Search Console:** falta o código `google-site-verification=...`. Verificar por DNS (domínio na Vercel) e enviar o `sitemap.xml`.
3. **Velocidade no celular:** teste local deu Desempenho 81 / Acessibilidade 93 / Boas práticas 96 / SEO 100. LCP de 4,8s por causa das 12 fotos grandes do fundo do topo (`hero-bg-photo`). Plano: gerar versões leves (~400px) só para o fundo, sem mudar o visual. Economia estimada de ~2 MB. Aguardando o OK dele.
4. **Perfil da Empresa no Google:** o Daniel estava criando; categoria principal pensada: Personal trainer.
