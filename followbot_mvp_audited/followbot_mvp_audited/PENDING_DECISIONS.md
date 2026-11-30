# Decisões pendentes, decisões fechadas e riscos técnicos

Esta lista foi atualizada após a revisão de instalação e após a consolidação das decisões de hardware já tomadas. Itens marcados como **RESOLVIDO** não devem voltar a ser tratados como incógnitas arquiteturais; podem continuar exigindo calibração ou integração.

## 1. Computador embarcado — RESOLVIDO

Hardware-alvo do MVP:

```text
Raspberry Pi Zero 2
```

A viabilidade do detector continua dependente de benchmark no equipamento real.

## 2. Sistema operacional e arquitetura — PENDENTE

Ainda definir no Raspberry:

- versão exata do Raspberry Pi OS;
- 32 ou 64 bits;
- versão efetiva do Python no dispositivo;
- compatibilidade das wheels/dependências da IA.

O projeto de software exige atualmente Python 3.11+.

## 3. Câmera — PENDENTE CRÍTICO

A câmera disponível possui a marcação `UC436`, mas ainda não está confirmado se esse é o modelo comercial/controlador.

Precisamos determinar:

- se é Raspberry Camera/libcamera ou USB/UVC;
- campo de visão;
- orientação/montagem;
- resolução útil;
- comportamento em iluminação real.

O backend atual `Picamera2Camera` só deve ser usado se o hardware for compatível. Se a UC436 for USB/UVC, implementar backend OpenCV/V4L2 mantendo a interface `Camera`.

## 4. Microcontrolador — RESOLVIDO

```text
ESP32
```

Os exemplos atuais usam USB/Serial. A revisão de trabalho da shield Juca/Pi,
R05, prevê UART pelo header do Raspberry com as capinhas de JP3/JP4 instaladas.
O mapeamento recebido identifica ESP32-S3, GPIO43/TX e GPIO44/RX; confirmar a
variante e as ligações na Juca instalada. O ESP32 permanece definido;
o transporte físico e sua configuração ainda exigem integração. Em USB,
verificar se abrir a serial provoca reset e qual `startup_delay_s` é adequado;
em UART direta, confirmar os pinos e o comportamento efetivo de inicialização.
Veja a [documentação da R05](../../Hardware/Juca_PiZero2_Shield/R05/README.md).

## 5. Tipo de locomoção — RESOLVIDO

Carrinho com:

```text
duas rodas motrizes + um ponto/roda de apoio
```

A cinemática é compatível com acionamento diferencial.

## 6. Semântica de `v` e `w` — CONTRATO MICRO-ROS DEFINIDO

Contrato da Juca definido em **30/11/2026**:

```text
cmd_vel — geometry_msgs/msg/Twist
msg.linear.x = v em m/s
msg.angular.z = w em rad/s
```

No namespace raiz, o tópico é `/cmd_vel`. As referências solicitadas não são
velocidades medidas. O controlador e os perfis anteriores usam ganhos e limites
ainda não calibrados; adequá-los às unidades físicas continua pendente.

Também permanecem pendentes a conferência dos sinais e limites físicos, QoS,
cadência de comandos, watchdog e retorno do firmware, além da integração ao
orquestrador. Publicação local não representa ACK. Veja [MICRO_ROS.md](docs/MICRO_ROS.md).

## 7. Encoders — FORA DO REQUISITO ATUAL

O MVP será validado inicialmente em **malha aberta**. Encoders não são requisito atual.

Se futuramente forem adicionados, o ESP32 poderá fechar a malha de velocidade local sem alterar o pipeline visual do Raspberry.

## 8. Motores e driver — INTEGRAÇÃO PENDENTE, HARDWARE FORA DO ESCOPO

O carrinho já possui sistema de motores configurado e os detalhes elétricos/mecânicos não fazem parte do escopo desta implementação.

A pendência de software é integrar:

```cpp
applyVelocityReference(linear, angular)
```

com a interface de acionamento já existente no ESP32/carrinho e calibrar a resposta em malha aberta.

## 9. Viabilidade do YOLO no Raspberry real

Implementação atual:

```text
YOLO26n / NCNN / imgsz=320
```

Isso precisa ser validado em termos de:

- RAM máxima;
- tempo médio de inferência;
- p95/p99 de inferência;
- temperatura;
- estabilidade por execução longa;
- precisão em pessoas pequenas;
- impacto de `imgsz=256`, `320`, `416` etc.

Se o wrapper Python/Ultralytics consumir memória ou tempo demais, próxima alternativa arquitetural:

```text
manter Detector interface
substituir implementação por NCNN nativo em C++
```

## 10. Frequência mínima de controle — META INICIAL DEFINIDA

O loop não possui período fixo. A meta inicial é sustentar **aproximadamente 1 ciclo por segundo ou mais** no Raspberry Pi Zero 2.

Precisamos medir:

```text
Hz efetivo = 1 / cycle_time
```

Depois determinar experimentalmente se o carrinho responde de modo suave e seguro nessa frequência.

Se o tempo de inferência dominar e a frequência for insuficiente, aí sim considerar:

- resolução menor;
- modelo diferente;
- C++;
- pipeline assíncrono;
- acelerador externo;
- outra placa.

## 11. Watchdog do ESP

O exemplo usa 2000 ms apenas como placeholder.

Regra futura recomendada:

```text
watchdog > p99 do tempo normal de ciclo + margem
```

mas ainda curto o bastante para interromper movimento rapidamente numa falha.

## 12. Ganhos do controle

Todos estes valores são iniciais:

```text
desired_height_ratio
kp_linear
kp_angular
max_linear
max_angular
deadbands
turn slowdown
```

Precisam de calibração em ambiente controlado.

## 13. Relação bbox-distância

Usar altura da bbox é apenas uma aproximação.

Varia com:

- altura da pessoa;
- postura;
- inclinação da câmera;
- oclusão;
- crop do detector;
- FOV da lente.

Nesta fase o objetivo é manter **distância visual**, não medir metros.

## 14. Troca indevida de pessoa

O tracker por centro mais próximo falhará em cenários como:

- duas pessoas se cruzando;
- alvo temporariamente ocluído;
- movimentos rápidos;
- entrada de outra pessoa próxima.

A hipótese atual deve ser testada antes de adotar ByteTrack/BoT-SORT/re-identificação ou outro método mais complexo.

## 15. Estratégia de aquisição inicial

A configuração usa `first`, mas a ordem das detecções não deve ser tratada como semântica forte.

Alternativas já suportadas:

- maior bbox;
- maior confiança;
- mais central.

Para um produto final seria interessante uma seleção explícita do usuário ou identificação mais robusta.

## 16. Reaquisição

Hoje:

```text
alvo desaparece -> STOP
mantém bbox anterior por N frames
se reaparece perto -> reacquire
após N falhas -> esquece alvo
```

**Comportamento previsto confirmado em 26/10/2026; implementação pendente:** incluir busca por rotação lenta e limitada, orientada pela tendência horizontal das últimas detecções válidas. Se o tempo de busca expirar ou não houver direção confiável, solicitar STOP, continuar observando e permitir nova seleção, sem exigir reinício pelo usuário. O código atual descrito acima ainda não implementa essa busca.

O tempo máximo, a velocidade de giro e os critérios de perda, tendência e recuperação permanecem a definir na metodologia. A especificação e o diagrama estão no [guia de diagramas do RPi](../../Documentacao/diagramas/software_rpi/README.md).

## 17. Obstáculos — risco crítico

Seguir uma pessoa visualmente **não equivale a navegar com segurança**.

A câmera pode ordenar avanço mesmo havendo:

- parede baixa;
- cadeira;
- degrau;
- animal;
- objeto fora da região da pessoa.

Para testes reais no chão deve haver no mínimo uma estratégia independente de parada/colisão. Sensores de proximidade, bumper físico ou outro mecanismo devem ser considerados antes de velocidades relevantes.

## 18. Parada física

Considerar um botão físico ou chave de corte de motores durante desenvolvimento.

Software não deve ser a única forma de interromper o protótipo.

## 19. Bluetooth para logs

Primeiro decidir o receptor:

- Android;
- notebook Linux/Windows;
- outro dispositivo.

Depois escolher:

### BLE GATT

Bom para telemetria estruturada e compatibilidade moderna, mas exige serviço/característica e gerenciamento de conexão.

### RFCOMM / SPP

Mais parecido com uma serial de texto e simples de visualizar em terminais compatíveis, porém o suporte do cliente varia.

O Raspberry sem sufixo `W` não possui wireless onboard; Zero W/Zero 2 W possuem Bluetooth.

## 20. Política de logs e imagens

A versão atual registra metadados das detecções, **não salva os frames**.

Se futuramente imagens forem persistidas para análise, definir:

- consentimento;
- retenção;
- anonimização;
- armazenamento;
- descarte.

Isso é particularmente relevante para um trabalho acadêmico envolvendo imagens de pessoas.

## 21. Shield Juca / Raspberry Pi Zero 2 W — R05 EM REVISÃO; INTEGRAÇÃO PENDENTE

A [R05](../../Hardware/Juca_PiZero2_Shield/R05/README.md) é a revisão de trabalho:
Raspberry com a face dos componentes voltada para a shield e 13 jumpers PTH
com capinhas removíveis, inicialmente abertos. R02 e R04 permanecem no acervo
histórico local, fora da árvore versionada atual. O GND é permanente por trilhas/vias, sem o JW3 usado na R02.
Confirmar o esquema/revisão da Juca, alimentação de 5 V e convivência com USB,
conectores, espaçadores e fabricação/continuidade elétrica das vias. A nova
montagem exige conferir a folga em altura entre o Pi e o fixador H3. As linhas
adicionais dependem da variante do ESP32-S3 e não devem ser habilitadas sem uso
definido; permanecem as [restrições elétricas consolidadas na revisão da R05](../../Hardware/Juca_PiZero2_Shield/R05/documentacao/REVISAO_ELETRICA_E_LAYOUT.md).

Para o software, conferir o mapeamento recebido e a UART real, fechar JP3/JP4
com as capinhas para comandos e ACK, integrar o acionamento e a parada do
firmware existente e validar STOP/ACK antes de movimento. Os relatórios
recebidos da R04 não validam a montagem ou a fabricação da R05.
