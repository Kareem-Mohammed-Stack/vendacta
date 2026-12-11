# Vendacta: Shopify Theme

Store theme customised on a Debutify base rather than the shared theme.

**Live:** [https://vendacta.com/](https://vendacta.com/)

![Vendacta storefront](https://raw.githubusercontent.com/Kareem-Mohammed-Stack/Karieemmohamed/main/src/assets/projects/vendacta.jpg)

## Built with

- Liquid
- Debutify
- Theme customization
- Base theme: Debutify (Online Store 2.0), customised

## Theme at a glance

| Sections | Snippets | Templates |
|---|---|---|
| 78 | 81 | 32 |

## Structure

```
assets/     CSS, JavaScript and images
config/     theme settings schema and data
layout/     theme.liquid and other layouts
locales/    translations
sections/   Online Store 2.0 sections
snippets/   reusable Liquid partials
templates/  JSON page templates
```

## Local development

Requires [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) and access to a Shopify store.

```bash
shopify theme dev --store <your-store>.myshopify.com      # local preview with hot reload
shopify theme check                                     # lint Liquid and JSON
shopify theme push --unpublished                        # upload as a new unpublished theme
```

Changes are previewed on an unpublished theme before going live.

## Author

**Kareem Mohamed**, Shopify Developer & Front-End Developer

[Portfolio](https://kareem-mohammed-stack.github.io/Karieemmohamed/) · [LinkedIn](https://www.linkedin.com/in/kareem-mohamed-00b921356/) · [GitHub](https://github.com/Kareem-Mohammed-Stack) · [CV (PDF)](https://github.com/Kareem-Mohammed-Stack/professional-cv/raw/main/Kareem_Mohamed_CV.pdf)
