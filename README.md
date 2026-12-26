<p align="center">
  <img src="imagens/capa.png" alt="Path Forge, Build Companion para Path of Exile 2" width="900">
</p>

<p align="center">
  <b>O próximo ponto da sua build, em cima do jogo.</b><br>
  Cole o link do guia e o Path Forge mostra o que colocar agora, um ponto de cada vez.
</p>

<p align="center">
  <a href="https://github.com/vantera-dev/path-forge/releases/latest/download/Path-Forge-Instalador.exe"><img src="imagens/baixar.png" alt="Baixar para Windows" width="240"></a>
</p>

<p align="center"><b>Português</b> | <a href="README.en.md">English</a></p>

---

<p align="center">
  <img src="imagens/ponto.png" alt="Janela do Path Forge com a árvore de passivas, as etapas do guia e o próximo ponto" width="900">
</p>

## O que ele faz

- **Lê o guia para você.** Aceita links do Mobalytics e do Maxroll, arquivos `.build` e códigos do Path of Building.
- **Coloca tudo em ordem.** Pontos, ascendência, gemas e itens aparecem por etapa, da campanha ao endgame.
- **Acompanha o jogo.** Quando você coloca um ponto no jogo, ele passa sozinho para o próximo.
- **Avisa o que tirar.** Ao trocar de etapa, mostra primeiro os pontos que saem e depois os que entram.
- **Acende os pontos no Build Planner.** Os próximos pontos também aparecem dentro da árvore do jogo.

### Em cima do jogo

<p align="center">
  <img src="imagens/overlay.png" alt="Quadro do Path Forge que fica em cima do jogo, com o próximo ponto e a fila" width="348">
</p>

Um quadro pequeno mostra o ponto de agora, onde ele fica na árvore e os próximos da fila.

### Quanto falta para a build final

<p align="center">
  <img src="imagens/progresso.png" alt="Aba Progresso, com as etapas do guia e os marcos" width="900">
</p>

A aba Progresso reúne as etapas, os notáveis que faltam e o que fazer em seguida.

## Como instalar

1. Baixe o [Path-Forge-Instalador.exe](https://github.com/vantera-dev/path-forge/releases/latest/download/Path-Forge-Instalador.exe) e abra.
2. Se o Windows mostrar um aviso, clique em **Mais informações** e em **Executar assim mesmo**. Ele aparece porque o instalador ainda não tem assinatura digital.
3. Cole o link do seu guia no alto da janela e clique em **Seguir guia**.
4. Já jogou uma parte? Abra a etapa em que você está e clique em **Já tenho tudo até aqui**.
5. No jogo, use o modo **Windowed Fullscreen** (Options › Graphics › Display Mode).

Para ver os pontos acesos na árvore do jogo, aperte **P**, abra o Build Planner e escolha **Path Forge - próximos pontos**.

## Atualizações

O Path Forge procura versão nova ao abrir e a cada 4 horas. Quando sai uma, aparece um botão no alto da janela. Ele só baixa e instala se você confirmar, e seus guias continuam salvos. As mudanças ficam na aba **Hotfix** e na [página de versões](https://github.com/vantera-dev/path-forge/releases).

## Atalhos

| Atalho | O que faz |
|---|---|
| `Ctrl` + `Alt` + `T` | Mostra ou esconde o quadro em cima do jogo |
| `Ctrl` + `Alt` + `J` | Marca o ponto atual como feito |
| `Ctrl` + `Alt` + `K` | Desfaz a última marcação |

## O que ele acessa

**No jogo, só duas coisas:**
- o `Client.txt`, registro que o próprio jogo grava;
- a pasta `BuildPlanner`, feita para guias de fora.

**Na internet:** a página do guia que você colar e o GitHub, para procurar versão nova.

**O que ele não faz:** não lê a tela nem a memória do jogo, não aperta teclas, não clica por você e não pede conta nem senha.

A Grinding Gear Games não aprova programas de terceiros. Usar o Path Forge é uma decisão sua.

## Dúvidas

**O quadro não aparece em cima do jogo.**
Confira se há um guia aberto, se o jogo está em Windowed Fullscreen e se a opção **Mostrar em cima do jogo** está ligada nos Ajustes.

**Coloquei um ponto e ele não avançou.**
Veja no rodapé se o registro do jogo foi encontrado. Se não foi, clique em **Escolher** e aponte para o arquivo `Client.txt`, na pasta `logs` do jogo.

**Fechei a janela, mas ele continua aberto.**
Ele fica perto do relógio do Windows. Para fechar de vez, clique com o botão direito no ícone e em **Sair**.

**Achei um problema ou tenho uma ideia.**
Conte na aba [Issues](https://github.com/vantera-dev/path-forge/issues), de preferência com o link do guia e uma foto da tela.

## Créditos

Árvore, ícones e retratos das classes: [poe2-skilltree-export](https://github.com/grindinggear/poe2-skilltree-export), da Grinding Gear Games. Dados de gemas: [Path of Building PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) (MIT). Fonte Inter (SIL OFL 1.1). Feito com Electron, electron-updater e qrcode-generator (MIT). A ideia do quadro que acompanha o `Client.txt` veio do [Olho de Gato](https://github.com/lbfpalmieri/olho-de-gato), do Buzi.

<sub>This product isn't affiliated with or endorsed by Grinding Gear Games in any way.</sub>

<p align="center"><sub>Designed & Developed by <b>VANTERA</b></sub></p>
