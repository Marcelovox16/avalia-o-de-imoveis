# Avaliação de Imóveis

Sistema de avaliação de imóveis com chat integrado via GitHub Discussions.

## Chat via GitHub Discussions

Este projeto utiliza o **GitHub Discussions** como plataforma de chat e suporte. Para participar:

1. Acesse a aba **Discussions** no repositório GitHub
2. Escolha uma categoria:
   - **Avaliações** — Discuta avaliações de imóveis específicos
   - **Suporte** — Tire dúvidas e obtenha ajuda
   - **Geral** — Converse sobre o mercado imobiliário

### Como habilitar o GitHub Discussions no repositório

1. Acesse **Settings** do repositório no GitHub
2. Role até a seção **Features**
3. Marque a opção **Discussions**
4. Clique em **Save**

Após habilitar, os templates de discussão em `.github/DISCUSSION_TEMPLATE/` serão utilizados automaticamente.

### Integração com Giscus (chat em site/app)

Para incorporar o chat do GitHub Discussions em um site, use o [Giscus](https://giscus.app):

```html
<script src="https://giscus.app/client.js"
        data-repo="Marcelovox16/avalia-o-de-imoveis"
        data-repo-id="SEU_REPO_ID"
        data-category="Geral"
        data-category-id="SEU_CATEGORY_ID"
        data-mapping="pathname"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-theme="light"
        crossorigin="anonymous"
        async>
</script>
```

> Configure os valores `data-repo-id` e `data-category-id` em [giscus.app](https://giscus.app) após habilitar o Discussions.

## Estrutura do Projeto

```
.github/
  DISCUSSION_TEMPLATE/
    avaliacao.yml   # Template para discussões de avaliação
    suporte.yml     # Template para suporte
```
