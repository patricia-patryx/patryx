# PATRYX

Site estático da PATRYX, publicado na [Vercel](https://vercel.com). Não há etapa de build nem dependências.

## Estrutura

- `index.html`: página inicial
- `nr-1/index.html`: página sobre a NR-1
- `metodologia/index.html`: página de Metodologia (eixos Pensar, Sentir e Agir)
- `assets/`: imagens, fontes (Lora e Inter), CSS e scripts (menu e diagrama do Método C.P.P.)

## Visualizar localmente

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000.

## Publicação (Cloudflare Pages)

O site é publicado pelo Cloudflare Pages da Patryx, sem etapa de build: a pasta publicada é a raiz deste repositório.

- `_redirects`: libera as páginas do site e manda todo o resto para o app `app.patryx.com.br`, mantendo o caminho (links antigos de clientes continuam funcionando). `/quem-somos` leva à seção Quem conduz.
- `_headers`: cabeçalhos de segurança. A política (CSP) só aceita arquivos do próprio site: nada de `<style>`, `style="..."`, `<script>` embutido, fontes ou scripts externos.
- Página ou pasta nova na raiz: acrescente a linha correspondente com `200` no `_redirects`, antes da regra geral; senão o endereço vai para o app.
- `vercel.json` vale só para a publicação antiga na Vercel (patryx.vercel.app).

## Aplicativo (app.patryx.com.br)

O aplicativo fica em `app.patryx.com.br`, fora deste repositório, e não é alterado por ele. Check gratuito, área do cliente, depoimento, Política de Privacidade e Termos de Uso são páginas do app; o site só aponta para elas.
