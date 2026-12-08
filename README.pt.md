# ArcadELEC

Um fliperama para TV boxes Amlogic com CoreELEC: você caminha entre as máquinas sobre as vigas,
para na frente de uma e joga.

**Site:** https://demoniodeb.github.io/ArcadELEC/pt/ · [English](README.md) · [Español](README.es.md)

> **A primeira versão para baixar está sendo preparada.** Estas instruções explicam como ela
> vai ser usada.

## O que você precisa

- Uma TV box Amlogic que funcione com CoreELEC.
- Um cartão microSD de 16 GB ou mais.
- Um controle USB: gamepad ou painel de fliperama.
- Os seus jogos (o fliperama não vem com jogos).

## 1. Baixe

Entre em [**Releases**](https://github.com/demonioDeb/ArcadELEC/releases) e baixe a imagem da sua TV box.

## 2. Grave no cartão

1. Instale o [balenaEtcher](https://etcher.balena.io) no seu PC.
2. Escolha a imagem que você baixou, escolha o cartão e aperte **Flash**.

## 3. Ligue a TV box

1. Com a TV box desligada, coloque o cartão e ligue.
2. A primeira inicialização leva alguns minutos. No fim, o fliperama aparece.

Se a sua TV box inicia no Android, veja em [coreelec.org](https://coreelec.org) como iniciar o
CoreELEC pelo cartão.

## 4. Configure o seu controle

Os controles de Xbox e PlayStation funcionam sozinhos. Para qualquer outro:

1. Aperte **START** para abrir o menu.
2. Entre em **AJUSTES › CONTROLES › CONFIGURAR CONTROL** (Configurações › Controles › Configurar controle).
3. Aperte cada botão que a tela pedir.

A mesma configuração vale para o fliperama e para os jogos.

## 5. Coloque os seus jogos

Copie os seus arquivos **.zip** (versão FinalBurn Neo) para a pasta do sistema dentro de `roms`,
por exemplo `roms/cps2/` ou `roms/neogeo/`. Depois, no menu: **APAGAR Y REINICIAR › REINICIAR EL
ARCADE** (Desligar › Reiniciar o fliperama), e eles aparecem como máquinas.

> Copiar os jogos do PC pela rede ou por um pendrive chega com a primeira versão.

Use só jogos que você tem o direito de usar.

## Como jogar

| | |
|---|---|
| **Alavanca** | Caminhar e subir escadas |
| **Para cima** na frente de uma máquina | Abrir a placa dela |
| **Botão 1** | Entrar no sistema / jogar |
| **Botão 2** | Fechar a placa ou a lista |
| **Botão 3** | Lista de jogos (a partir de uma placa) |
| **Botão 4** | Mostrar os nomes (na lista: favorito) |
| **START** | Menu |
| **A porta** | Voltar ao salão principal |

**Dentro de um jogo:** COIN dá créditos e START começa. Para sair do jogo, segure **START + COIN**
por um segundo.

Por enquanto os menus do fliperama estão em espanhol; outros idiomas estão a caminho.

## Créditos

- **DKAFE**, de Jon Wilson (10yard): o frontend em que se baseia. https://github.com/10yard/dkafe
- **FinalBurn Neo**, da equipe do FBNeo: o emulador (uso pessoal, não comercial). https://github.com/finalburnneo/FBNeo
- **CoreELEC**: o sistema da TV box. https://coreelec.org
- **Arcade-History**: a história de cada jogo. https://www.arcade-history.com
- **pygame** e **SDL**. https://www.pygame.org · https://www.libsdl.org
- **Press Start 2P** (CodeMan38) e **tom-thumb** (Robey Pointer): as fontes.

ArcadELEC não tem vínculo com nenhum destes projetos. Progresso: [CHANGELOG.pt.md](CHANGELOG.pt.md)
