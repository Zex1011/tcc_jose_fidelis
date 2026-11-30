# TCC — José Henrique Schmitt Fidelis

**Sistema de seguimento de pessoas com visão computacional embarcada no Raspberry Pi Zero 2 W**

Engenharia Eletrônica · IFSC, campus Florianópolis · Orientador: Matheus Leitzke Pinto · Defesa prevista: 2026.

O sistema FollowBot acrescenta visão computacional ao **robô Juca**, plataforma móvel baseada na placa educacional [Juca](https://github.com/MatheusPinto/Juca). O Raspberry Pi Zero 2 W executa a percepção e calcula referências de velocidade; o ESP32-S3 da Juca controla o movimento. A conexão será feita pela interface de expansão da Juca e pela placa adaptadora Juca/Pi Zero 2 W deste TCC.

## Onde trabalhar

| Parte do projeto | Entrada |
|---|---|
| Software FollowBot, instalação e testes | [README do software](followbot_mvp_audited/followbot_mvp_audited/README.md) |
| Hardware e conexão Raspberry–Juca | [Hardware](Hardware/README.md) |
| Texto do TCC em LaTeX | [Documento principal](Documentacao/Doc/doc_latex/monografia.tex) |
| Blocos de escrita e rascunhos | [Pasta de escrita](Documentacao/Doc/blocos_de_escrita/) |
| Diagramas de software e estados previstos | [Guia dos diagramas](Documentacao/diagramas/software_rpi/README.md) |

O código, os textos e o hardware evoluem juntos, mas têm estágios diferentes de validação. A [shield Juca/Pi R05](Hardware/Juca_PiZero2_Shield/R05/README.md) é a revisão em trabalho: Raspberry com componentes voltados para baixo, 13 jumpers PTH com capinhas e furos elétricos de 1 mm. R04 e R02 permanecem no acervo local, fora da árvore versionada atual. Consulte o guia da R05 para o estado das verificações; montagem e integração UART com o carrinho permanecem pendentes de validação física.
