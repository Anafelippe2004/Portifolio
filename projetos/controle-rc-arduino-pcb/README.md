# Transmissor RC DIY com Arduino + PCB

> Transmissor de rádio controle feito com Arduino, com placa de circuito impresso projetada no EasyEDA, para controlar o aeromodelo (e futuramente outros projetos).

![Foto ou GIF principal](midia/capa.jpg)

**Status:** em andamento  **Ferramentas:** Arduino, EasyEDA Pro (projeto `Meu_Controle_RC`)

## 1. Objetivo e requisitos

- **Objetivo:** controlar o aeromodelo com um transmissor próprio, simples e barato.
- **Requisitos (a definir):** número de canais ___, alcance ___ m, alimentação ___ V, custo máximo R$ ___.
- **Futuro:** versão com controle de PS2 universal, que também serve para drone e carrinho de luta de robôs.

## 2. Projeto

- Esquema elétrico e PCB: `cad/` (exporte PDF do esquema e imagens da placa)
- Cálculos de corrente, queda de tensão e largura de trilha: `docs/calculos-eletricos.md`
- Níveis lógicos (3,3 V x 5 V) e orçamento de potência

## 3. Código

- Firmware do transmissor e do receptor em `codigo/`
- Como compilar e gravar: ver seção abaixo

## 4. Testes

| # | Data | Versão da PCB | Teste | Resultado |
|---|---|---|---|---|
| 1 | | V3 | Alcance em solo | |
| 2 | | V3 | Failsafe ao perder sinal | |

## 5. Falhas e lições aprendidas

_(erros de PCB, ruído, problemas de alcance, o que mudou entre as versões)_

## 6. Próximos passos

- [ ] Documentar as versões da PCB (V1, V2, V3)
- [ ] Testar alcance e failsafe
- [ ] Integrar ao aeromodelo
- [ ] Versão com controle de PS2 (quando voltar ao Brasil)

## 7. Como reproduzir

_(lista de componentes, como gravar o Arduino, como encomendar a PCB)_

## Referências

- Projeto de transmissor RC DIY com Arduino (HowToMechatronics)
- Vídeos do RCMakerLab
