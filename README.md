# BLACK JACKET

Aplicativo web instalável (PWA) para acompanhar uma partida de BLACK JACKET.

- Funciona offline depois do primeiro carregamento bem-sucedido.
- Não grava partidas nem placar no armazenamento do navegador.
- Ao abrir/recarregar a página, começa uma sessão nova.
- O service worker armazena apenas os arquivos do aplicativo para uso offline.

## Publicação

No GitHub, configure **Settings → Pages → Deploy from a branch → main → /(root) → Save**.
O arquivo `index.html` precisa ficar na raiz do repositório.
