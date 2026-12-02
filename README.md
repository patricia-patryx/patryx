> ⚠️ **Repositório desativado (02/12/2026).**
> O site oficial da PATRYX agora está em **[patryx-git/patryx-site](https://github.com/patryx-git/patryx-site)** e é publicado pelo Cloudflare Pages em **https://patryx.com.br**.
> **Não edite este repositório**: as mudanças daqui não vão para o ar. A publicação antiga na Vercel (patryx.vercel.app) foi pausada.
> Este repositório fica só como histórico do desenvolvimento do site.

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
- **Sem scripts.** O menu do celular usa uma caixa de seleção nativa, o diagrama do Método usa opções nativas (rádio) com CSS, e as ilustrações mostram o quadro final, sem animação.
- A política de segurança (CSP) só aceita arquivos do próprio site: nada de `<style>`, `style="..."`, `<script>`, fontes ou recursos externos.
- Cada arquivo em `assets/` precisa de uma exceção exata no `_redirects` e na regra do Cloudflare, aplicada pelo Beto. Arquivo novo ou renomeado: peça a liberação antes de publicar.
- `quem-somos/index.html` só leva à seção Quem conduz da página inicial (o conteúdo foi para lá).
- `vercel.json` vale só para a publicação antiga na Vercel (patryx.vercel.app).

## Aplicativo (app.patryx.com.br)

O aplicativo fica em `app.patryx.com.br`, fora deste repositório, e não é alterado por ele. Check gratuito, área do cliente, depoimento, Política de Privacidade e Termos de Uso são páginas do app; o site só aponta para elas.
