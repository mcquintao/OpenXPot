# 🔬 OpenXPot (v0.1)

[![Hardware Status](https://img.shields.io/badge/Hardware-v0.1%20Prototype-orange.svg)](https://github.com)
[![KiCad](https://img.shields.io/badge/KiCad-v7.0%2B-brightgreen.svg)](https://kicad.org)
[![Made in Brazil](https://img.shields.io/badge/Made%20in-Brazil-009B3A.svg)](https://github.com) 🇧🇷

Placa de condicionamento de sinal para **Potenciostato de 3 Eletrodos**, projetada para aplicações em eletroquímica e biossensores.

> ⚠️ **Status do Projeto (v0.1):** Esta versão representa o primeiro protótipo enviado para fabricação e aguarda validação e testes experimentais em bancada.

---

## 🚀 Destaques da Versão 0.1 (Primeira Revisão de Hardware)

- **Arquitetura Eletroquímica de 3 Eletrodos:** Controle preciso de Contra-Eletrodo (CE), Eletrodo de Referência (RE) e Eletrodo de Trabalho (WE).
- **Amplificador de Transimpedância (TIA) de Alta Sensibilidade:**
  - Estágio baseado no **LMC6062 / LMC6482** (corrente de bias ultra-baixa de ≈ 10–20 fA).
  - Ganho do TIA: 1 MΩ (1 V/µA).
  - Faixa dinâmica de medição: ±1,65 µA com resolução na escala de **sub-nanoamperes**.
- **Compensação de Queda Ôhmica (iR Drop Compensation):**
  - Malha de realimentação positiva com trimpot (`RV1`) acionável por jumper (`JP1`).
- **Conversão A/D de 24 Bits:**
  - Módulo **ADS1220** integrado via barramento SPI para leitura diferencial.
- **Fabricação e montagem simplificada:**
  - Componentes THT (Through-Hole Technology) para fácil montagem!

---

## 📐 Especificações Técnicas (v0.1)

| Parâmetro | Valor Operacional |
| :--- | :--- |
| **Tensão de Alimentação (`VCC`)** | 3,3 V (regulados) |
| **Massa Virtual (`V_BIAS`)** | 1,65 V |
| **Resistor de Ganho do TIA (`R1`)** | 1 MΩ |
| **Capacitor de Estabilidade (`C1`)** | 470 pF ($f_c \approx 338,6\text{ Hz}$) |
| **Filtro da Linha do DAC (`R10 / C7`)** | 10 kΩ / 100 nF ($f_c \approx 159\text{ Hz}$) |
| **Op-Amps Compatíveis (Pinout DIP-8/SOIC-8)** | LMC6062, LMC6482, MCP6002 |

---

## 📚 Referências

BARD, Allen J.; FAULKNER, Larry R. **Electrochemical Methods**: Fundamentals and Applications. 3. ed. New York: John Wiley & Sons, 2022.

CAUX, Mélicia et al. PassStat, a simple but fast, precise and versatile open source potentiostat. **HardwareX**, v. 11, e00290, 2022. DOI: https://doi.org/10.1016/j.ohx.2022.e00290.

DEVELOPMENT and Evaluation of a Mini-Potentiostat for Electrochemical Measurements. **IEEE Transactions on Biomedical Circuits and Systems**, 2021.

FRANCO, Sergio. **Design with Operational Amplifiers and Analog Integrated Circuits**. 4. ed. New York: McGraw-Hill Education, 2015.

GOMES, Nathalia Oezau. **Desenvolvimento de dispositivos eletroquímicos baseados em papel para monitoramento não invasivo de lactato em suor**. 2019. Dissertação (Mestrado em Química Analítica e Inorgânica) – Instituto de Química de São Carlos, Universidade de São Paulo, São Carlos, 2019.

KNY, Erich et al. State of the art and future research directions of materials science applied to electrochemical biosensor developments. **Analytical and Bioanalytical Chemistry**, v. 416, n. 10, p. 2247–2259, 2024. DOI: https://doi.org/10.1007/s00216-023-05054-2.

MOTCHENBACHER, Curtis D.; FITCHEN, Franklin C. **Low Noise Electronic Design**. New York: John Wiley & Sons, 1973.

PORTABLE Electrochemical DNA Biosensors Using Low-Cost Printed Circuit Boards. **Analyst**, v. 147, 2022.

ROWE, Aaron A. et al. CheapStat: an open-source, "do-it-yourself" potentiostat for analytical and educational applications. **PLoS ONE**, v. 6, n. 9, e23783, 2011. DOI: https://doi.org/10.1371/journal.pone.0023783.

SHAMKHALICHENAR, Hamed; BUECHE, Collin J.; CHOI, Jin-Woo. Printed Circuit Board (PCB) Technology for Electrochemical Sensors and Sensing Platforms. **Biosensors**, v. 10, n. 11, 159, 2020. DOI: https://doi.org/10.3390/bios10110159.

STMICROELECTRONICS. **RM0440 Reference Manual**: STM32G4 series advanced Arm®-based 32-bit MCUs. Rev. 9. Geneva: STMicroelectronics, 2025.

TSENG, Hsiu-Yang et al. Development of an electrochemical biosensor array for quantitative polymerase chain reaction utilizing three-metal printed circuit board technology. **Sensors and Actuators B: Chemical**, v. 204, p. 459–466, 2014. DOI: https://doi.org/10.1016/j.snb.2014.07.117.

TURNER, Anthony P. F.; KARUBE, Isao; WILSON, George S. (ed.). **Biosensors**: Fundamentals and Applications. Oxford: Oxford University Press, 1987.

VEZZA, Vincent et al. Low-cost printed circuit board (PCB) electrochemical biosensors for rapid and label-free detection of Streptococcus pneumoniae. **Sensors & Diagnostics**, v. 5, p. 1–10, 2026. DOI: https://doi.org/10.1039/d5sd00210a.

XU, Chengtao et al. Electrochemical DNA synthesis and sequencing on a single electrode with scalability for integrated data storage. **Science Advances**, v. 7, n. 46, eabk0100, 2021. DOI: https://doi.org/10.1126/sciadv.abk0100.

---

> 🤖 **DESENVOLVIMENTO AUXILIADO POR IA:** Este projeto está em desenvolvimento com auxílio de ferramentas de Inteligência Artificial.