# Plantão de Redes

[![Testes](https://github.com/alvarogabandim/plantao-de-redes/actions/workflows/testes.yml/badge.svg)](https://github.com/alvarogabandim/plantao-de-redes/actions/workflows/testes.yml)
[![Abrir online](https://img.shields.io/badge/abrir-online-0e7c66)](https://alvarogabandim.github.io/plantao-de-redes/)
![PWA](https://img.shields.io/badge/PWA-offline-555)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

Simulador de chamados de rede em português, feito para aprender troubleshooting **na prática**:
você recebe um chamado, investiga nos consoles (Cisco, FortiGate, Windows), corrige o defeito e prova que a rede voltou.

Criei este projeto para estudar redes do zero até o nível de Analista de Redes Pleno, usando situações reais do meu dia a dia como suporte N2.


**▶ Jogar agora (no navegador ou no celular):** https://alvarogabandim.github.io/plantao-de-redes/

![Tela do Plantão de Redes: aula guiada, mapa da rede ao vivo e console](docs/print-aula.png)

## Como usar
1. Abra o link acima (não precisa instalar nada; no celular dá para adicionar à tela inicial).
2. Clique em **Começar do zero**: as aulas do nível Trainee ensinam IP, ping, gateway, DNS, VLAN e firewall passo a passo.
3. Terminadas as aulas, libera o modo **Plantão**: chamados aleatórios com prazo (SLA), pontos e recorde.
4. Para fechar um chamado, a rede inteira precisa passar nos testes. Se não passar, o usuário reabre.

**Tecnologias:** HTML, CSS e JavaScript puro (sem frameworks), PWA (funciona offline), testes automatizados em Node.js.

(a versão 1, com 9 chamados roteirizados, continua em `/v1/`)

## O que já usei no trabalho
- **Equipamentos com IP 169.254:** reconheci que não estavam recebendo endereço do DHCP e resolvi com o reset.
- **Lentidão na rede:** testei ping e latência por trecho e achei o gargalo, um switch pequeno que precisou ser trocado.

## Como foi construído (desenvolvimento com IA)
O código foi gerado com **Claude Code**. Meu trabalho foi o de quem conduz o produto:

| Etapa | O que eu faço |
|---|---|
| Requisitos | Transformo problemas reais do suporte em casos de defeito e aulas |
| Planejamento | Divido em fases com entregas pequenas (motor → trilha → captura → nível Sênior) |
| Validação | Cada defeito tem teste automatizado que quebra a rede, corrige pelos consoles e confere a rede inteira; o GitHub Actions roda tudo a cada envio |
| Uso real | Uso o simulador para estudar; o que confunde vira ajuste na próxima fase |

**Em números:** 39 etapas na trilha (Trainee → Sênior: lista `MODS` em [`index.html`](index.html), com 13 aulas guiadas em [`aulas.js`](aulas.js)), 25 tipos de defeito gerados aleatoriamente (lista `DEFEITOS` em [`motor.js`](motor.js)), 4 consoles simulados (Cisco IOS, FortiOS, Windows, equipamento médico) e captura de pacotes com exportação .pcap.

## Como funciona (Fase 1)
Nada é roteirizado. Existe uma rede de hospital funcionando e o gerador quebra algo nela:

- **Motor de rede** (`motor.js`): estado de cada equipamento e cálculo camada por camada
  — enlace e duplex → LACP → VLAN/trunk 802.1Q → STP por VLAN (raiz, porta raiz, bloqueio, loop)
  → L3 salto a salto (ARP, rotas, ACL do core, RPF, política e NAT do FortiGate) → DNS e TCP.
  O ping vai e volta de verdade; o tracert mostra onde parou.
- **Consoles** (`cli.js`): Cisco IOS (CORE-01, SW-1A, SW-3A), FortiOS (FGT-HSP),
  Windows (PCs e servidores) e o painel do tomógrafo. Comandos aceitam abreviação (`sh int st`, `conf t`).
- **Mapa ao vivo**: links ficam vermelhos, bloqueados pelo STP, com perda ou em tempestade
  conforme o estado real; o pacote do ping anda pelo caminho calculado.
- **Gerador de defeitos**: 25 tipos em 4 níveis (Júnior → Sênior) (gateway, DNS, porta desligada, VLAN errada,
  BPDU Guard, trunk sem a VLAN, VLAN apagada, SVI desligada, rota padrão, duplex mismatch,
  LACP on × active, loop com bpdufilter, ACL com curinga errada, política, NAT e rota de retorno
  do FortiGate). A partir do 8º chamado podem vir dois defeitos juntos.
- **Encerramento**: só fecha se a matriz de testes da rede inteira passar (ping, DNS, DICOM 104,
  HTTPS 443, Po1 agregado, sem loop, sem perda, sem err-disabled). Senão o usuário reabre.

Modos: **Plantão** (SLA por prioridade, 3 vidas, pontos e recorde) e **Treino** (escolhe o defeito, sem SLA).

## Rodar e testar
É HTML + JS puro, sem build. Abra `index.html` com qualquer servidor estático
(`python3 -m http.server`).

```bash
node testes/teste-aulas.js   # executa cada aula do Trainee digitando os comandos
node testes/teste-motor.js   # quebra cada defeito, corrige digitando os comandos nos consoles e valida a rede
```

## Fases
1. ✅ Motor de rede real + mapa da topologia + gerador de defeitos aleatórios
   - ✅ App para celular: instalável na tela inicial (PWA), funciona sem internet, abas Chamado/Mapa/Console
   - ✅ Trilha Trainee → Júnior → Pleno: 9 aulas guiadas do zero (IP, ping, gateway, DNS, switch, VLAN, trunk, core, firewall) + 16 chamados reais com desbloqueio e estrelas; Plantão usa só o que já foi liberado
2. Captura estilo Wireshark + gestão de mudança com rollback
   - ✅ Captura de pacotes: pontos de captura em qualquer cabo, ARP/DHCP/DNS/ICMP/TCP/STP/LACP gerados pelo motor, filtros no estilo Wireshark, detalhes por camada em português, bytes reais e exportação .pcap
   - ✅ 4 aulas de captura no Trainee (primeira captura, ARP, DHCP, DNS)
   - ✅ Botões de pular passo, aula e chamado
   - ✅ Nível Sênior + 10 casos novos: IP duplicado, serviço parado, escopo DHCP errado (Júnior); raiz do STP errada, ordem da ACL, direção da ACL, DHCP pirata (Pleno); rota mais específica no FortiGate, DHCP snooping, incidente múltiplo com 3 defeitos (Sênior)
   - Próximas: tcpdump com espelhamento de porta; gestão de mudança com backup e rollback
3. Modo Construir + diagnóstico de pontos fracos + entrevista simulada
