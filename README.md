# SaimoTV rodando em LG 2017 (webOS 3.9 / Chromium 38)

Consegui fazer o player SaimoTV funcionar numa TV LG 32LJ600B, modelo 2017, com webOS 3.9.0 e Chromium 38.

O app original abria numa tela azul, sem montar a interface. O problema não era a TV estar "velha demais" para o player: era o motor do navegador dela, que não tem várias funções modernas que o app chama logo na abertura.

## Atualização 3.12.0 (24/12/2026)

Nova versão oficial 3.12.0 adaptada para a LG 2017, pacote 3.12.3 (`SaimoTV-LG-webOS39-3.12.3.ipk`), testado e funcionando na TV real em 24/12/2026.

Novidades da 3.12.0:
- Temas, Ao vivo em painéis: o tema pode montar a tela Ao vivo em caixas separadas (menu, categorias, canais, vídeo e programação), na ordem, na largura e nas cores que quiser. Assistindo um canal, aperte esquerda e a tela abre com o vídeo tocando na janela. No celular deitado, use o botão Canais.
- Temas, fileiras: ordene por tipo, por gênero ou do seu jeito, e esconda as que não quiser.
- Temas: capas deitadas usam a imagem deitada do título, e o botão "Pular abertura" também muda com o tema.
- Janelas de sinopse e avisos têm sempre fundo sólido, para o texto ficar legível.
- Roku: telas que apareciam vazias voltaram a mostrar o conteúdo.
- Windows e Linux: temas agora mudam letras, foco, sons e vídeo de fundo; o Saimo Connect controla filmes e séries.
- TVs Samsung e LG: a lista de fontes rola junto com o controle.
- O logo do Saimo TV no menu ficou maior e sem a moldura escura na Roku, nas TVs Samsung e LG, no Windows e no Linux.
- O guia de temas foi atualizado, com receitas prontas para copiar.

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
