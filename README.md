# Bizarre News

Site estático para montar notícias fictícias, gerar imagens no tema e deixar comentários.

## Publicar com GitHub Pages

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Escolha a branch `main`, a pasta `/ (root)` e salve.
4. A página inicial é `index.html`.

## Como funciona

- O texto da matéria é montado no navegador a partir do que o visitante escreve; não usa IA de texto.
- Três imagens são solicitadas ao endpoint público gratuito clássico do Pollinations. Não há chave ou saldo armazenado aqui. O serviço pode impor limites, ficar indisponível ou mudar suas condições.
- As matérias são marcadas como ficção.
- Comentários ficam no armazenamento local do navegador: não são públicos nem sincronizados entre aparelhos.

## Privacidade

O tema e os detalhes são enviados ao serviço de imagens de terceiros para compor os prompts. Não use informações pessoais ou privadas.
