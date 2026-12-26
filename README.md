![Breath of Fire: Dragon Quarter — Tradução PT-BR](imagens/banner.png)

# 🐉 Breath of Fire: Dragon Quarter (PS2) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-PS2-ce181e)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Europa-555)
![Release](https://img.shields.io/github/v/release/dhverso/breath-of-fire-5-ps2-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **Breath of Fire: Dragon Quarter**, o quinto jogo da série (PS2, versão europeia).
**Tradução completa para o português do Brasil**, com história, diálogos, menus, golpes, itens, equipamentos,
monstros, lugares e imagens com texto em português.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a Capcom (veja o aviso legal no
fim desta página).*

> ✅ O jogo inteiro está traduzido. Se achar algum problema, abra uma [issue](../../issues).

## 🖼️ Imagens

| | |
|---|---|
| ![Escolha de idioma](imagens/fotos/07.jpg) | ![Tela inicial](imagens/fotos/01.jpg) |
| Escolha de idioma | Tela inicial |
| ![Loja de armas](imagens/fotos/02.jpg) | ![Luta](imagens/fotos/09.jpg) |
| Loja de armas | Luta |
| ![Colônia das fadas](imagens/fotos/05.jpg) | ![Menu do jogo](imagens/fotos/08.jpg) |
| Colônia das fadas | Menu do jogo |

## 📥 Download

**[⬇️ Baixar a tradução](../../releases/latest)** (página da versão mais recente). Dentro do zip vem o patch (`.xdelta`)
e um guia `LEIA-ME.txt`. Como aplicar: veja **💾 Instalação** abaixo.

## 🎮 O que foi traduzido

- **História, conversas, tutoriais e placas.**
- **Menus, luta, lojas, descrições e avisos.**
- **Itens, equipamentos, golpes, magias, monstros e lugares.**
- **Colônia das fadas**, com as ordens, as salas, os desafios e o jornal.
- **Imagens com texto:** tela de título, escolha de idioma, menus desenhados, painel da luta, vozes e poema das cenas.
- **Legendas do filme do final.**
- **Acentos:** os menus, as falas e as imagens têm as letras acentuadas do português.

### Alguns exemplos

- **Golpes:** *Skullsplit → Racha-Crânio · Brainquake → Treme-Miolo · Circle Stage → Ciranda*
- **Monstros:** *FroGressor → Agressapo · Rustphage → Papa-Ferrugem · Deathcow → Vaca da Morte*
- **Sistemas:** *D-ratio → Índice D · D-counter → Contador D · Save Token → Ficha de Gravação*
- **Os nomes próprios seguem a versão em inglês**, e o japonês serviu de apoio para o sentido das falas.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Nomes próprios (Ryu, Nina, Lin, Bosch…) | São nomes. |
| Siglas do jogo (SOL, PETS) | São a marca do sistema; o significado delas está em português. |
| Logotipo e direitos autorais | Arte e marcas registradas. |
| Vídeo de demonstração, que passa se você ficar parado na tela inicial | As legendas em inglês estão gravadas no próprio vídeo. |
| Texto em japonês do filme do final | Está gravado no vídeo; a legenda em português aparece junto. |

## 💿 O que você precisa

- A sua **própria cópia** do jogo, versão **europeia** de PS2 (SLES-51496), em formato `.iso`. **Este projeto não
  distribui o jogo.** A americana e a japonesa não servem.
- O emulador **[PCSX2](https://pcsx2.net)**. A tradução foi feita e testada em emulador e **não foi testada num PS2 de
  verdade**.

> **Nota:** a versão europeia foi escolhida porque a tradução não cabia na americana. Nela, cada letra com acento ocupa
> espaço demais, e o texto em português passava do limite em alguns trechos. Na europeia coube tudo.

Confira se a sua ISO é a certa (sem modificação):

| | |
|---|---|
| CRC32 | `ED41F743` |
| MD5 | `6f27ef9bf6e954260b270235f767a789` |
| SHA-1 | `8fd1fe95f4eb11c49d48976e2ba52c9422929769` |
| Tamanho | 2.647.851.008 bytes |

## 💾 Instalação

Aplique o `.xdelta` na sua ISO europeia. O resultado é uma ISO nova, do mesmo tamanho; guarde a original.

- **🖥️ No PC:** use o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher): em *Original file* escolha a sua
  ISO, em *XDelta patch* escolha o `.xdelta` e clique em *Apply patch*. Ele grava por cima do arquivo escolhido, então
  **trabalhe numa cópia** da ISO.
- **⌨️ Pela linha de comando:** `xdelta3 -d -s "original.iso" ARQUIVO.xdelta "Breath of Fire Dragon Quarter PT-BR.iso"`
  (troque `ARQUIVO.xdelta` pelo nome do arquivo que veio no zip)
- **🎮 Para jogar em português:** abra a ISO nova no PCSX2. Na abertura, o jogo pergunta o idioma: escolha **PORTUGUÊS**,
  com a bandeira do Brasil. Ele fica no lugar do italiano; os outros idiomas continuam no disco.
- **Para atualizar** a partir de uma versão anterior, aplique o patch novo na **ISO europeia original**, não na já
  traduzida.

## 🔒 Segurança

- Baixe a tradução **só pela página de [Releases](../../releases) deste repositório**.
- Faça backup do seu cartão de memória antes de jogar.
- O programa do jogo (`SLES_514.96`) fica igual ao original: só mudam os arquivos de texto e de imagem.

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O programa diz que o arquivo não confere | A ISO não é a europeia sem modificação, ou já está traduzida. Confira o CRC32 ou o MD5 acima. |
| O jogo está em inglês ou em outro idioma | Escolha **PORTUGUÊS** na tela de idiomas, ao abrir o jogo. |
| Textos em italiano ou letras trocadas | Você carregou um *save state* do emulador. Feche o jogo, abra de novo e continue pelo save do cartão de memória. |
| Travamento ou tela preta | Abra uma issue dizendo onde aconteceu e em qual aparelho ou emulador. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão do patch, o lugar do
jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fontes livres** usadas no banner: Cinzel e Arimo (licença OFL).

**Como foi feita:** a tradução usou ferramentas de IA, com revisão, seguindo o texto em inglês com o japonês de apoio,
com o contexto da história e o jeito de falar de cada personagem. Se achar uma frase estranha, abra uma
[issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **gratuita** e **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Capcom, a Sony ou qualquer outra empresa envolvida no jogo. O projeto não é
  oficial, nem aprovado ou apoiado por elas.
- *Breath of Fire: Dragon Quarter* e todos os nomes, marcas e personagens pertencem aos seus donos (© CAPCOM).
- O pacote contém **só o patch (`.xdelta`)** com as diferenças da tradução e **não funciona sem uma cópia do jogo
  original**. O jogo não é distribuído aqui: não peça nem compartilhe ISOs neste repositório.
- Pode usar e compartilhar o patch à vontade, **de graça**. Ele **não pode ser vendido** nem monetizado. Se alguém cobrou
  por ele, você foi enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
