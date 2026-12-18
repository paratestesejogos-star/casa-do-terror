# CASA DO TERROR — arquivos para publicar no Render

Este repositório recebe os arquivos grandes do jogo em duas partes para caber no envio pelo site do GitHub no celular.

## Publicação pelo celular

1. Extraia `CASA-DO-TERROR-ENVIAR-AO-GITHUB.zip` no celular.
2. Abra seu repositório `casa-do-terror` no GitHub.
3. Toque em **Add file** → **Upload files**.
4. Envie os quatro arquivos extraídos: `game.zip.part01`, `game.zip.part02`, `render.yaml` e `README.md`.
5. Toque em **Commit changes**.
6. Abra o Render → **New** → **Web Service** → **Git Provider** → GitHub.
7. Escolha o repositório `paratestesejogos-star/casa-do-terror`.
8. Se pedir configurações, escolha **Node**. Use o Build Command e Start Command abaixo, se não forem preenchidos automaticamente.

**Build Command**

```sh
cat game.zip.part* > game.zip && mkdir -p deploy && unzip -q game.zip -d deploy && cd deploy/casa-do-terror && npm install
```

**Start Command**

```sh
cd deploy/casa-do-terror && npm start
```

9. Crie o serviço e espere o Render terminar. Ele mostrará o endereço público do jogo.

## Importante

- Escolha **Web Service**, não Static Site nem Existing Image.
- O jogo usa Node.js e WebSocket para multiplayer.
- Não envie senhas, tokens ou códigos de autenticação para ninguém.
