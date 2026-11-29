# Notificações: como a família recebe o aviso

**Resposta curta:** no começo **não precisa criar aplicativo**. O app gratuito do Home Assistant faz o papel do "app da casa", com notificação no celular, botões e o mapa. App próprio, com a sua marca, só vale a pena quando houver vários clientes.

## Canais recomendados

| Canal | Para quê | Observação |
|---|---|---|
| **App Home Assistant** (Android e iPhone) | Aviso principal, com botões *"Estou indo"* e *"Ligar"*; mostra o mapa e o status | Pode tocar mesmo com o celular no silencioso (alerta crítico no iPhone, canal de alarme no Android) |
| **Telegram** (bot no grupo da família) | Segundo canal: todos da família veem e alguém responde *"vou lá"* | Bom para família grande |
| **Ligação automática** (ex.: Twilio) | Se ninguém confirmar o aviso em ~2 min, o sistema **liga** para o filho | Ligação acorda; mensagem às vezes não |
| **Alexa** | Pergunta *"A senhora está bem?"* e avisa em voz alta | Via integração com o Home Assistant ou serviço de rotina (ex.: Voice Monkey) |
| **WhatsApp oficial** (API da Meta) | Para quem só usa WhatsApp | Evitar soluções não oficiais e gratuitas: podem parar de funcionar ou bloquear o número |

## Ordem dos avisos numa queda (cascata)

| Tempo | O que acontece |
|---|---|
| 0 s | Radar detecta a queda. A Alexa pergunta: *"Dona Maria, a senhora está bem? Diga: estou bem."* |
| 30 s sem resposta | Aviso crítico no app da família + mensagem no Telegram: *"⚠️ Dona Maria caiu no banheiro — 03:12"* |
| 2 min sem ninguém confirmar | **Ligação automática** para o primeiro contato |
| 5 min | Liga para o segundo contato (vizinho, outro filho) |
| A qualquer momento | Se ela disser *"estou bem"* ou alguém tocar em **"Estou indo"**, a cascata para |

O botão **SOS** pula direto para a etapa de 30 s. O **sensor da porta** só avisa de madrugada (ex.: entre 23h e 6h).

## Acesso fora de casa

O app precisa falar com a central mesmo com a família longe:

- **Home Assistant Cloud (Nabu Casa):** mais fácil, com assinatura mensal
- **Gratuito:** Tailscale ou Cloudflare Tunnel (dá mais trabalho para configurar, mas não tem mensalidade)

## Quando criar um app próprio

Vale a pena quando:
- houver muitas casas atendidas e fizer sentido ter **uma marca própria** no celular da família
- quiser uma tela simples só com o essencial (o app do Home Assistant tem muitas opções)

Como seria: app em **Flutter** (Android e iPhone com o mesmo código) + **Firebase Cloud Messaging** para as notificações, lendo os dados da central. Precisa de conta de desenvolvedor no Google Play e na App Store.

**Sugestão:** comece com o app do Home Assistant + Telegram. Monte o app próprio depois dos primeiros clientes, usando o que eles pedirem.
