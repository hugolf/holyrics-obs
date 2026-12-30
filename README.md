# Legendas e avisos do Holyrics no OBS

Modelos prontos para mostrar no [OBS Studio](https://obsproject.com/) o que você projeta no [Holyrics](https://holyrics.com.br/): letras de música, versículos e avisos em imagem.

- **20 modelos de legenda** em CSS, que funcionam com Bíblia e música.
- **Aviso automático**, que se ajusta a imagens em pé, deitadas ou quadradas, sem cortar.
- **Nada sobra na tela** quando a apresentação termina, nem no slide em branco do fim da música.

![Formatos de tela cheia](formatos/todos.png)

## Antes de começar

1. Tenha o Holyrics e o **Holyrics Plugin** abertos, com o servidor do plugin iniciado (botão "Start Server").
2. Na janela do plugin, veja o endereço do `view/text2`. Se o OBS estiver no mesmo computador, costuma ser `http://127.0.0.1:4747/view/text2`. Se estiver em outro, use o IP mostrado pelo plugin.

## Deixe o CSS só no OBS

O CSS pode ficar em dois lugares: no Holyrics Plugin ("Custom CSS") ou na fonte do OBS ("CSS personalizado"). Os dois se somam e, se tiverem modelos diferentes, o visual se mistura.

**Recomendação: use só o OBS.** Assim cada fonte pode ter um modelo diferente, e você troca o visual sem abrir o plugin.

1. Primeiro configure a legenda no OBS, como mostrado abaixo, e confira na tela.
2. Depois, no Holyrics Plugin, abra "Custom CSS" > `view/text2`, guarde uma cópia do que estiver lá, apague tudo e salve.

## Como usar uma legenda

1. Escolha um modelo nas tabelas abaixo e copie todo o conteúdo do arquivo `.css`.
2. No OBS, adicione uma fonte **Navegador**.
3. Em **URL**, coloque o endereço do `view/text2`.
4. Ajuste o tamanho conforme o tipo do modelo:

   | Tipo | Largura x altura | Posição na cena |
   |---|---|---|
   | Formatos | 1920 x 1080 | cobrindo a tela toda |
   | Caixas | 1300 x 200 | na parte de baixo, ampliada até a largura da tela |

5. Em **CSS personalizado**, cole o modelo. Pode manter a linha `body { ... }` que o OBS já traz.
6. Projete uma música ou um versículo no Holyrics para ver o resultado. Sem nada projetado, a fonte fica transparente.

Se a tela não atualizar, abra as propriedades da fonte e clique em **Atualizar cache da página atual**.

### Formatos (1920 x 1080)

| Modelo | Como é | Arquivos |
|---|---|---|
| **01 · Degradê inferior** | Preto na borda de baixo, some na metade da tela. Texto nos 35% de baixo. | [CSS](formatos/01-degrade-inferior.css) · [foto](formatos/01-degrade-inferior.png) |
| **02 · Degradê lateral** | Preto na borda esquerda, some no meio da tela. Texto grande à esquerda. | [CSS](formatos/02-degrade-lateral.css) · [foto](formatos/02-degrade-lateral.png) |
| **03 · Tarja no rodapé** | Faixa sólida de ponta a ponta, encostada na borda de baixo. | [CSS](formatos/03-tarja-rodape.css) · [foto](formatos/03-tarja-rodape.png) |
| **04 · Ficha** | Referência num bloco à esquerda, texto ao lado, no canto inferior. | [CSS](formatos/04-ficha.css) · [foto](formatos/04-ficha.png) |
| **05 · Tela cheia** | Escurece a imagem toda e centraliza o texto grande, para leitura. | [CSS](formatos/05-tela-cheia.css) · [foto](formatos/05-tela-cheia.png) |
| **06 · Painel lateral** | Coluna sólida na direita, da altura da tela. | [CSS](formatos/06-painel-lateral.css) · [foto](formatos/06-painel-lateral.png) |
| **07 · Tarja por linha** | Cada linha ganha a própria tarja, do tamanho do texto. | [CSS](formatos/07-tarja-por-linha.css) · [foto](formatos/07-tarja-por-linha.png) |
| **08 · Faixa no topo** | Faixa de ponta a ponta encostada na borda de cima; libera a parte de baixo. | [CSS](formatos/08-topo.css) · [foto](formatos/08-topo.png) |
| **09 · Cartão flutuante** | Cartão branco centralizado, com a referência presa na borda. | [CSS](formatos/09-cartao-flutuante.css) · [foto](formatos/09-cartao-flutuante.png) |
| **10 · Cinema** | Barras pretas em cima e embaixo, como filme. A referência fica na barra de cima. | [CSS](formatos/10-cinema.css) · [foto](formatos/10-cinema.png) |

### Caixas (1300 x 200)

| Modelo | Como é | Arquivos |
|---|---|---|
| **01 · Clássica escura** | Caixa preta translúcida com etiqueta laranja. | [CSS](caixas/01-classica-escura.css) · [foto](caixas/01-classica-escura.png) |
| **02 · Clara** | Caixa branca com texto escuro e referência azul. | [CSS](caixas/02-clara.css) · [foto](caixas/02-clara.png) |
| **03 · Telejornal** | Azul-marinho com barra dourada e texto à esquerda. | [CSS](caixas/03-telejornal.css) · [foto](caixas/03-telejornal.png) |
| **04 · Só contorno** | Sem caixa: texto branco com contorno preto. | [CSS](caixas/04-so-contorno.css) · [foto](caixas/04-so-contorno.png) |
| **05 · Faixa esfumada** | Faixa preta que se desfaz nas laterais. | [CSS](caixas/05-faixa-esfumada.css) · [foto](caixas/05-faixa-esfumada.png) |
| **06 · Sob medida** | Caixa arredondada, da largura do texto. | [CSS](caixas/06-sob-medida.css) · [foto](caixas/06-sob-medida.png) |
| **07 · Azul vivo** | Degradê azul com etiqueta branca. | [CSS](caixas/07-azul-vivo.css) · [foto](caixas/07-azul-vivo.png) |
| **08 · Linhas douradas** | Caixa escura com filetes dourados e letra clássica. | [CSS](caixas/08-linhas-douradas.css) · [foto](caixas/08-linhas-douradas.png) |
| **09 · Vinho** | Fundo vinho, letra clássica cor de creme. | [CSS](caixas/09-vinho.css) · [foto](caixas/09-vinho.png) |
| **10 · Moldura** | Fundo escuro com moldura branca fina. | [CSS](caixas/10-moldura.css) · [foto](caixas/10-moldura.png) |

![Caixas](caixas/todos.png)

## Dicas para o OBS

- **Mesma legenda em várias cenas:** copie a fonte e use **Colar (Referência)**. Ao editar uma, todas mudam.
- **Vários modelos para comparar:** crie uma fonte para cada um, deixe todos os olhos fechados e abra um por vez. Marque "Desligar fonte quando não visível" para não pesar no computador.
- **Letra maior ou menor:** nos formatos, mude o número em `font-size: min(1em, 60px)`. Se o texto for longo, ele diminui sozinho para caber.

## Aviso automático em imagem

O arquivo [`aviso-automatico.html`](aviso/aviso-automatico.html) mostra a imagem projetada no Holyrics em um espaço da tela, por exemplo ao lado do púlpito. Ele remove as faixas pretas que o Holyrics coloca e usa o maior tamanho que couber, sem cortar.

![Aviso em quatro proporções](aviso/aviso-automatico.png)

### No Holyrics

Abra **Configurações de exibição** (*Display settings*), aba **HTML 3**, e marque só **Imagem** (*Image*). Deixe letra, Bíblia e texto desmarcados.

### No OBS

1. Baixe o `aviso-automatico.html` para o computador onde está o OBS.
2. Adicione uma fonte **Navegador** e deixe **"Arquivo local" desmarcado**.
3. Em **URL**, escreva o endereço do arquivo começando com `file:///`:
   - Windows: `file:///C:/holyrics/aviso-automatico.html`
   - Linux: `file:///home/usuario/aviso-automatico.html`
4. Em largura e altura, coloque o tamanho do espaço reservado para avisos, por exemplo 800 x 930.
5. Posicione a fonte na cena e projete uma imagem no Holyrics.

> **Por que não usar "Arquivo local"?** Com essa opção, o OBS 33 bloqueia a consulta ao Holyrics, e o aviso não aparece.

### Ajustes

Abra o arquivo em um editor de texto:

- **Holyrics em outro computador:** em `const HOLYRICS`, troque `127.0.0.1` pelo IP dele.
- **Borda, cantos e margem:** mude `--borda`, `--cantos` e `--margem`, no começo do arquivo.

O aviso não precisa de CSS no OBS nem no Holyrics.

## Problemas comuns

| O que acontece | O que verificar |
|---|---|
| A legenda não aparece | O plugin está com o servidor iniciado? Há algo projetado? |
| O visual sai misturado | Há CSS no Holyrics e no OBS ao mesmo tempo. Deixe só no OBS. |
| O texto fica muito pequeno ou fora do lugar | Confira se o tamanho da fonte do OBS é o do tipo de modelo. |
| O aviso não aparece | "Imagem" está marcada na HTML 3? "Arquivo local" está desmarcado? |
| O aviso perde a borda preta da imagem | Bordas totalmente pretas são tratadas como as faixas do Holyrics. |

## Testado com

Holyrics 2.30.0 e OBS Studio 33.0.3 no Linux. As fotos são ilustrativas, feitas com a página do plugin sobre um cenário desenhado.

Projeto independente, sem vínculo com o Holyrics ou o OBS Studio.

## Licença

[MIT](LICENSE): pode usar, alterar e compartilhar.
