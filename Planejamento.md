## 1. Planejamento: como o robô "pensa"?

Antes de sair conectando fios e apertando parafusos, vale a pena entender o que acontece dentro da "cabeça" do nosso robô. Todo projeto de robótica autônoma se resume a três etapas simples: **sentir, processar e agir**.

* **👀 Sentir (Entrada):** O sensor ultrassônico **HC-SR04** mede a distância até qualquer obstáculo à frente.
* **🧠 Processar (Cérebro):** O **Arduino UNO** recebe essa medida e decide o que fazer. Se o caminho estiver livre (mais de 25 cm), pé na tábua! Se houver algo bloqueando a passagem, ele inicia a manobra de fuga.
* **💪 Agir (Saída):** O Arduino é muito inteligente, mas não tem força elétrica para girar motores sozinho sem fritar suas portas. Por isso, usamos o circuito integrado **L293D** (Ponte H) como um "músculo" intermediário para controlar a velocidade e o sentido das rodas.

> [!TIP]
> **Dica de ouro:** Antes de encostar em uma chave de fenda, monte e simule todo o circuito gratuitamente no **Tinkercad**. É o melhor jeito de errar sem correr o risco de soltar aquela famosa "fumacinha mágica" dos componentes! 😄


[![Robô NAV - Versão L293D](https://github.com/roboticapratica/robo-nav/blob/main/img/tinkercad.png)](https://www.tinkercad.com/things/700iF4M9QNX-robo-nav-l293n)