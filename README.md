# Corte na batida 🎬

Skill para **Claude** e **ChatGPT** que monta sozinha o Reel de academia "corte na batida". Você grava, joga os vídeos no chat e recebe o vídeo pronto, sem abrir o CapCut.

- Vários ângulos de 3 exercícios, cortados **no beat**
- **Telas pretas** com o áudio cortando junto
- Closes do seu rosto
- Final: você faz um gesto na câmera (chute, arremesso, soco, estalo…), a imagem **congela**, a tela treme e a sua imagem (logo, Strava, @) **sai do gesto e cresce na tela**

Vertical 1080×1920, ~11 s, pronto para Reels e TikTok.

## 1. Grave (5 minutos)

Peça para um amigo te filmar, com o celular em pé, em 1080p:

1. **3 exercícios**, 20–30 s cada. Você fica no lugar e o amigo **anda em volta** filmando de vários ângulos.
2. **1 close do seu rosto**, de 5–10 s.
3. **1 cena final**: um gesto forte na direção da câmera, **o que você quiser**: chute, arremesso, soco, tapa na lente, apontar, estalar os dedos…

Separe também:

4. **A imagem do final**: a sua logo, um print do Strava com o resultado do treino, o seu @…

**Não precisa cortar nem editar nada**, e não precisa baixar música. O vídeo sai mudo e você coloca o som na hora de postar (passo 4).

> **📱 Pelo celular:** o Claude aceita até 30 MB por arquivo. Gravando em **1080p 30fps**, 20–25 s ficam abaixo disso.

Guia completo: [`GRAVACAO.md`](plugins/corte-na-batida/skills/corte-na-batida/GRAVACAO.md)

## 2. Instale a skill

### App do Claude ou claude.ai (sem baixar nada)
1. Em **Configurações → Capacidades**, ative **Executar código e criar arquivos**. A skill precisa disso para editar o vídeo.
2. Em **Personalizar → Plugins**, toque em **Adicionar** → **Adicionar marketplace** e cole:
   ```
   marcosfilho/corte-na-batida
   ```
3. Instale o plugin **corte-na-batida**. Pronto: a skill aparece em **Personalizar → Skills**.

Quando eu atualizar a skill aqui no GitHub, o Claude sincroniza sozinho.

> Plugins podem exigir plano pago. Se essa opção não aparecer na tua conta, use o zip: baixe **[corte-na-batida.zip](https://github.com/marcosfilho/corte-na-batida/releases/latest/download/corte-na-batida.zip)** e envie em **Personalizar → Skills → + → Enviar skill**.
>
> Os nomes dos menus podem mudar um pouco entre versões. Se não achar no celular, faça uma vez pelo claude.ai no navegador: fica na tua conta e aparece no app também.

### Claude Code (computador)
```
/plugin marketplace add marcosfilho/corte-na-batida
/plugin install corte-na-batida@corte-na-batida
```
Ou em um passo (Claude Code 2.1.275+):
```
/plugin install corte-na-batida --marketplace marcosfilho/corte-na-batida
```
Precisa de **ffmpeg** (`brew install ffmpeg` no Mac, `sudo apt install ffmpeg` no Linux) e Python 3.

### ChatGPT
Siga [`chatgpt/COMO_USAR.md`](chatgpt/COMO_USAR.md): você cria um GPT, cola as instruções e sobe os scripts.

## 3. Use

Mande os vídeos e a imagem no chat e escreva:

> **Faz o corte na batida com esses vídeos. No final, usa essa imagem.**

O assistente olha os vídeos, escolhe os melhores momentos de cada ângulo, acha o pico do teu gesto e te devolve o vídeo.

**Não gostou de alguma coisa? Conversa com ele.** É só pedir no mesmo chat: "menos cortes", "troca o 2º exercício por outro ângulo", "a imagem tem que sair da minha mão", "acelera a corrida", "imagem maior". Ele refaz.

## 4. Poste com a música

1. No Instagram, abra o [Reel original do trend](https://www.instagram.com/reel/DfpNJX4hEu_/).
2. Toque no **nome do áudio** e depois em **"Usar áudio"**.
3. Escolha o seu vídeo. Ele já começa no tempo certo, então não mexa no início.
4. Poste. 🎵

A música é **"Class-Sikh Maut, Vol. II"**, de Prabh Deep, Seedhe Maut e Sez on the Beat. Usando o áudio pelo Instagram, a licença fica por conta da plataforma.

**Facebook:** ao postar no Instagram, ative **"Compartilhar no Facebook"**. O Reel vai junto, já com o áudio.

**TikTok:**
1. Procure um vídeo desse trend no TikTok e toque no **som** dele, depois em **"Usar este som"**. Assim vem a versão já cortada, com os silêncios.
2. Se não achar, procure a música **"Class-Sikh Maut Vol. II"** na biblioteca do TikTok. Ela vem inteira, sem os cortes de silêncio, então as telas pretas vão tocar com música. Ajuste o começo no botão de cortar o som até a batida encaixar.

Evite postar o vídeo já com a música colada: o TikTok e o Facebook podem silenciar o vídeo por direito autoral.

---

## Como funciona (para curiosos)

| Arquivo | O que faz |
|---|---|
| `scripts/folhas.py` | Cria miniaturas com o tempo para a IA "ver" os vídeos |
| `scripts/gerar_plano.py` | Encaixa os momentos escolhidos na linha do tempo do trend |
| `scripts/montar.py` | Renderiza tudo com ffmpeg: cortes, swipe, telas pretas, freeze, imagem crescendo |
| `scripts/card_resultado.py` | Cria um card com números (distância, ritmo, tempo…) se você não tiver imagem |
| `LINHA_DO_TEMPO.md` | Segundo a segundo do que entra onde |

Só precisa de Python 3 e ffmpeg, sem nenhuma biblioteca extra.

## Créditos

A edição foi inspirada no trend de um Reel original ([link](https://www.instagram.com/reel/DfpNJX4hEu_/)). A música é "Class-Sikh Maut, Vol. II", de Prabh Deep, Seedhe Maut e Sez on the Beat. Ela **não está neste repositório**: o som entra pelo "Usar áudio" do Instagram.
