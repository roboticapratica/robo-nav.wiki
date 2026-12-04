# 🦇 Robô NAV - Instalação e Teste do Sensor HC-SR04

Nesta etapa, vamos dar "visão" ao robô. Antes de ligar os motores, faremos a conexão apenas do sensor ultrassônico **HC-SR04**, prepararemos a distribuição de energia de **5V** na mini protoboard e validaremos as leituras com um código de teste.

---

## 🧠 Como o sensor HC-SR04 funciona?

O HC-SR04 funciona como o sonar de um morcego (ecolocalização):
1. **Emissão (`TRIG`):** Um dos "olhos" (transdutor *T* ) dispara um pulso sonoro de alta frequência, inaudível para humanos.
2. **Reflexão:** Se houver um obstáculo à frente, essa onda sonora bate no objeto e volta em forma de eco.
3. **Recepção (`ECHO`):** O segundo "olho" (transdutor *R* ) capta o retorno do som.

O Arduino mede o tempo exato entre o envio e o retorno do sinal e, usando a velocidade do som, calcula a distância até o obstáculo em centímetros.

![hc-sr04](https://github.com/roboticapratica/robo-nav/blob/main/img/hc-sr04.png)

---

## 🔌 Esquema de Ligação

Observe que o pino **5V** do Arduino vai primeiro para a mini protoboard. Fazemos isso para criar um pequeno barramento de distribuição, já que na próxima etapa precisaremos alimentar também a ponte H **L293D** com 5V.

![hc-sr04](https://github.com/roboticapratica/robo-nav/blob/main/img/sensor.png)

### Tabela de conexões

| Pino do HC-SR04 | Onde conectar | Função |
| :--- | :--- | :--- |
| **VCC** | Barramento **5V** na mini protoboard | Alimentação positiva do sensor |
| **GND** | Pino **GND** do Arduino *(próximo ao pino 13)* | Referência negativa (Terra) |
| **TRIG** | Pino Digital **12** do Arduino | Dispara o pulso ultrassônico |
| **ECHO** | Pino Digital **11** do Arduino | Recebe o retorno do sinal |

> **📌 Nota sobre a mini protoboard:** Conecte um jumper do pino **5V** do Arduino até uma das colunas da mini protoboard. Em seguida, ligue o pino **VCC** do sensor na mesma coluna (mesma trilha vertical) para compartilhar essa energia.

---

## 🛠️ Montagem na Bancada

Com os componentes já fixados no chassi, faça a passagem dos cabos com atenção:

![hc-sr04](https://github.com/roboticapratica/robo-nav/blob/main/img/sonarchassi.jpg)

### 💡 Dicas de montagem e prevenção de erros:
* **Use jumpers Macho-Fêmea:** Como o sensor HC-SR04 possui pinos machos expostos, utilize cabos com ponta fêmea para encaixar diretamente neles sem precisar soldar.
* **Não inverta `VCC` e `GND`:** Ligar a alimentação invertida faz o sensor aquecer imediatamente e pode queimar o componente. Confira a serigrafia escrita na própria placa do sensor antes de ligar o cabo USB.
* **Não confunda `TRIG` e `ECHO`:** Se esses dois fios forem invertidos, o sensor não quebrará, mas o código retornará sempre distância `0` ou leituras travadas.
* **Fios bem acomodados:** Passe os jumpers por baixo ou pelas laterais do sensor para que nenhum fio fique na frente dos cilindros metálicos (isso causaria leituras falsas de obstáculos).
* **Alimentação via USB:** Para testar apenas o sensor neste momento, a energia do cabo USB conectado ao computador já é suficiente (não é necessário ligar as baterias ainda).

### ✅ Checklist de Ligações (Antes de conectar o cabo USB)
Confira a fiação antes de energizar a placa:
- [ ] O pino **5V** do Arduino está conectado a uma trilha livre da mini protoboard
- [ ] O **VCC** do sensor está na mesma trilha de **5V** da mini protoboard
- [ ] O **GND** do sensor está conectado ao **GND** do Arduino
- [ ] O pino **TRIG** está no pino digital **12** e o **ECHO** no pino **11**
- [ ] Nenhum fio está obstruindo a frente dos transdutores do sensor

---

## 💻 Código de Teste: Validando o Sonar (Etapa 1)

Com as ligações conferidas, vamos carregar um código parcial no Arduino para testar os "olhos" do robô. 

Este código já utiliza a mesma estrutura de variáveis e funções do projeto final, mas substitui o movimento dos motores por um aviso visual no **LED interno da placa (Pino 13)**.

### Lógica deste teste:
* **Caminho livre (`> 25 cm`):** LED apagado.
* **Obstáculo detectado (`<= 25 cm`):** LED aceso.
* **Leitura inválida (`0` ou `> 300 cm`):** LED apagado e aviso no Monitor Serial.

```cpp
/**
  Robô NAV L293D — Etapa 1: Teste do Sensor Ultrassônico (Sonar)
  @author Professor José de Assis
  @link https://github.com

  Lógica de validação:
  LER DISTÂNCIA ->
  OBSTÁCULO (<= 25 cm) : ACENDER LED (Pino 13)
  LIVRE (> 25 cm)      : APAGAR LED
  LEITURA INVÁLIDA     : APAGAR LED + AVISO NO SERIAL
*/

// Sensor ultrassônico
#define pinoEcho 11  // recebe o pulso
#define pinoTrig 12  // envia o pulso

// LED indicador (embutido no Arduino UNO)
#define pinoLed 13

// Variáveis de apoio à lógica principal ============

// Distância mínima para detectar obstáculo (cm)
int distanciaMinima = 25;

// setup
void setup() {
  pinMode(pinoLed, OUTPUT);
  pinMode(pinoTrig, OUTPUT);
  pinMode(pinoEcho, INPUT);
  Serial.begin(9600);
}

// loop
void loop() {
  // Ler distância do sensor
  int distancia = lerDistancia();

  // Validar e mostrar distância no Monitor Serial
  if (distancia > 0) {
    Serial.print("Distância: ");
    Serial.print(distancia);
    Serial.println(" cm");

    // Verificar obstáculo
    if (distancia <= distanciaMinima) {
      digitalWrite(pinoLed, HIGH);  // Acende o LED se houver obstáculo
    } else {
      digitalWrite(pinoLed, LOW);   // Apaga o LED se o caminho estiver livre
    }

  } else {
    Serial.println("Sem leitura válida!");
    digitalWrite(pinoLed, LOW);
  }

  // Intervalo entre medições (evita eco fantasma)
  delay(60);
}

// Função para ler o sensor e retornar a distância em cm
int lerDistancia() {
  // Iniciar o trig desligado
  digitalWrite(pinoTrig, LOW);
  delayMicroseconds(2);

  // Enviar pulso de 10 microsegundos
  digitalWrite(pinoTrig, HIGH);
  delayMicroseconds(10);
  digitalWrite(pinoTrig, LOW);

  // Ler o tempo de duração do retorno (timeout de 30ms)
  long duracaoPulso = pulseIn(pinoEcho, HIGH, 30000);

  // Verificar se houve retorno
  if (duracaoPulso == 0) {
    return 0;
  }

  // Converter tempo para centímetros
  int distancia = duracaoPulso / 58;

  // Descartar leituras fora do alcance confiável (> 3 metros)
  if (distancia > 300) {
    return 0;
  }

  return distancia;
}
```

---

## 🧪 Como realizar o teste na bancada

1. Conecte o Arduino ao computador via cabo USB e faça o upload do código acima.
2. Abra o **Monitor Serial** na Arduino IDE (atalho `Ctrl + Shift + M`) e certifique-se de que a velocidade no canto inferior direito está ajustada para **9600 baud**.
3. Coloque a mão ou uma caixa à frente do sensor e observe:
   * Os valores em centímetros mudando em tempo real na tela;
   * O pequeno **LED "L"** (próximo ao pino 13 do Arduino) acendendo sempre que o objeto estiver a **25 cm ou menos**.
4. Aponte o sensor para um espaço aberto (mais de 3 metros) e veja a mensagem `"Sem leitura válida!"` aparecer — isso confirma que o filtro de alcance (`distancia > 300`) está funcionando e evitará que o robô tome decisões erradas no futuro.

> **🚀 Evolução do código:** Repare que a variável `distanciaMinima` e a função `lerDistancia()` já estão prontas. Na próxima etapa, após montarmos a Ponte H **L293D**, apenas adicionaremos o controle dos motores e o filtro de dupla confirmação (`leiturasObstaculo`) sobre esta mesma base!

---

## 🏁 Checklist de Validação (Pronto para avançar)

Confirme se o sensor passou nos testes antes de seguir para a etapa da Ponte H L293D:

- [ ] Upload do código realizado sem erros
- [ ] Monitor Serial exibindo a distância em centímetros com estabilidade
- [ ] LED do pino 13 acendendo quando um obstáculo fica a **25 cm ou menos** e apagando quando o caminho está livre
- [ ] Mensagem `"Sem leitura válida!"` exibida ao apontar o sensor para um espaço vazio (> 3 metros)
