# Snapsyte — Como a app se deve comportar

> **Para quem testa (QA).** Este é o documento canónico do *que a app é suposto fazer*. Se a build que estás a testar não bate com o que está aqui descrito, isso é um bug — abre um issue.
>
> **Última actualização:** 2026-06-02. Onde testar: produção em `https://www.snapsyte.app` e o menu de exemplo público em `https://www.snapsyte.app/m/demo`. O dashboard e o onboarding exigem uma conta de teste (pedida a quem mantém este repo).
>
> Quem mantém este ficheiro actualiza-o sempre que o comportamento muda. Se algo no ecrã contradiz este documento, **confia no documento** e reporta. Inclui sempre o ecrã, os passos e o que viste vs. o que esperavas.

---

## Índice

1. [O que é a app](#1-o-que-é-a-app)
2. [Conceitos centrais](#2-conceitos-centrais)
3. [Regras de validação e mensagens de erro](#3-regras-de-validação-e-mensagens-de-erro)
4. [Workflows](#4-workflows)
5. [Ecrãs](#5-ecrãs)
6. [Números e listas — como os valores se comportam](#6-números-e-listas--como-os-valores-se-comportam)
7. [Coisas que nunca deviam acontecer (tenta-as à mesma)](#7-coisas-que-nunca-deviam-acontecer-tenta-as-à-mesma)
8. [Fora de âmbito — por favor não reportes isto como bug](#8-fora-de-âmbito--por-favor-não-reportes-isto-como-bug)
9. [Glossário (EN / pt-PT / pt-BR / ES)](#9-glossário-en--pt-pt--pt-br--es)

---

## 1. O que é a app

O Snapsyte transforma o perfil de Instagram (ou um PDF/fotos) de um pequeno negócio — sobretudo restaurantes, cafés, tascas, pizzarias e bares em Portugal — num **menu digital cinemático que também funciona como site no Google**. O dono gere tudo por conversa: fala com o **Snap** (um assistente) pelo WhatsApp ou pelo chat do painel, sem precisar de saber de tecnologia.

Factos-chave:

- **Um negócio = uma conta.** Cada conta é um restaurante/negócio. Não há vários utilizadores por conta nem partilha de equipa.
- **A língua do produto é o português de Portugal (pt-PT).** Todo o painel, onboarding, emails e mensagens do Snap são em pt-PT, em tom caloroso e sem jargão.
- **O menu público suporta 3 idiomas:** Português, English, Español. O Português é sempre a base e o que aparece quando falta tradução. O cliente final escolhe o idioma no próprio menu.
- **A moeda é o Euro (€).** Os preços aparecem no formato português — `11,00 €`.
- **Entra-se sem password:** por **Instagram** (caminho principal) ou por **link mágico de email**. A sessão dura cerca de um ano.
- **Onde o público vê o menu:** num endereço próprio do tipo `snapsyte.app/oteurestaurante` (o menu) — rápido de abrir e pensado para aparecer no Google.

---

## 2. Conceitos centrais

### 2.1 O negócio (a conta)

Cada conta tem: **nome do negócio**, **tipo** (Restaurante, Café/Pastelaria, Beleza/Estética, Loja/Comércio, Serviços, Outro), **localização** (preenchida a partir do código postal), **telemóvel de WhatsApp** (é por aqui que o dono fala com o Snap e os clientes fazem reservas), **cor principal** e **template** (visual), **idiomas do menu**, e um **anúncio** opcional (banner temporário).

A conta pode ser **criada** (no onboarding), **editada** (no painel ou pelo Snap) e **apagada** ("Recomeçar do zero"). Apagar é definitivo — não há recuperação.

### 2.2 Menu, categorias e pratos

- **Categoria** — uma secção do menu (ex.: Entradas, Pratos, Bebidas). Tem nome (obrigatório), descrição opcional, ordem, e pode ser **ocultada**. Apagar uma categoria **não apaga os pratos** — esses passam a "Sem categoria".
- **Prato (item)** — o que se come/bebe. Tem **título**, **preço** (opcional), **descrição/ingredientes**, **foto ou vídeo**, **alérgenos** e **dietas**. Pode ser marcado como **Destaque** (aparece em primeiro plano) e **Oculto** (desaparece do menu público mas fica guardado para o dono).
- Um prato pode vir **do Instagram**, de um **PDF** do menu, ou de um **upload manual** de foto/vídeo.
- Pratos sem foto mostram um ícone (🍽️) no lugar da imagem.

### 2.3 Idiomas e traduções

O menu público pode estar em PT, EN e/ou ES. O dono activa os idiomas que quer (o Português está sempre ligado) e pode **traduzir automaticamente** o menu para EN/ES, ou escrever as traduções à mão. Regras:

- **Falta de tradução cai sempre no Português.**
- **Mudar de idioma nunca altera os textos que o dono escreveu** — esses são dados dele, não se traduzem sozinhos.
- O Português não se "traduz" (é a base).

### 2.4 O Snap (assistente)

O Snap ajuda o dono por **linguagem natural**, no chat do painel ou no **WhatsApp**. Sabe ver o estado do negócio, criar/editar/ocultar/apagar pratos e categorias, mudar preços, mudar fotos, importar posts do Instagram, mostrar números (visitas, reservas), e — nos casos aplicáveis — preparar campanhas de publicidade. Faz as alterações simples logo, sem pedir confirmação; **só apaga se o dono pedir explicitamente**; e depois de uma alteração visível mostra o link do menu para o dono confirmar.

### 2.5 Planos

Há **30 dias grátis** em qualquer plano, sem cartão para começar.

| Plano | €/mês | Estado |
|---|---|---|
| Essencial | €69 | **À venda** |
| Pro | €99 ("Mais Popular") | Em breve |
| Premium | €199 | Em breve |

Enquanto Pro e Premium estiverem "em breve", aparecem na página de preços mas **não se podem comprar** — quem tentar vê uma mensagem a dizer que ainda está em construção. Só o Premium poderá, no futuro, lançar campanhas Google Ads pelo Snap.

### 2.6 Reserva e avaliação

- **Reserva** — no menu público, o botão "Marcar mesa" abre o **WhatsApp do restaurante** com uma mensagem já escrita no idioma activo. É uma conversa directa entre cliente e restaurante.
- **Avaliação** — o botão "Avaliar no Google" leva o cliente à ficha do restaurante no Google para deixar uma review.

### 2.7 Favoritos

No menu público, o cliente pode marcar pratos como **favoritos** (coração). Ficam guardados nesse dispositivo e aparecem numa aba própria.

---

## 3. Regras de validação e mensagens de erro

Quando algo falha na validação, o formulário **mantém-se aberto com os dados intactos** e mostra a mensagem. As strings abaixo são exactamente o que o tester deve ver (o painel é em pt-PT; o menu público mostra PT/EN/ES).

### 3.1 Onboarding (criar a conta)

| Campo | Regra | O que deve acontecer |
|---|---|---|
| Nome do negócio | mínimo 2 letras | botão "Continuar" fica inactivo |
| Tipo de negócio | obrigatório | botão "Continuar" fica inactivo |
| Código postal | formato `1234-567` | "Formato inválido. Usa "1234-567"." |
| Código postal | tem de existir | "Código postal não encontrado." |
| Telemóvel | número PT válido (ex.: 912 345 678) | ajuda: "O teu número de telemóvel português (ex: 912 345 678)." |
| Template | obrigatório | botão "🚀 Fazer o meu site" fica inactivo |

> **Nota para QA.** O onboarding **não pode ficar bloqueado** se a procura do código postal falhar ou se o Instagram não trouxer fotos. O dono deve conseguir terminar e ter um menu/site criado na mesma, mesmo que vazio.

### 3.2 Menu — categorias e pratos

| Operação | Regra | Mensagem |
|---|---|---|
| Criar categoria | nome entre 1 e 60 letras | "Dados inválidos." |
| Guardar categoria sem mudar nada | tem de haver alteração | "Nada para actualizar." |
| Criar prato | título 1–120; preço ≥ 0 | "Dados inválidos." / "Falha ao criar item." |

### 3.3 Importar e traduzir

| Operação | Regra | Mensagem |
|---|---|---|
| Carregar foto/vídeo | JPG, PNG, WEBP, HEIC, MP4, MOV ou WEBM | "Tipo de ficheiro não suportado. Usa JPG, PNG, WEBP, HEIC, MP4, MOV ou WEBM." |
| Importar PDF | só PDF, até 8 MB | "Só aceitamos PDF (application/pdf)." / "PDF demasiado grande. Limite 8 MB." |
| Importar PDF (leitura) | tem de ser um menu legível | "Não consegui ler este PDF como menu. Confirma que é um menu com texto (não só imagens)." |
| Importar do Instagram | Instagram ligado | "Instagram não está ligado. Volta a entrar com o Instagram." |
| Traduzir | idioma diferente de Português | "PT é o idioma base. Não precisa de tradução." / "A IA falhou a tradução. Tenta de novo daqui a uns segundos." |

### 3.4 Subscrever, email e formulários

| Operação | Regra | Mensagem |
|---|---|---|
| Comprar Pro/Premium ("em breve") | bloqueado | "{Plano} ainda está em construção — em breve. Por agora só o Essencial está disponível." |
| Link mágico de email | email válido | "Email inválido." / "Não consegui enviar o link. …" |
| Pedido de contacto (landing) | nome (2+) e email válidos | "Dados inválidos." / "Não consegui registar o teu pedido. Tenta de novo em segundos." |
| Candidatura de parceiro | nome (2+) e email válidos | "Dados inválidos." / "Não consegui registar a tua candidatura. Tenta de novo em segundos." |

> **Nota para QA.** As mensagens de erro são sempre em linguagem simples e calorosa, em pt-PT. Se alguma mensagem mostrar detalhe técnico cru (stack trace, código de erro de sistema, inglês inesperado) ao utilizador final, isso é um bug — reporta-o como problema de tradução/copy.

---

## 4. Workflows

### 4.1 Entrar (login)

Há dois caminhos, ambos **sem password**.

**Por Instagram:** em `/onboarding`, "Começar com o Instagram" → autorizar no Instagram → voltar à app. Se já tens conta, vais direto ao painel. Se és novo, segues para o wizard de onboarding.

**Por email:** escreves o email → "Entrar com email" → recebes um link no email → clicas. Se já tens conta, vais ao painel; se és novo, segues para o wizard.

> **Nota para QA (Instagram).**
> - Recusar permissões deve devolver-te a `/onboarding` com a mensagem "Precisámos de permissão para ir buscar as tuas fotos. Volta a tentar, por favor."
> - Fechar e reabrir a app **não** deve voltar a pedir login (a sessão é lembrada ~1 ano).

> **Nota para QA (email).** Um link expirado ou inválido deve levar-te de volta ao onboarding com aviso de sessão expirada, nunca a um ecrã partido.

### 4.2 Onboarding (wizard de 5 passos)

1. **Boas-vindas + nome.** Saudação ("Olá @{utilizador}! 👋" ou neutra se não houver @). Nome do negócio pré-preenchido a partir do Instagram.
2. **Tipo de negócio.** 6 opções; ao escolher, o template recomendado é sugerido.
3. **Localização + telemóvel.** Código postal → procura automática (mostra "Freguesia · Concelho · Distrito"). Telemóvel PT.
4. **Estilo (cor).** 4 cores: Moderno, Clássico, Minimalista, Vibrante.
5. **Template + pré-visualização.** 4 visuais com mini-preview e badge "Sugerido para ti", e uma pré-visualização real do site. Caixa: "💬 Não gostas? Sem stress. Depois é só mandares mensagem ao Snap pelo WhatsApp e ele muda o visual por ti." Botão final "🚀 Fazer o meu site".

No fim, a conta é criada e o menu/site é gerado. Se o Instagram não tiver fotos ou a procura do código postal falhar, a conta cria-se na mesma.

### 4.3 Pôr o menu no ar (3 vias)

O editor de menu começa com "🍽️ Vamos pôr o teu menu no ar" e três opções:

- **Do Instagram (30s)** — sincroniza posts e sugere nome/categoria/preço/alérgenos para cada foto; o dono confirma cada um.
- **Carregar fotos** — upload manual e preenchimento do prato.
- **PDF do menu** — carrega o PDF, a app extrai categorias e pratos, o dono revê e confirma (com opção de limpar o que já existe).

### 4.4 Gerir categorias

Criar ("+ Categoria", aparece logo, aviso "Categoria 'X' criada."), editar o nome inline, reordenar (↑/↓, com a primeira/última seta inactiva), e apagar (pergunta "Apagar esta categoria? Os pratos lá dentro ficam sem categoria.").

### 4.5 Gerir pratos

Cada prato pode ser **editado** (janela com abas por idioma — PT base + EN/ES), **destacado** (★), **ocultado** (👁 — fica esbatido e sai do menu público) e **movido** entre categorias.

### 4.6 Traduções

No painel de idiomas: activar/desactivar EN/ES (PT nunca desliga), "Traduzir para EN/ES" (aviso "{N} campos traduzidos." ou "Nada para traduzir — já estava tudo pronto.") e "Traduzir tudo". As traduções podem ser corrigidas à mão na janela do prato.

### 4.7 Visual do site (template) e actualizar

Trocar de template aplica logo o novo visual ("✓ Pronto!"). "🔄 Actualizar o meu site" volta a gerar o site. As fotos e textos mantêm-se.

### 4.8 Código QR e anúncio

- **QR** — gera-se e descarrega-se no painel; aponta para o menu/site.
- **Anúncio** — banner temporário até 200 caracteres ("Ex: 10% de desconto esta semana! Menciona o Instagram."), com Guardar/Cancelar/Remover.

### 4.9 Falar com o Snap (painel)

Chat flutuante. Sem histórico, cumprimenta: "Olá! Sou o Snap, o teu assistente. 👋…". Sugestões rápidas: "Actualizar preços", "Colocar promoção no site", "Destacar os melhores posts", "Melhorar o SEO". O Snap executa o pedido e responde.

### 4.10 Falar com o Snap (WhatsApp)

O dono escreve para o número do Snap. O Snap aceita **texto, fotos e vídeos**. Áudio ainda não — responde "Por agora ainda não consigo ouvir áudio — escreve-me em texto, foto ou vídeo. 🙂". Um número que **não pertence a nenhuma conta** recebe apenas: "Olá! Este número não está associado a nenhuma conta Snapsyte. Cria a tua conta em https://snapsyte.app" e nada mais acontece.

### 4.11 Reserva pelo menu público

No menu, "Marcar mesa" abre o WhatsApp do restaurante com uma mensagem já escrita (ex.: "Olá! Gostaria de fazer uma reserva no {negócio}.") no idioma activo.

### 4.12 Avaliar no Google

"Avaliar no Google" leva à ficha do restaurante no Google (ou a uma pesquisa pelo nome, se a ficha não estiver definida).

### 4.13 Idioma e favoritos no menu público

- **Idioma** — selector com bandeiras; a escolha fica guardada nesse dispositivo.
- **Favoritos** — coração em cada prato; ficam guardados e aparecem na aba "Favoritos".

### 4.14 Subscrever um plano

Na página de preços, escolher um plano abre o checkout (pagamento seguro). Só o **Essencial** está à venda; Pro/Premium dão a mensagem de "em construção". Quem nunca pagou tem **30 dias grátis**. Depois do pagamento, o dono volta ao painel com aviso de subscrição activada; se cancelar o checkout, vê aviso de cancelamento.

### 4.15 Apagar a conta

"Recomeçar do zero" no painel: pede para escreveres o teu `@` para confirmar, e apaga o menu, as fotos importadas e o histórico de conversas com o Snap. Definitivo.

---

## 5. Ecrãs

### 5.1 Landing (`/`)

Página de marketing. Título "Os teus Reels, um menu, um site no Google." CTAs "Experimentar 30 dias grátis" e "Ver exemplo" (`/m/demo`), com "Sem cartão de crédito · Cancelas quando quiseres". Secções: o diferencial (menu = site), integração Instagram, pedido de contacto, as duas jornadas (cliente e dono), funcionalidades, parceiros, o Snap no WhatsApp, **preços** e **FAQ** (incl. "Como funcionam os 30 dias grátis?"). Rodapé: Privacidade · Termos · Dados.

### 5.2 Onboarding

Ecrã inicial (Instagram + email) e o wizard de 5 passos com barra de progresso (§4.2).

### 5.3 Painel (editor de menu)

Ecrã principal do dono: estatísticas (nº de categorias/pratos/por categorizar), números de visitas/reservas, editor de anúncio, partilha (link + QR), painel de idiomas, barra de acções (Importar do Instagram / + Categoria / + Foto·vídeo / Importar PDF), as categorias com os pratos, a secção "Por categorizar", a zona "Recomeçar do zero", e o Snap flutuante. Estado vazio: "🍽️ Vamos pôr o teu menu no ar".

### 5.4 Menu público (`/m/{negócio}`)

Quatro abas em baixo, distinguíveis pela forma (não só pela cor):

- **Início** — avatar + nome + localização; barra com "Marcar mesa" (WhatsApp), "Avaliar no Google", Instagram e selector de idioma; carrossel de categorias.
- **Pratos** — feed vertical estilo TikTok (vídeo a ecrã inteiro), filtro por categoria, "Toca para ver detalhes".
- **Menu** — categorias com scroll horizontal de pratos (foto, nome, preço); coração de favorito.
- **Favoritos** — lista guardada; vazio: "Ainda não favoritaste nada. Toca no coração nos pratos de que gostares."

Janela do prato: foto/vídeo, título, preço, "Ingredientes", alérgenos/dietas e botão "Marcar reserva no WhatsApp".

> **Nota para QA (visual).** O visual do menu público (fontes, cores, layout) é estável e não muda sem indicação. Regressões visuais valem report; "melhorias" não pedidas, não.

### 5.5 Páginas legais

Privacidade (RGPD), Termos (inclui as regras das campanhas Snap Ads — autorização explícita por WhatsApp, sem garantia de resultados) e Eliminação de dados (como pedir a remoção via Instagram ou por email).

---

## 6. Números e listas — como os valores se comportam

> Usa esta secção para confirmar que o que aparece no ecrã está certo.

- **Preços.** Mostrados como `11,00 €` (formato português, vírgula decimal, símbolo €). Sem preço definido = não aparece preço. Preços nunca são negativos.
- **Ordem dos pratos e categorias.** Respeitam a ordem definida pelo dono; quando não há ordem manual, aparecem do mais recente para o mais antigo. Pratos ocultos mantêm o lugar mas não aparecem no público.
- **Visitas e reservas (no painel).** Contam interacções reais no menu público em janelas de hoje / últimos 7 dias / últimos 30 dias.
- **30 dias grátis.** Aplicam-se a quem nunca pagou. Cancelar a subscrição faz a conta voltar ao estado gratuito.
- **Campanhas (Snap Ads).** Quando aplicável, o Snap apresenta um valor "já com gestão" (o custo de publicidade mais a gestão) antes de qualquer lançamento. Nada é lançado sem o dono confirmar.

---

## 7. Coisas que nunca deviam acontecer (tenta-as à mesma)

Estados que a app é suposto impedir. **Se conseguires produzir algum, é um bug de severidade alta.**

- **Ver ou editar o menu/dados de outro restaurante** que não o teu.
- **O menu público mostrar um prato oculto** ou uma categoria oculta.
- **Apagar uma categoria apagar os pratos lá dentro** — devem ir para "Sem categoria", não desaparecer.
- **Um preço negativo** ser aceite.
- **O onboarding ficar bloqueado** por o Instagram não ter fotos, o PDF falhar ou o código postal não ser encontrado.
- **Pedir tradução do Português** (é a base) — deve ser recusado.
- **Mudar o idioma do menu alterar os textos que o dono escreveu.**
- **Comprar o Pro ou o Premium** enquanto estão "em breve" — deve aparecer a mensagem de "em construção", não um pagamento.
- **Receber outro período grátis** quem já é cliente pagante.
- **Lançar uma campanha de publicidade** sem ser num plano que o permita, sem telemóvel, ou sem pratos.
- **A aba activa do menu público distinguir-se só pela cor** (deve distinguir-se também pela forma — daltonismo/acessibilidade).
- **Um número de WhatsApp que não é cliente** disparar acções na app (deve receber só a mensagem de criar conta).
- **O botão "Marcar mesa" abrir o WhatsApp errado** ou sem a mensagem pré-escrita.
- **Uma mensagem de erro mostrar detalhe técnico cru** ao utilizador final.
- **Os números de visitas/reservas no painel não baterem** com as interacções reais. Reporta com os valores que viste.

---

## 8. Fora de âmbito — por favor não reportes isto como bug

São **não-funcionalidades deliberadas** ou trabalho ainda por fazer nesta versão. Se achas que deviam existir, abre uma discussão.

- **Planos Pro e Premium à venda.** Estão "em breve" de propósito — aparecem mas não se compram.
- **Variantes de prato** (tamanhos/sabores com preços diferentes). Ainda não existem.
- **Reservas geridas pelo Snap.** Hoje a reserva é uma conversa directa no WhatsApp do restaurante; o Snap não confirma mesas.
- **Áudio no WhatsApp.** O Snap só lê texto, fotos e vídeos.
- **Fotos de pratos geradas por IA.** Planeado, não disponível.
- **Vários restaurantes na mesma conta (multi-loja).** Hoje é um negócio por conta.
- **Conversão de moeda.** Tudo em Euros.
- **Notificações proactivas agendadas** do Snap (fora de uma conversa).
- **Painel de administração interno.** Não é parte da app do cliente.

---

## 9. Glossário (EN / pt-PT / pt-BR / ES)

Termos canónicos visíveis ao utilizador. O produto (painel/onboarding/Snap) é em **pt-PT**; o menu público suporta **PT / EN / ES**. A coluna pt-BR está aqui só para alinhamento da equipa.

| English | Português (Portugal) | Português (Brasil) | Español |
|---|---|---|---|
| Menu | Menu | Cardápio | Menú |
| Category | Categoria | Categoria | Categoría |
| Dish / Item | Prato | Prato | Plato |
| Price | Preço | Preço | Precio |
| Reservation | Reserva (Marcar mesa) | Reserva | Reserva |
| Review | Avaliação | Avaliação | Reseña |
| Featured | Destaque | Destaque | Destacado |
| Hidden | Oculto | Oculto | Oculto |
| Site / Website | Site | Site | Sitio |
| Announcement | Anúncio (banner) | Aviso | Aviso |
| Allergens | Alérgenos | Alérgenos | Alérgenos |
| Diet | Dieta | Dieta | Dieta |
| Favorites | Favoritos | Favoritos | Favoritos |
| Home | Início | Início | Inicio |
| Dishes (tab) | Pratos | Pratos | Platos |
| Language | Idioma | Idioma | Idioma |
| Snap (assistant) | Snap | Snap | Snap |
| Plan | Plano | Plano | Plan |
| Trial | Período grátis | Período grátis | Prueba |
| Chat on WhatsApp | Falar no WhatsApp | Falar no WhatsApp | Hablar por WhatsApp |
| Book your table | Marcar mesa | Reservar mesa | Reserva tu mesa |
| Rate on Google | Avaliar no Google | Avaliar no Google | Valorar en Google |

---

## Encontraste algo que este documento não cobre?

Se a app faz algo que não está descrito aqui, é:

- **Um bug** (o documento está certo, a app está errada) → abre um issue.
- **Uma lacuna do documento** (a app está certa, o documento está incompleto) → diz a quem mantém este ficheiro.

Em qualquer dos casos, não fiques calado.
