# Casa digital do idoso · monitoramento sem câmera

Mapa 3D interativo de uma casa onde mora um idoso sozinho. Mostra **onde a pessoa está**, **detecta queda**, faz a **Alexa perguntar se está tudo bem** e **avisa a família no celular**, tudo **sem nenhuma câmera**.

Feito para apresentar a ideia ao cliente final (família, casa de repouso) e para gravar vídeos: abre no navegador, roda sozinho e tem um modo apresentação de 60 segundos.

> **Status:** demonstração visual funcionando. Os sensores e a pessoa são **simulados**. A integração com sensores reais (ESP32 + radar + Home Assistant) é a próxima etapa, descrita em [Como funciona de verdade](#como-funciona-de-verdade).

### ▶ [Veja funcionando no navegador](https://zayaconor.github.io/casa-digital-idoso/)

Abre direto no computador ou no celular, sem instalar nada. Clique em **▶ Apresentação** para ver a história de 60 segundos.

![Casa digital do idoso](docs/img/capa.png)

| A pessoa caminhando | Queda no banheiro | Porta de entrada com sensor |
|---|---|---|
| ![Pessoa](docs/img/pessoa.jpg) | ![Queda](docs/img/queda-banheiro.jpg) | ![Porta](docs/img/porta-entrada.jpg) |

## Como abrir

Online: **https://zayaconor.github.io/casa-digital-idoso/**. Ou baixe o repositório e dê dois cliques em `index.html` (Chrome ou Edge, precisa de internet para carregar o Three.js). Use **F11** para tela cheia.

| Tecla / botão | O que faz |
|---|---|
| **▶ Apresentação** ou **P** | História de ~60 s: dia, madrugada, queda no banheiro, Alexa falando, aviso no celular da família |
| **Equipamentos** | Lista dos equipamentos usados nesta casa |
| **⌚ Com/Sem relógio** | Troca entre a versão com relógio (mostra batimento) e a versão sem nada no corpo |
| **Simular queda** ou **Q** · **"Estou bem"** ou **B** | Testa o alerta |
| Clique num equipamento | Abre a ficha: o que faz e onde fica |
| **H** | Esconde os botões (para gravar a tela) |
| **Editar planta** | Ajusta cômodos, móveis e sensores em JSON (fica salvo no navegador) |

## O que tem no mapa

- **Planta de um apartamento de 2 quartos** com móveis, pisos, portas, janelas e porta de entrada fechada
- **Uma idosa** (óculos, bengala) que anda pela casa passando pelas portas, deixa pegadas e cai de verdade no chão na simulação
- **Sensores:** um por cômodo (sabe onde ela está), **radar de queda** no banheiro e no quarto, **duas Alexas**
- **Casa inteligente:** lâmpadas que acendem sozinhas, luz de caminho até o banheiro, botões SOS, tomada inteligente, sensor de gás e sensor da porta de entrada
- **Painel em letra grande** (pensado para idoso entender): *"✓ Tudo bem · Está na Cozinha · há 3 min"*, batimento na versão com relógio, relógio de hora
- **Alerta de queda:** *"Dona Maria caiu no Banheiro!"*, depois *"A Alexa está perguntando…"* e *"A família foi avisada no celular"*

## Como funciona de verdade

```
 sensor de presença / ESP32 (cada cômodo) ─┐
 radar de queda 60 GHz (banheiro, quarto) ─┼──► Home Assistant ──► Alexa fala: "A senhora está bem?"
 botão SOS · sensor da porta · gás ────────┤    (central)       ├─► app do celular da família (push)
 relógio com batimento (opcional) ─────────┘                    ├─► Telegram (grupo da família)
                                                                └─► ligação automática se ninguém responder
```

- **Sensores:** ESP32 com ESPHome. Sem relógio: radar de presença 24 GHz em cada cômodo. Com relógio: ESP32 sentindo o Bluetooth do relógio (ESPresense)
- **Queda:** radar 60 GHz com detecção de queda (DFRobot C1001 ou Seeed MR60FDA2)
- **Central:** Home Assistant num mini PC ou Home Assistant Green
- **Avisos:** detalhados em [docs/NOTIFICACOES.md](docs/NOTIFICACOES.md): o app que a família usa e a ordem dos avisos
- **Este mapa** pode ser exibido dentro do Home Assistant e receber os dados reais pelas funções `setComodo("Cozinha")` e `queda("Banheiro")`

## Cuidados (honestidade com o cliente)

- **Não é aparelho médico.** É um alarme de segurança. Batimento de relógio é informativo, não diagnóstico (regras da Anvisa)
- **Radares e módulos de rádio** vendidos no Brasil precisam de **homologação da Anatel**
- **LGPD:** localização e queda são dados sensíveis; guardar o mínimo e ter autorização por escrito
- **Alarme falso:** radar de queda precisa ser testado na casa real antes de entregar

## Tecnologias

HTML + JavaScript · [Three.js r128](https://threejs.org/) (3D) · Web Speech API (voz da Alexa na apresentação) · Web Audio (bipes)

## O que pratiquei

- Modelagem 3D com Three.js a partir de uma planta baixa (medidas reais, paredes com vãos de porta e janela)
- Animação de personagem (caminhada, queda), câmera animada e roteiro de apresentação
- Interface pensada para idoso: letra grande, linguagem simples, cores com significado
- Desenho de sistema de segurança residencial: sensores, central e alertas em cascata

## Licença

[MIT](LICENSE)
