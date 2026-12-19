![Kesley Damascena · SOC e Blue Team](https://raw.githubusercontent.com/Kesley00/Kesley00/main/radar.svg)

**São Paulo, Brasil** · [LinkedIn](https://www.linkedin.com/in/kesley-damascena/) · [Projetos](#projetos) · [English](#english)

Busco estágio em **Segurança da Informação**. Quero investigar alertas em um SOC e me especializar em **resposta a incidentes em nuvem**. No suporte de TI na Zurich e na DXC Technology, trabalhei com Active Directory, preparação de equipamentos e controle de ativos.

### Ferramentas e estudos

![Python, Linux, Bash e GitHub](https://skillicons.dev/icons?i=python,linux,bash,github&theme=dark)

**Python** para analisar eventos · **Linux e Bash** para praticar no terminal · **GitHub** para documentar investigações

## 🔎 Qual alerta você investigaria primeiro?

Dois eventos do meu laboratório de triagem chegaram à fila do SOC.

| Alerta | Arquivos alterados | Contexto |
| :--- | ---: | :--- |
| A | 45 | Backup autorizado |
| B | 62 | Uma nota suspeita apareceu junto com as alterações |

<details>
<summary><strong>Ver minha decisão e conferir as evidências</strong></summary>

Eu investigaria **B** primeiro. A nota suspeita muda a prioridade. A contagem de arquivos, sozinha, não permite concluir que houve um incidente. Eu verificaria qual processo alterou os arquivos e qual conta o executou.

[Conferir a saída do script](https://github.com/Kesley00/triagem-malware-soc/blob/main/resultados.txt) · [Ler o código em Python](https://github.com/Kesley00/triagem-malware-soc/blob/main/triagem.py)

</details>

## Projetos

| Laboratório | O que investiguei |
| :--- | :--- |
| 🐍 [Triagem com Python](https://github.com/Kesley00/triagem-malware-soc) | Classifiquei cinco cenários a partir de dez eventos simulados em CSV. |
| 🔑 [Análise de autenticação](https://github.com/Kesley00/analise-autenticacao-soc) | Comparei 14 registros de login simulados para entender como as falhas se distribuíram entre as contas. |
| 🛡️ [GuardAI](https://github.com/Kesley00/guardai-dio) | Adaptei o DIO Agent para revisar código e configurações. O relatório liga cada evidência ao impacto, à correção e a um teste de verificação. |

<details>
<summary><strong>🔑 Seis falhas de login em cada cenário. O que mudou?</strong></summary>

Em um cenário, as seis falhas atingiram uma única conta. No outro, atingiram seis contas em dois minutos e meio. Antes de classificar o alerta, eu compararia as origens das tentativas e procuraria logins bem-sucedidos logo depois das falhas.

</details>

**Próximo laboratório** · Reproduzir a análise de autenticação em KQL e documentar a investigação de um alerta de identidade no Microsoft Sentinel.

## English

I’m looking for a **cybersecurity internship** in São Paulo, with a focus on security operations and a long-term goal of working in **cloud incident response**. My background is in IT support at Zurich and DXC Technology.

- [Python alert triage](https://github.com/Kesley00/triagem-malware-soc) — I used 10 simulated events to prioritize five scenarios, including a scheduled backup and suspicious file changes.
- [Sign-in analysis](https://github.com/Kesley00/analise-autenticacao-soc) — I compared failed sign-ins across one account and several accounts, then documented what evidence to collect next.
- [GuardAI](https://github.com/Kesley00/guardai-dio) — I extended DIO Agent with a structured security review that connects findings to remediation and verification steps.
