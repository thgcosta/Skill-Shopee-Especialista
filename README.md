# Skill: Shopee Especialista

Uma **Skill do Claude** que transforma o Claude num especialista na **Shopee Open Platform API v2** (foco Brasil): pedidos, escrow/taxas, produtos e anúncios, promoções, Shopee Ads, chat (sellerchat), logística/etiquetas, NF-e, boost/impulsionar, webhooks (Live Push), OAuth/tokens e mascaramento de dados do comprador.

O grande diferencial: a skill inclui a **receita para puxar a documentação OFICIAL de qualquer endpoint sob demanda** (a API interna do portal `open.shopee.com`), o **índice completo dos 443 endpoints** em 29 módulos ([`skills/shopee-especialista/endpoints.md`](skills/shopee-especialista/endpoints.md)), a fórmula de assinatura HMAC, e um **"ledger de pegadinhas"** — armadilhas reais que quebram silenciosamente (taxa via escrow, mascaramento por janela, `UNLIST` vs `UNLISTED`, `cool_down_second` do boost, `file_type=4` do XML da NF-e, `from_shop_id` do chat, e mais).

> A skill nasceu de uma integração Shopee real e testada em produção. Cada endpoint marcado `[✓ repo]` foi validado contra a API de verdade.

---

## Como importar em outro chat / projeto Claude

### Claude Code (CLI, VS Code, JetBrains)

**Por projeto** — copie a pasta da skill para dentro do seu projeto:

```bash
mkdir -p .claude/skills
git clone https://github.com/thgcosta/Skill-Shopee-Especialista /tmp/skill-shopee
cp -r /tmp/skill-shopee/skills/shopee-especialista .claude/skills/
```

**Global** (disponível em todos os projetos) — copie para o seu diretório de usuário:

```bash
mkdir -p ~/.claude/skills
cp -r /tmp/skill-shopee/skills/shopee-especialista ~/.claude/skills/
```

Pronto. O Claude carrega a skill automaticamente quando a conversa envolver a Shopee, ou você pode chamá-la com `/shopee-especialista`.

### claude.ai (Projetos)

Uma Skill do Claude é uma pasta com um `SKILL.md` (e arquivos de apoio). Em um **Projeto** do claude.ai, adicione o conteúdo de `skills/shopee-especialista/SKILL.md` e `endpoints.md` como conhecimento do projeto, ou faça upload dos arquivos.

---

## Estrutura

```
skills/
  shopee-especialista/
    SKILL.md        ← a skill (frontmatter + conhecimento + ledger de pegadinhas)
    endpoints.md    ← índice completo dos 443 endpoints oficiais, por módulo
    ads.md          ← Ads + busca orgânica + impulsão de vendas (ROAS, keywords, placements, playbook)
    financeiro.md   ← conciliação de contas a receber (escrow → payout → carteira)
```

## O que está coberto

- **Autenticação:** fórmula HMAC-SHA256 (base pública vs. de loja), fluxo OAuth, renovação de token.
- **Receita de documentação ao vivo:** 3 comandos `curl` que trazem a árvore de módulos, a spec completa de um endpoint (params, response sample, path, rate limit) e o payload real de cada webhook.
- **29 módulos, 443 endpoints:** Product (58), Logistics (46), AMS/afiliados (36), GlobalProduct (34), Ads (25), Order (22), Payment (18), Returns, FBS/SBS, Livestream, e mais — além do `sellerchat` (chat), que funciona mas nem está no menu público.
- **Webhooks (Live Push):** códigos do payload confirmados contra a doc oficial (3=pedido, 4=rastreio, 10=chat, 15=etiqueta).
- **Ads + busca orgânica (`ads.md`):** ROAS alvo oficial, orçamento sugerido, palavras-chave com volume de busca (a ponte pago↔orgânico), placements search/discovery, métricas `direct` vs `broad`, Proteção ROAS, fatores de ranqueamento orgânico e um playbook de impulsão de vendas.
- **Conciliação financeira (`financeiro.md`):** provar que o que caiu na carteira é exatamente o que a Shopee prometeu — as três camadas (escrow → payout → wallet) e a equação de fechamento com os ajustes.
- **Ledger de pegadinhas:** as armadilhas que custam horas para descobrir.

## Licença

MIT. Use, adapte e compartilhe.
