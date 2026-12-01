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

## Aplicativo (app.patryx.com.br)

O aplicativo do Beto fica em `app.patryx.com.br` e não faz parte deste repositório.

- Check gratuito, área do cliente, depoimento, Política de Privacidade e Termos de Uso são páginas do app; o site só aponta para elas.
- `vercel.json` manda para o app, mantendo o caminho, todo endereço que não seja página deste site (ex.: `/check`, `/responder/...`). Assim os links antigos enviados a clientes continuam funcionando.
- `/quem-somos` leva à seção Quem conduz da página inicial.
- Ao criar uma página ou pasta nova na raiz, inclua o nome dela na exceção da regra em `vercel.json`; senão o endereço vai para o app.
