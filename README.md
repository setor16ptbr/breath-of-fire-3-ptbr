![Breath of Fire III: Despertar — Tradução PT-BR · Setor 16](docs/img/capa.jpg)

# Breath of Fire III: Despertar (PT-BR)

**Despertar** é a tradução completa de **Breath of Fire III** (PlayStation,
Capcom, 1998) para o português do Brasil. Tradução base: **Vantrox** (2019). Finalização:
**Setor 16**.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

O pacote traz o patch em dois formatos (xdelta e PPF 3.0), o `LEIAME.txt`
com todas as instruções e alguns prints. Nenhum arquivo do jogo é
distribuído: você aplica o patch na sua própria imagem do disco.

## O que foi traduzido

- Todo o texto: diálogos, menus, itens, equipamentos, habilidades, monstros,
  descrições e mensagens de batalha.
- Rótulos embutidos no código: comandos de batalha, configuração,
  acampamento, lojas, Vila das Fadas, cassino, pesca e o teclado da tela de
  nome.
- Gráficos com texto: tela-título, APERTE START, FIM DE JOGO, a ficha de
  status (NV/PV/PH), rótulos do mapa e popups de batalha.
- A fonte ganhou á à â ã é ê í ó ô õ ú ç, também em maiúsculas.

O roteiro inteiro foi comparado com o original japonês, e os erros da
versão americana (direções trocadas, dicas erradas, descrições copiadas da
vizinha, nomes trocados) foram corrigidos. As decisões de tradução e as
adaptações estão na seção 5 do [LEIAME.txt](LEIAME.txt).

## Como aplicar

Você precisa da imagem americana **Breath of Fire III (USA) [SLUS-00422]**,
em .bin/.cue com **duas faixas** (dados e áudio). O patch vale só para a
faixa 1, e não é preciso juntar os .bin:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`(Track 1).bin`, 442.938.048 bytes) | `4D5B0D4B` | `5745d9dde965ed0ec673ba071deb762355fa3e1a` |
| Traduzida v1.0 | `DE9DC059` | `026facf9f8f9264d98e6d3b73c4ff8b8b3d5a1ca` |

Aplique o `.xdelta` na faixa 1 com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador), o Delta Patcher ou o `xdelta3`. Também há um `.ppf` para
quem prefere o PPF-O-Matic. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude:** ferramentas e engenharia reversa; tradução e revisão em lotes
  sobre a base do Vantrox, com o inglês e o japonês do disco lado a lado;
  propostas de adaptação.
- **Gemini:** segunda opinião sobre parte dos lotes.
- **Revisão humana (Setor 16):** todas as decisões de adaptação, o
  glossário, a revisão final e os testes no emulador.

A revisão em jogo **não é total**: o jogo ainda não foi zerado com a
tradução. Achou um erro? [Abra uma issue](../../issues) dizendo onde foi e,
se puder, com um print.

## Créditos

- **Setor 16:** direção do projeto, revisão, adaptação e testes.
- **Vantrox:** tradução base (2019). Valeu, Vantrox!
- Agradecimentos: equipe do bof3-decompilation (descompilação e bof3-text),
  Lameguy64 (mkpsxiso), Stenzek e colaboradores (DuckStation).

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE). Breath of
Fire III e todo o seu conteúdo pertencem à Capcom. Esta é uma tradução de
fã, sem fins lucrativos e sem relação com a Capcom.

---

### English

*Despertar* ("Awakening") is a complete Brazilian Portuguese translation of
*Breath of Fire III* (PS1, USA SLUS-00422), built on Vantrox's 2019 partial translation and finished by
Setor 16, with the whole script checked against the original Japanese.
Download the patch (xdelta / PPF) from [Releases](../../releases/latest);
apply it to Track 1 of the USA 2-track dump (CRC32 `4D5B0D4B`). Made with AI
assistance (Claude for tools, translation and review batches; Gemini for a
second-opinion review) under human direction and review; the in-game review
is not complete yet. No game data is included.
