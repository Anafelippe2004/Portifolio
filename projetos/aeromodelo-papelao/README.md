# Aeromodelo de papelão

> Projeto de um aeromodelo de baixo custo em papelão, desde a definição da missão e a análise aerodinâmica até a construção, o voo e a comparação entre previsão e resultado.

![Foto ou GIF principal](midia/capa.jpg)

**Status:** em andamento  **Período:** início 12/2026  **Custo aproximado:** R$ ___ (orçamento apertado)

## 1. Objetivo e requisitos

- **Objetivo:** projetar, construir e voar um aeromodelo de papelão com controle de rádio simples.
- **Missão (a definir):** _ex.: planar de forma estável ao ser lançado à mão; depois voar com motor DC._
- **Requisitos (a definir):** peso máximo ___ g, envergadura ___ mm, tempo de voo ___ s, custo máximo R$ ___.
- **Restrições:** orçamento baixo, papelão de caixas recicladas, ferramentas manuais.

## 2. Projeto e cálculos

**Seleção de perfil (XFLR5):** análise de 4 perfis de asa em vários números de Reynolds (ex.: 40 000 e 50 000), com uma cor por Reynolds nos gráficos.

| Perfil | Re | Cl máx | L/D máx | Observação |
|---|---|---|---|---|
| (perfil 1) | 40 000 | | | |
| (perfil 1) | 50 000 | | | |
| (perfil 2) | 40 000 | | | |
| (perfil 2) | 50 000 | | | |

**Dimensionamento básico (a fazer em `docs/dimensionamento.md`):**

- [ ] Peso estimado
- [ ] Área da asa e carga alar
- [ ] Corda média aerodinâmica e posição do CG
- [ ] Ponto neutro e margem estática
- [ ] Volume de cauda horizontal e vertical
- [ ] Estimativa de planeio (L/D) e velocidade de voo

**Tabela previsão x realidade (preencher depois dos testes):**

| Grandeza | Previsto | Medido | Diferença | Comentário |
|---|---|---|---|---|
| Peso (g) | | | | |
| Posição do CG | | | | |
| Razão de planeio | | | | |

## 3. CAD e construção

- CAD (`cad/`): gabaritos 2D das peças para impressão e corte
- Lista de materiais: `docs/bom.md`
- Fotos do processo: `midia/`

**Materiais eletrônicos (rádio simples, motor DC 180):** ver [Transmissor RC](../controle-rc-arduino-pcb).

## 4. Testes

Sequência planejada:

1. Planador lançado à mão, sem motor e sem controle, para ajustar o CG e a estabilidade
2. Adicionar motor e checar empuxo
3. Adicionar rádio e superfícies de controle, com failsafe
4. Voos com registro dos resultados

| # | Data | Versão | Teste | Resultado | Link |
|---|---|---|---|---|---|
| 1 | | v1 | Planeio sem motor | | |

## 5. Falhas e lições aprendidas

_(preencher a cada versão: o que quebrou, por quê, o que mudou)_

## 6. Próximos passos

- [ ] Definir a missão e os requisitos
- [ ] Rodar a análise dos 4 perfis no XFLR5
- [ ] Dimensionar asa, cauda e CG
- [ ] Desenhar no papel e depois no CAD
- [ ] Construir a v1 e fazer o teste de planeio
- [ ] Comprar os materiais eletrônicos

## 7. Como reproduzir

_(lista de materiais, ferramentas, como abrir os arquivos)_

## Referências

- Vídeos do RCMakerLab (rádio Arduino simples com motor DC 180)
- _(adicione livros, artigos e tutoriais usados)_

## Estrutura de pastas

```
docs/      relatórios, cálculos, BOM, diário de bordo
cad/       arquivos CAD e gabaritos
codigo/    firmware e scripts
analise/   resultados do XFLR5 e planilhas
dados/     dados brutos de teste e voo
midia/     fotos e vídeos
```
