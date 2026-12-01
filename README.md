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

O site é publicado pelo Cloudflare Pages da Patryx, sem etapa de build.

- Os arquivos `_redirects` e `_headers` são do Beto e ficam só no repositório de publicação. **Não os crie nem os altere aqui**: eles protegem o app.
- O `_redirects` dele libera os caminhos do site e manda todo o resto para o app. Caminho novo (como `/assets/`) só funciona depois que o Beto o liberar.
- A política de segurança (CSP) só aceita arquivos do próprio site: nada de `<style>`, `style="..."`, `<script>` embutido, fontes ou scripts externos.
- `quem-somos/index.html` só leva à seção Quem conduz da página inicial (o conteúdo foi para lá).
- `vercel.json` vale só para a publicação antiga na Vercel (patryx.vercel.app).

## Aplicativo (app.patryx.com.br)

O aplicativo fica em `app.patryx.com.br`, fora deste repositório, e não é alterado por ele. Check gratuito, área do cliente, depoimento, Política de Privacidade e Termos de Uso são páginas do app; o site só aponta para elas.
