# Catálogo de provedores do RDG

Feed público e estático do Marketplace de provedores do RDG:

**https://enzodarksouls.github.io/Catalog/catalog.json**

O arquivo `catalog/catalog.json` segue o `schemaVersion: 1` e lista apenas APIs de chat/texto compatíveis com os adaptadores do RDG, com modelos gratuitos (`free-models`) e créditos/chaves de teste (`trial-credits`), fontes oficiais e data de verificação.

- Não contém chaves, segredos, dados de usuário ou telemetria.
- Não há scraping nem promessa de gratuidade permanente; ofertas e limites podem mudar.
- O workflow `.github/workflows/publish-provider-catalog.yml` publica somente `catalog.json` no GitHub Pages.
- Atualizações são feitas por commit direto neste repositório após conferir as fontes oficiais e a data de verificação.

Consumidores devem validar o feed antes de usá-lo e manter um catálogo local de fallback.
