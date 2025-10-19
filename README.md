# Kotlin Android Crypto Monitor — Versão Declarativa (Jetpack Compose)

Projeto convertido de Views/XML para **Jetpack Compose** (sem arquivos de **layout** `.xml`).

## ✅ O que foi feito
- `MainActivity` convertida para Compose com `Scaffold`, `TopAppBar`, `Button` e `Text`.
- Mesma lógica de negócio: `MercadoBitcoinServiceFactory().create().getTicker()`.
- Formatação de moeda (`pt-BR`) e data preservadas.
- **Removidos** layouts XML: `activity_main.xml`, `component_button_refresh.xml`, `component_quote_information.xml`, `component_toolbar_main.xml`.

## 🖼️ Telas (prova de funcionamento)
| Antes do Refresh | Após 1º Refresh | Após 2º Refresh |
|---|---|---|
| ![Antes](docs/screens/00_antes_refresh.png) | ![1º](docs/screens/01_valor_e_data.png) | ![2º](docs/screens/02_refresh_novamente.png) |

> Obs: os horários/valores podem mudar entre capturas, comprovando a atualização.

## 👥 Integrantes
- **Diogo Makoto Mano — RM 98446**
- **Thiago Ratão Passerini — RM 551351**
- **Victor Espanhol Henrique Santos — RM 552532**

