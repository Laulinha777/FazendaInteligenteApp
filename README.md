# AgroConnect - Dashboard de Monitoramento Solar (Flutter)

O **AgroConnect** é um aplicativo móvel desenvolvido em Flutter para o monitoramento em tempo real de uma maquete de microgrid fotovoltaico com sistema de gestão de energia (EMS) e estações de recarga para veículis elétricos.

---
## Sobre o Aplicativo
O aplicativo consome os dados localmente via requisição HTTP (API JSON) geradas por um servidor embarcado no ESP32, exibindo o status da geração e do consumo do sistema sem depender de conexão com a internet.

## Funcionalidades
* **Dashboard em Tempo Real:** Visualização da tensão, corrente e potência gerada pelos painéis fotovoltaicos.
* **Status da Bateria (BESS):** Indicador percentual de carga (SoC) e estado de saúde da bateria.
* **Monitoramento dos Totens:** Acompanhamento dos estados de recarga dos veículos elétricos (Livre, Autenticando, Carregando e Bloqueado pelo EMS).
---

##  Tecnologias Utilizadas
* **Framework:** Flutter
* **Linguagem:** Dart
* **Comunicação:** HTTP / JSON API
  
## 🖥️ Como rodar o projeto

1. Instale o Flutter:
https://flutter.dev

2. Clone o Repositório

3.  Abra no VS Code

4. Rode (para instalar as dependências do Flutter):
flutter pub get

5. Depois:
flutter run
---

## 🌾Demonstração:

<img width="200" height="400" alt="WhatsApp Video 2026-05-26 at 01 07 46" src="https://github.com/user-attachments/assets/e61eef63-aca1-4a5e-9f28-664e841faa78" />



