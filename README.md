# SaimoTV rodando em LG 2017 (webOS 3.9 / Chromium 38)

Consegui fazer o player SaimoTV funcionar numa TV LG 32LJ600B, modelo 2017, com webOS 3.9.0 e Chromium 38.

O app original abria numa tela azul, sem montar a interface. O problema não era a TV estar "velha demais" para o player: era o motor do navegador dela, que não tem várias funções modernas que o app chama logo na abertura.

## O que foi corrigido

- Polyfills carregados antes do app: `Symbol.for`, `Uint8Array.from`, `Object.assign`, `Array.from`, `NodeList.forEach`, `Promise.allSettled/finally`, `fetch` via XHR com timeout e abort, entre outros.
- CSS moderno traduzido para o motor antigo: variáveis `var(--...)` resolvidas para valores fixos, `:has()` e `:focus-visible` adaptados, `inset`, `100dvh` e `display:grid` com fallback.
- Player HLS forçado ao carregador XHR, mais confiável nesse motor.
- Resolução ajustada para 1280x720, limite gráfico do modelo HD.
- Pacote `.ipk` reempacotado replicando o formato do original.

Testado na TV real: a interface montou inteira, o menu e a tela de entrar na conta apareceram e as respostas do servidor voltaram normalmente.

## Aviso importante

Eu não tenho lista de IPTV. Só atualizei o player para que ele funcionasse na TV LG de 2017.

Se quiserem o link, terão que entrar no Discord: https://discord.gg/CZQ9Kj3sW
