# ❓ Perguntas do Quiz - Protocolo MQTT

Documento com as questões desenvolvidas para a gamificação na plataforma Wayground.

---

### 1. Qual é a principal vantagem do protocolo MQTT em relação ao HTTP no contexto da Internet das Coisas (IoT)?

- A) O MQTT permite navegar em sites mais rápido.
- **B) O MQTT é ultraleve, economizando bateria e memória de dispositivos simples.** *(CORRETA)*
- C) O MQTT não precisa de conexão com a internet para enviar dados.
- D) O MQTT só funciona em computadores de alto desempenho.

- **Onde está nos Slides:** **Slide 1: "Por Que o MQTT é o Padrão Ouro?"** — *Bloco 01: O Casamento Perfeito*.
- **Justificativa** O HTTP tradicional é um protocolo pesado para páginas web. O MQTT garante conexões rápidas, estáveis e com consumo mínimo de bateria, tornando-se o padrão-ouro para IoT.

---

### 2. No protocolo MQTT, qual é a função principal do Broker?

- A) Transmitir sinal de Wi-Fi para a casa inteira.
- B) Aumentar a velocidade da bateria dos dispositivos.
- **C) Atuar como um servidor intermediário que recebe e entrega as mensagens.** *(CORRETA)*
- D) Bloquear a conexão de dispositivos que usam assistentes virtuais.

- **Onde está nos Slides:** **Slide 1: "Por Que o MQTT é o Padrão Ouro?"** — *Conceito de arquitetura da apresentação*.
- **Justificativa** O Broker atua como o servidor intermediário central. Os dispositivos não conversam direto entre si; o transmissor envia os comandos ao Broker, que repassa aos dispositivos cadastrados sem sobrecarregar a rede Wi-Fi.

---

### 3. Nas Cidades Inteligentes, por que o MQTT é indispensável para sensores de bueiros e semáforos?

- A) Porque ele substitui a necessidade de usar eletricidade nos aparelhos.
- B) Porque ele impede automaticamente que os carros passem no sinal vermelho.
- **C) Porque reduz o consumo de dados móveis (3G/4G/5G), viabilizando o projeto.** *(CORRETA)*
- D) Porque ele só funciona se os sensores estiverem debaixo d'água.

- **Onde está nos Slides:** **Slide 2: "Onde Encontramos o MQTT?"** — *Bloco 02: Cidades Inteligentes*.
- **Justificativa** Ele integra sensores de bueiro, semáforos e medidores elétricos enviando dados leves em tempo real, otimizando o tráfego e reduzindo drasticamente os custos com redes móveis.