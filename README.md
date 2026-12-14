# Mega Man X: Command Mission — Tradução PT-BR (v1.0)

Tradução não oficial, feita de fã para fã, do **Mega Man X: Command Mission** (GameCube, versão americana) para o **português do Brasil**.

| | |
|---|---|
| Versão do patch | 1.0 |
| Jogo base | Mega Man X: Command Mission (USA), código GXRE08 |
| ISO original | `Mega Man X - Command Mission (USA).iso` — 1.459.978.240 bytes |
| MD5 da ISO original | `ddaf03e8bb5b7ca43ae2f2d77087f917` |
| Arquivo do patch | `MMXCM_PTBR_v1.0.xdelta` — 44.158.313 bytes |
| MD5 do patch | `68811a949bcdec2426434588f41d19b0` |
| MD5 da ISO traduzida | `e23e0826311d1466aec89d56876d44a6` |
| Formato | xdelta (VCDIFF) |

---

## AVISO: TRADUÇÃO FEITA COM AUXÍLIO DE INTELIGÊNCIA ARTIFICIAL

Esta tradução foi feita com o auxílio de inteligência artificial (IA). Os textos, os scripts e as imagens foram produzidos com ajuda de IA e revisados e testados tela por tela no emulador.

**Valorize as equipes e os romhackers que traduzem jogos com o próprio esforço, conhecimento e dedicação, sem precisar desse tipo de ferramenta.** O trabalho deles é a base de tudo o que existe na cena de tradução de jogos.

O jogo mostra esse aviso numa tela própria, por 10 segundos, antes da tela da Nintendo.

## ESTE PATCH É GRATUITO E SEMPRE SERÁ

- Não venda este patch nem cópias do jogo modificado.
- Não distribua a ISO, nem original nem traduzida. Distribua só o arquivo `.xdelta`.
- Você precisa ter o seu próprio jogo original.

---

## Como aplicar o patch

Primeiro, confira se a sua ISO é a certa. O MD5 tem que ser `ddaf03e8bb5b7ca43ae2f2d77087f917`. No Windows, dá para ver o MD5 com o 7-Zip (botão direito no arquivo → CRC SHA → \*). Se o MD5 for diferente, o patch não funciona: a ISO tem que ser a cópia completa (1,36 GB), não uma versão comprimida (RVZ, GCZ, NKit).

### Opção 1 — Delta Patcher (Windows, o mais fácil)

1. Baixe o **Delta Patcher** e abra.
2. Em **Original file**, clique na pastinha e escolha a sua `Mega Man X - Command Mission (USA).iso`.
3. Em **XDelta patch**, escolha o `MMXCM_PTBR_v1.0.xdelta`.
4. Clique em **Apply patch**.
5. Quando aparecer a mensagem de sucesso, pronto. O Delta Patcher grava o resultado por cima da ISO escolhida. Se quiser manter a original, faça uma cópia dela antes ou deixe marcada a opção de backup (ícone de engrenagem).

### Opção 2 — xdelta UI (Windows)

1. Abra o **xdelta UI** e vá na aba **Patch**.
2. **Patch**: escolha o `MMXCM_PTBR_v1.0.xdelta`.
3. **Source File**: escolha a ISO original.
4. **Output File**: escreva o nome da ISO nova, por exemplo `Mega Man X - Command Mission (PT-BR).iso`.
5. Clique em **Patch!**.

### Opção 3 — linha de comando (Windows, Linux, macOS)

```
xdelta3 -d -s "Mega Man X - Command Mission (USA).iso" MMXCM_PTBR_v1.0.xdelta "Mega Man X - Command Mission (PT-BR).iso"
```

Depois de aplicar, confira o MD5 da ISO nova: `e23e0826311d1466aec89d56876d44a6`.

### Jogando

- Funciona no Dolphin e no GameCube/Wii com carregador de ISO.
- **Savestates** feitos com a versão em inglês não servem: o código mudou. Comece o jogo do zero ou use o **save do memory card**, que é compatível.
- Para ver o texto com acento corretamente, não use códigos de cheat que mexem em texto ou fonte.

---

## O que foi traduzido

- **Todos os diálogos** dos capítulos 1 a 10, da Central Tower, da Hunter Base, dos NPCs, das lojas e dos eventos.
- **Todas as legendas das cenas**, inclusive as cenas finais e o epílogo.
- **Legendas no vídeo de encerramento** (anime final). No original ele não tem legendas.
- **Menus**: status, equipamento, Force Metal, itens, opções, memory card, figuras, pôsteres, arquivos (Info e História), Jukebox, estatísticas, Centro de Envio e Sala do Céu.
- **Batalha**: comandos, mensagens, nomes de golpes e especiais, telas de Action Trigger ("Pronto / VAI!!", "CARREGUE ENERGIA!!", "TEMPO LIMITE"...), "GOLPE FINAL", resultado e "CUIDADO" antes dos chefes.
- **Ajuda e tutoriais** (textos).
- **Telas de capítulo**, tela de título, "ACESSO", "FIM", "NOVO", "Tempo" do menu do START, janela de Analisar ("Tipo", "Roubar", "Espólio"), rótulo "Figuras", "Sem Slot", selos de estado ("Livre", "Reparo", "ENVIADO", "VOLTOU") e textos da mira do míssil.
- **Créditos finais**: as funções foram traduzidas, os nomes ficaram como no original, e no fim foi incluído "TRADUZIDO POR IMPHOSTIL".
- **Fonte** com todos os acentos do português (á à â ã é ê í ó ô õ ú ç, maiúsculas e minúsculas).

### Escolhas de tradução

- **Nomes próprios ficaram em inglês**: personagens, chefes, locais e fases (Giga City, Central Tower, Hunter Base...), organizações (Rebellion, Resistance, Maverick Hunter) e termos da série (Force Metal, Supra-Force Metal, Reploid, Mechaniloid, Action Trigger, Sub Tank, Zenny, FME).
- Armas e Force Metals com nome de personagem também ficaram iguais (X Buster, Z Saber, X Heart...).
- "Final Strike" virou **Golpe Final**. Itens, armas e golpes genéricos foram traduzidos.
- O menu de game over ficou com "GAME OVER", e o letreiro grande também.

## O que não foi traduzido

- **Imagens do menu de Ajuda**: as capturas de tela usadas nas explicações (cerca de 20) mostram a interface original em inglês. O texto explicativo ao lado está em português.
- **Nomes dos inimigos** (Preon, Mettaur...), mantidos em inglês como os outros nomes próprios.
- **Vídeo de abertura** (op.thp): não tem falas que precisem de legenda.
- O texto de tutorial de teste que existe no disco (kaiwa00) foi traduzido, mas talvez nem apareça no jogo.

## Testes

- Cerca de **21h 50m** de testes no **Dolphin 2609b**.
- Cerca de **18h 19m** de testes num **GameCube** real, com **CubeODE v1.2** e **Swiss versão 0.6** (commit `163f8b1d`, revisão 2119).

## Problemas conhecidos

- **Bugs:** se achar um texto saindo da caixa, uma palavra em inglês ou outro erro, abra uma *issue* com um print da tela e diga em que parte do jogo está.

---

## Créditos

- **Tradução, testes e revisão:** IMPHOSTIL — https://www.youtube.com/@imphostil
- **Assistência de IA:** Claude (Anthropic)
- **Ferramentas:** Python, NumPy, Pillow, pyxdelta; Dolphin (testes); HxD e GIMP (análise)
- **Fonte usada nas imagens:** Saira (SIL Open Font License 1.1)
- **Agradecimento:** a todos os grupos e romhackers que traduzem jogos sem IA. Vocês abriram o caminho.

TRADUZIDO POR IMPHOSTIL · 2026

## Aviso legal

Mega Man X: Command Mission é © CAPCOM. Este é um projeto de fã, sem fins lucrativos e sem ligação com a Capcom ou com a Nintendo. O patch não contém o jogo: ele só funciona sobre uma cópia original, que você deve possuir legalmente. Se você é dono dos direitos e tem alguma objeção, entre em contato pelo canal acima.
