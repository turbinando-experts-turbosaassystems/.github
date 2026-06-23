# Turbinando Experts TurbosaasSystems

Organização para centralizar templates e projetos de clientes voltados a SaaS, landing pages e sites.

## Estrutura dos repositórios

Esta organização usa uma taxonomia simples baseada em prefixos:

- `product-*` → produto base de sistema/SaaS
- `lp-*` → template base de landing page ou site
- `client-product-*` → implantação customizada de um produto para um cliente
- `client-lp-*` → landing page ou site customizado para um cliente

## Convenção de nomes

### Produtos
`product-{nome-do-produto}-web`

Exemplo:
- `product-barbeiropro-web`

### LPs
`lp-{nicho}-{tipo-base}`

Exemplo:
- `lp-estetica-site-base`

### Clientes Produtos
`client-product-{nome-do-cliente}-{produto-base}`

Exemplo:
- `client-product-estetica-viva-esteticapro`

### Clientes LPs
`client-lp-{nome-do-cliente}-{tipo}`

Exemplo:
- `client-lp-eduardo-silveira-psicologia`

## Organização prática

O GitHub Organization não usa pastas reais para os repositórios.  
A separação é feita por:

- prefixo consistente no nome do repositório;
- descrição padronizada;
- topics;
- documentação central neste perfil.

## Objetivo

Manter os projetos organizados, portáveis e reutilizáveis entre ferramentas como builders visuais, IDEs e ambientes de manutenção de código.

## Regras operacionais

- Criar repositórios base apenas quando houver necessidade real de template.
- Criar repositórios de cliente apenas quando existir projeto ativo.
- Manter nomes curtos, claros e consistentes.
- Usar descrição e topics para facilitar filtro e busca.

## Status atual

A organização está sendo estruturada inicialmente com foco em:
- projetos reais de clientes;
- futura biblioteca de templates SaaS;
- futura biblioteca de templates de LPs.
