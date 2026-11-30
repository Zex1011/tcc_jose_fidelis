# Hardware do TCC

Esta pasta reúne os projetos eletrônicos e os registros de integração física do sistema. O código continua em [FollowBot](../followbot_mvp_audited/followbot_mvp_audited/README.md), e a redação acadêmica em [Documentacao](../Documentacao/).

| Elemento | Papel no sistema | Material disponível |
|---|---|---|
| Raspberry Pi Zero 2 W | Captura, detecção de pessoas e cálculo dos comandos | Integração descrita na documentação do software |
| Câmera CSI, sensor identificado como OV5647 | Aquisição de imagens diretamente no Pi | [Roteiro de câmera e testes](../followbot_mvp_audited/followbot_mvp_audited/INSTALL_TEST.md) |
| Shield Juca / Pi Zero 2 W | Sinais selecionáveis, alimentação e suporte mecânico | [Guia da placa R05](Juca_PiZero2_Shield/README.md) |
| Robô Juca, com placa de controle ESP32-S3 | Recepção dos comandos e acionamento existente dos motores | [Repositório da plataforma Juca](https://github.com/MatheusPinto/Juca); cópia local de consulta em `Juca-main/`, fora do Git deste TCC |

A placa Juca pertence ao projeto de origem da plataforma. A shield Juca/Pi Zero 2 W é a placa adaptadora desta integração, conectada à interface de expansão da Juca. A documentação de origem agora está disponível para consulta; a correspondência da revisão eletrônica com a unidade física utilizada ainda deve ser conferida na montagem.

## Organização das revisões

Cada placa tem uma pasta própria. A revisão de trabalho versionada é a R05. As revisões R02/R04, seus pacotes originais e análises específicas ficam preservados no acervo local e são ignorados pelo Git; não integram a árvore atual em novos clones. Os registros históricos já existentes nos commits anteriores permanecem no histórico do repositório. Gerbers antigos não devem ser tratados como saídas de um CAD modificado.

A [R05](Juca_PiZero2_Shield/R05/README.md) adapta a montagem para o Raspberry com componentes voltados para baixo e CSI oposto a J5. Usa 13 jumpers PTH com capinhas, furos elétricos de 1 mm e novo roteamento. A R04 recebida em 16/11/2026 e a R02 conservam os arquivos originais no acervo local; a R03 não foi recebida. Consulte o README da R05 para o estado das verificações e as pendências de fabricação, montagem e integração UART.
