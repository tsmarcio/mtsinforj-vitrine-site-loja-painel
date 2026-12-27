# MTSINFORJ — Vitrine do Projeto: Site, Loja e Painel

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

Site institucional, loja virtual e painel de administração da **MTS Informática e Consultoria**, empresa de TI que atende desde 2009 no Rio, no Grande Rio e, sob consulta, em todo o Brasil. Um único endereço reúne serviços, venda online e a operação completa do negócio.

**Site no ar:** https://www.mtsinforj.com.br/ · **Portfólio do autor:** https://tsmarcio.github.io/powerbi-portfolio/

## 🛠️ Ferramentas
- Cloudflare Pages e Workers
- Banco de dados na nuvem
- Mercado Pago Checkout Pro
- E-mail transacional com domínio verificado
- GitHub
- GitHub Actions (monitoramento)

## 💻 Linguagens usadas
- HTML
- CSS
- JavaScript

Exemplo demonstrativo: [`exemplo/demonstracao.html`](exemplo/demonstracao.html) — não é o código original (privado).

## O problema

O site vivia em plataformas fechadas de terceiros: cada ajuste esbarrava no limite do fornecedor, faltavam loja com estoque, carrinho e pagamento, e o dono não tinha controle sobre código, dados e publicação. Pedidos, clientes e conteúdo ficavam dispersos.

## A solução

Independência digital completa, sem perder o que já funcionava — inclusive o e-mail corporativo do domínio, preservado intacto na migração. Hoje o cliente compra, o pagamento é processado, o estoque baixa uma única vez, o responsável é avisado e o pedido fica registrado, tudo operado por um painel próprio, enxuto e feito sob medida.

## Funcionalidades

- **Site e serviços:** apresentação completa, áreas de navegação em janelas sobrepostas, carrosséis editáveis, depoimentos com fontes clicáveis, clientes expressivos e políticas claras.
- **Loja virtual:** catálogo por departamentos, busca com sugestões, estoque visível que trava a compra no limite, carrinho interligado, frete por região, pagamento online (Pix, cartão e boleto) e produtos físicos e digitais.
- **Painel de administração:** produtos, pedidos, carrosséis, clientes, avisos, relatórios, cupons/orçamentos e anúncios em e-commerces — 12 itens por página, guias centralizadas do mesmo tamanho, computador e celular sem rolagem horizontal.
- **Cupons e orçamentos:** nota de serviço, comprovante de venda e orçamento com validade, envio por WhatsApp/e-mail, link seguro, impressão/PDF e baixa de estoque uma única vez.
- **Anúncios em marketplaces:** preparação de anúncio para 13 e-commerces, um produto e um canal por vez, com tudo pronto para copiar e controle de link, status e venda.
- **Monitoramento automático:** verificação diária de disponibilidade do site, com registro histórico privado e guia Status no painel.
- **Confiança:** avaliações, depoimentos conferíveis e clientes com anos de atendimento, sem inflar a relação com instituições.

## 📡 Monitoramento automático do site

Sistema no ar precisa de vigia — e aqui ele é automático:

- **Verificação diária automática** de disponibilidade do site, sem depender de alguém lembrar de testar.
- **Registro histórico privado** de cada verificação, guardado fora da vitrine pública: o recrutador vê a habilidade, não o diário da operação.
- **Guia Status dentro do painel de administração**, só para o responsável logado: cartões de Site, Loja e Painel com sinal verde/vermelho, tempo de resposta de cada um e horário da última verificação.
- **Botão "Testar agora"** para verificar na hora, com o resultado entrando no histórico paginado do painel.

![Guia Status no painel de administração — Site, Loja e Painel com sinal verde/vermelho e tempo de resposta](imagens/painel-status.png)

*Tela da guia Status no painel (acesso restrito ao responsável). O histórico detalhado fica privado; aqui aparece só a evidência da ferramenta.*

É a mesma disciplina de operação crítica aplicada a um negócio próprio: saber se está no ar, quanto tempo levou para responder e ter o histórico para provar.

## Arquitetura

```text
Visitante / Cliente
        |
        v
Site + Loja  ---->  Pagamento online  ---->  Confirmação segura
        |                                            |
        v                                            v
Painel de administração  <---->  Banco de dados  ->  Estoque, pedidos,
(produtos, pedidos, clientes,                     clientes e avisos
 cupons, anúncios, relatórios)                           |
                                                         v
                                              Aviso ao responsável
```

## Telas

![Loja MTS — tela de demonstração com dados tratados](imagens/01-loja-mts-demonstracao.png)

*Loja MTS em demonstração, com valores tratados para esta vitrine.*

![Painel MTS — tela de demonstração com dados tratados](imagens/02-painel-mts-demonstracao.jpg)

*Painel de gestão: produtos, estoque e pedidos, em tela de demonstração.*

![Guia Anúncios — tela de demonstração com dados fictícios](imagens/03-guia-anuncios-demonstracao.png)

*Guia de anúncios para e-commerces, com dados fictícios de demonstração.*

## Resultados

- Operação própria, sem mensalidade de plataforma fechada e com controle total de código e dados.
- Compra real confirmada de ponta a ponta: pagamento, baixa de estoque, pedido registrado e aviso ao responsável.
- Migração sem interromper o e-mail corporativo do domínio.
- Painel usado no dia a dia pelo próprio dono, no computador e no celular.

## O que eu fiz

**Márcio Teles** — Analista de Sistemas Sênior, 17+ anos de TI e dono da MTS desde 2009. Defini o produto, construí e evoluí site, loja e painel, desenhei as regras de estoque, frete, parcelamento e baixa única, cuidei da migração, da segurança e da operação, e sigo mantendo o sistema com um ajuste por vez, sempre conferido em produção.

## Documentação

- [Arquitetura](docs/ARQUITETURA.md)
- [Funcionalidades](docs/FUNCIONALIDADES.md)
- [Boas práticas — 9 documentos](docs/boas-praticas/00-README.md)

## Autor

**Márcio Teles** · [Portfólio](https://tsmarcio.github.io/powerbi-portfolio/) · [Site MTS](https://www.mtsinforj.com.br/)
