# Arquitetura — MTSINFORJ (vitrine)

> **Vitrine pública de apresentação. O código original é privado e não está neste repositório.**

## Visão geral

Site, loja e painel formam um único produto digital: a vitrine institucional apresenta os serviços, a loja vende produtos físicos e digitais e o painel restrito opera catálogo, estoque, pedidos, clientes, conteúdo, documentos comerciais e anúncios.

```text
Visitante / Cliente -> Site + Loja -> Pagamento online -> Confirmação
                           |                                  |
                           v                                  v
                    Banco de dados  <---->  Painel de administração
                           |
                           v
                    Avisos ao responsável
```

## Camadas

- **Interface:** páginas responsivas, rápidas e alinhadas, pensadas para computador, celular e monitor grande, sem rolagem horizontal.
- **Servidor:** valida preço, estoque e disponibilidade no fechamento da compra; a tela nunca é a fonte da verdade.
- **Dados:** produtos, pedidos, clientes, carrosséis, avisos, visitas e documentos comerciais, com áreas separadas para clientes da loja e clientes expressivos.
- **Pagamento:** serviço especializado de checkout (Pix, cartão e boleto), com confirmação segura antes de qualquer baixa.
- **E-mail:** avisos transacionais com domínio verificado, sem tocar no e-mail corporativo preservado na migração.
- **Publicação:** repositório privado com histórico completo e retorno a qualquer versão; publicação automática na nuvem.

## Princípios

- Baixa de estoque uma única vez, sem parcial e sem duplicar.
- Segredos fora do código-fonte, no ambiente de publicação.
- Um ajuste por vez, conferido em produção antes de ser dado como pronto.
- Simplicidade para um único operador: enxuto, compacto e didático.
