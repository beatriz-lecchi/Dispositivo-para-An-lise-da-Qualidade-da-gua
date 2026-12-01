# Dispositivo para Análise da Qualidade da Água

Sistema embarcado baseado em ESP32 para monitoramento da qualidade da água por meio de sensores de **pH** e **turbidez**, com interface web local e aplicativo Android para leitura dos parâmetros em tempo real. O projeto inclui firmware, aplicativo, esquemático do circuito e peças 3D para montagem do protótipo.

## Visão geral

- **Microcontrolador:** ESP32
- **Sensores:** pH e turbidez (entradas analógicas)
- **Atuadores:** LED indicador e motor (controle PWM)
- **Conectividade:** Wi-Fi em modo *Access Point* (o próprio ESP32 cria a rede)
- **Interfaces:** servidor web HTTP embutido + aplicativo Android complementar

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `A_Wifi_teste_qualidade_agua.ino` | Firmware do ESP32 (Arduino IDE) |
| `Qualidade_agua_wifi_test.apk` | Aplicativo Android para visualizar as leituras |
| `Schematic_Detector-de-qualidade-da-água.pdf` | Esquemático do circuito eletrônico |
| `Trabalho de instrumentação v6.stl` | Corpo principal do invólucro (impressão 3D) |
| `Tampa trab Instrumentação v3.stl` | Tampa do invólucro (impressão 3D) |
| `Aste motor v3.stl` | Haste de acoplamento do motor (impressão 3D) |

## Hardware

Pinagem utilizada no firmware:

| Função | Pino ESP32 |
|---|---|
| Sensor de pH (entrada analógica) | GPIO 35 |
| Sensor de turbidez (entrada analógica) | GPIO 34 |
| LED indicador | GPIO 2 |
| Motor (saída PWM) | GPIO 25 |

- PWM do motor: 5 kHz, resolução de 8 bits.
- Leitura de pH com filtro passa-baixa exponencial (α = 0,1) para reduzir ruído.
- Valor de pH saturado na faixa [0, 14].

Consulte `Schematic_Detector-de-qualidade-da-água.pdf` para o esquemático completo das conexões.

## Firmware

### Dependências

- [Arduino IDE](https://www.arduino.cc/en/software) com suporte à placa **ESP32** instalado (gerenciador de placas do Arduino).
- Bibliotecas padrão do core ESP32: `WiFi.h` e `WebServer.h` (já incluídas).

### Compilação e gravação

1. Abra `A_Wifi_teste_qualidade_agua.ino` na Arduino IDE.
2. Selecione a placa ESP32 correspondente em **Ferramentas → Placa**.
3. Conecte o ESP32 via USB e selecione a porta em **Ferramentas → Porta**.
4. Clique em **Carregar**.

### Rede criada pelo dispositivo

Ao ligar, o ESP32 cria uma rede Wi-Fi própria com as seguintes credenciais (podem ser alteradas no código):

- **SSID:** `ESP32-AP`
- **Senha:** `12345678`
- **IP do dispositivo:** `192.168.2.123`

Conecte seu celular ou computador a essa rede para acessar a interface.

## Como usar

### Pelo navegador

Com o dispositivo ligado e seu aparelho conectado à rede `ESP32-AP`, acesse `http://192.168.2.123` em qualquer navegador. A interface oferece os seguintes controles:

| Endpoint | Função |
|---|---|
| `/` | Página principal com todos os botões |
| `/var_PH` | Retorna o valor de pH e a tensão lida |
| `/var_turb` | Retorna o valor analógico e a tensão do turbidímetro |
| `/led/on` · `/led/off` | Liga e desliga o LED indicador |
| `/ligar_motor` · `/para_motor` | Liga e desliga o motor |

### Pelo aplicativo Android

1. Transfira `Qualidade_agua_wifi_test.apk` para o celular.
2. Habilite a instalação de fontes desconhecidas nas configurações do Android.
3. Instale o APK e abra o aplicativo.
4. Conecte o celular à rede `ESP32-AP` antes de iniciar a leitura.

## Montagem mecânica

Os três arquivos STL compõem o invólucro impresso em 3D do protótipo. Sugestão de parâmetros:

- Material: PLA ou PETG
- Altura de camada: 0,2 mm
- Preenchimento: 20–30%
- Sem suportes (verifique a orientação de cada peça antes do fatiamento)

## Calibração dos sensores

As equações de conversão ADC → tensão usadas no firmware foram obtidas por ajuste linear por partes:

```
se leitura_ADC ≤ 2600: V = 0,0008 · leitura_ADC + 0,1433
caso contrário:        V = 0,0006 · leitura_ADC + 0,7328
```

Conversão de tensão para pH:

```
pH = -18,22 · V + 38,224   (saturado em [0, 14])
```

Para adaptar a sensores diferentes, ajuste os coeficientes diretamente no código.

## Licença

Projeto acadêmico. Sinta-se à vontade para usar como referência citando o repositório.
