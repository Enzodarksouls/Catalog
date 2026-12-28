# Catálogo de provedores do RDG

Este diretório contém a fonte curada única do catálogo do Marketplace:
`catalog.json`. O mesmo arquivo é usado como fallback embutido no RDG e
publicado como feed estático no GitHub Pages em:

`https://enzodarksouls.github.io/Catalog/catalog.json`

O catálogo é editorial: ofertas, limites e disponibilidade podem mudar sem
aviso e não há garantia de gratuidade permanente. O feed não contém chaves,
não faz scraping, não exige login e não coleta telemetria.

## Formato (`schemaVersion: 3`)

O arquivo tem exatamente as chaves `schemaVersion` e `entries`. Cada
entrada tem exatamente:

| Campo | Descrição |
| --- | --- |
| `id` | Identificador estável e único no feed. |
| `name` | Nome do provedor. |
| `description` | Resumo curto em português. |
| `brand` | `{ "monogram": "OR", "color": "#111827" }`; monograma de 1–3 caracteres maiúsculos alfanuméricos; cor `#RRGGBB`. |
| `kind` | Adaptador do RDG: `openai`, `anthropic`, `gemini`, `ollama`, `openrouter`, `groq`, `deepseek`, `xai`, `elevenlabs` ou `deepgram`. |
| `baseUrl` | URL base HTTPS da API. |
| `models` | Objeto com `chat`, `image` e `tts` (cada lista de IDs). Pelo menos uma lista não vazia; chaves fora dessas três são rejeitadas. |
| `benefit.type` | `free-models` (modelos sem cobrança), `trial-credits` (crédito/chave de teste limitada) ou `paid` (pagos por uso, sem nível gratuito). |
| `benefit.headline` | Texto curto usado no badge de valor (ex.: `Modelos gratuitos`). |
| `benefit.description` | Condições, limites e ressalvas do benefício. |
| `categories` | Apenas `programacao`, `imagens` e `tts`; sem repetições; a primeira é a categoria principal. Cada categoria exige o modelo correspondente e todo modelo presente exige sua categoria. |
| `tags` | Lista não vazia de strings não vazias. |
| `keyUrl` | Página oficial em HTTPS para obter a própria chave. |
| `docsUrl` | Documentação oficial em HTTPS. |
| `verifiedAt` | Data real no formato `YYYY-MM-DD`. |
| `sourceUrls` | Fontes oficiais em HTTPS que sustentam a oferta. |

Qualquer feed com campo extra (inclusive segredos), URL fora de HTTPS, adaptador desconhecido, ID duplicado, lista vazia ou data inválida é rejeitado integralmente pelo validador. O schema v1 e v2 são rejeitados.

Modelos gratuitos, ofertas de teste e pagos são classificados separadamente:

- `free-models`: o provedor oferece modelos sem cobrança (com limites de taxa e condições).
- `trial-credits`: o acesso gratuito depende de crédito promocional ou chave trial com limite de uso.
- `paid`: o provedor cobra por uso (pagos) e não oferece nível gratuito.

## Ofertas atuais

Verificadas em `2026-12-27`:

| Provedor | `id` | Adaptador | Benefício | Fontes |
| --- | --- | --- | --- | --- |
| OpenRouter | `openrouter` | `openrouter` | `free-models` | `https://openrouter.ai/api/v1/models`, `https://openrouter.ai/docs/guides/overview/models` |
| Google Gemini API | `google-gemini` | `gemini` | `free-models` | `https://ai.google.dev/gemini-api/docs/pricing`, `https://ai.google.dev/gemini-api/docs/speech-generation` |
| Groq | `groq` | `groq` | `free-models` | `https://console.groq.com/docs/rate-limits`, `https://console.groq.com/docs/text-to-speech` |
| SambaNova Cloud | `sambanova` | `openai` | `free-models` | `https://docs.sambanova.ai/docs/en/models/rate-limits`, `https://docs.sambanova.ai/docs/en/get-started/api-keys-urls` |
| Cohere | `cohere-trial` | `openai` | `trial-credits` | `https://docs.cohere.com/docs/rate-limits`, `https://docs.cohere.com/docs/compatibility-api` |
| Cerebras Inference | `cerebras` | `openai` | `trial-credits` | `https://inference-docs.cerebras.ai/support/rate-limits`, `https://inference-docs.cerebras.ai/models/overview` |
| ElevenLabs | `elevenlabs` | `elevenlabs` | `trial-credits` | `https://elevenlabs.io/docs/overview/models` |
| Deepgram | `deepgram` | `deepgram` | `trial-credits` | `https://developers.deepgram.com/docs/tts-models` |

Ressalvas editoriais atuais:

- Google Gemini: no nível gratuito, o conteúdo enviado pode ser usado para melhorar produtos do Google; há limites de taxa por projeto.
- Groq: Free Plan de 10 req/min, 100 req/dia, 8K tokens/min e 200K tokens/dia por modelo.
- Cohere: a chave trial é gratuita, mas limitada a 1.000 chamadas de API por mês e 20 req/min no Command A+.
- Cerebras: o crédito único de US$ 5 exige meio de pagamento válido e expira em 30 dias após a ativação; não há nível gratuito permanente.
- ElevenLabs: plano Free com limite mensal de 10.000 caracteres (v4/v3) e 20.000 (Turbo-class); vozes da Voice Library não podem ser usadas pela API no Free.
- Deepgram: US$ 200 de crédito grátis; os IDs de modelo são vozes da API Aura (ex.: `aura-2-thalia-en`).

## Como revisar e atualizar

1. Confira a documentação, preços e limites oficiais atuais nos `sourceUrls` da entrada; não preencha limites por inferência.
2. Atualize apenas APIs de chat/texto compatíveis com os adaptadores atuais. Não inclua APIs de imagem/áudio, chaves, dados pessoais ou conteúdo obtido por scraping.
3. Ajuste modelos, descrição, benefício, URLs e `verifiedAt` para a data real da verificação.
4. No RDG, rode `npm test` (ou `npm test -- src/shared/provider-catalog.test.ts`).
5. Copie `catalog/catalog.json` para o repositório público `Enzodarksouls/Catalog` no mesmo caminho (`catalog/catalog.json`) e faça commit/push somente nesse repositório. O workflow `.github/workflows/publish-provider-catalog.yml` precisa estar em `main` no repositório `Catalog`.

## Publicação no GitHub Pages

O workflow `publish-provider-catalog.yml` roda em pushes para `main` que alterem `catalog/catalog.json` ou o próprio workflow, e também via `workflow_dispatch`. Ele monta o diretório `_site` contendo somente `catalog.json` e publica esse artefato no GitHub Pages com as permissões `contents: read`, `pages: write` e `id-token: write`.

Configuração única no repositório `Enzodarksouls/Catalog`: em **Settings → Pages**, usar **Source: GitHub Actions**. O README e o workflow permanecem no repositório, mas não são incluídos no artefato publicado; a URL pública é `https://enzodarksouls.github.io/Catalog/catalog.json`.

Nunca adicione segredos ao feed nem ao diretório `_site`. O catálogo público é qualquer pessoa pode lê-lo.
