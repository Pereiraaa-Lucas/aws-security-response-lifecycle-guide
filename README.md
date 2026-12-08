# 🚨 AWS Security — Ciclo de Vida de Segurança: Resposta e Recuperação

Guia de revisão técnica e gabarito comentado da verificação de conhecimento do módulo **Segurança — Ciclo de Vida de Segurança: Resposta** (*AWS Training and Certification*), consolidando conceitos fundamentais de continuidade operacional, recuperação de desastres, definição de tolerância a falhas e estratégias de resiliência em nuvem.

---

## 📋 Visão Geral dos Tópicos Abordados

* **Planejamento de Resiliência:** Distinção prática entre **Plano de Continuidade de Negócios (BCP)** e **Plano de Recuperação de Desastres (DRP)** para minimizar o impacto de inatividade não planejada.
* **Continuidade Operacional (BCP):** Diretrizes para manter a operação do negócio ativa, ainda que com capacidade reduzida, durante uma interrupção.
* **Recuperação Técnica (DRP):** Procedimentos para restaurar rapidamente a infraestrutura e a funcionalidade dos negócios após um desastre.
* **Métricas de Recuperação (RPO):** Definição da perda máxima de dados tolerada pela organização e foco exclusivo na recuperação de dados.
* **Estratégias de DR na AWS:** Funcionamento da arquitetura **Chama Piloto (*Pilot Light*)** como versão mínima de um ambiente em nuvem pronto para escalar.

---

## ✅ Gabarito Comentado (5/5 Acertos)

### Questão 1 — Quais planos são usados para minimizar o impacto do tempo de inatividade não planejado? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| Plano de teste | ❌ Incorreta |
| Plano de gerenciamento de software | ❌ Incorreta |
| **Plano de recuperação de desastres (DRP)** | ✅ **Correta** |
| Plano de garantia de qualidade | ❌ Incorreta |
| **Plano de continuidade de negócios (BCP)** | ✅ **Correta** |

> **Justificativa Técnica:** O **Plano de Continuidade de Negócios (BCP)** define as estratégias para manter as operações críticas funcionando durante uma interrupção, enquanto o **Plano de Recuperação de Desastres (DRP)** foca na restauração rápida dos sistemas de TI, dados e infraestrutura após um incidente, minimizando o *downtime*.

---

### Questão 2 — Qual é o objetivo de um plano de continuidade de negócio (BCP)? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Definir o objetivo do tempo de recuperação (RTO) e do objetivo do ponto de recuperação (RPO) | ❌ Incorreta |
| Definir como se recuperar de uma interrupção | ❌ Incorreta |
| **Definir como administrar o negócio com capacidade reduzida** | ✅ **Correta** |
| Definir como investigar qualquer evento de segurança | ❌ Incorreta |

> **Justificativa Técnica:** O **BCP (*Business Continuity Plan*)** concentra-se em garantir que os processos essenciais da empresa continuem operando (mesmo em capacidade reduzida ou contingência) durante e imediatamente após uma falha grave, enquanto o DRP trata da recuperação técnica dos sistemas e das métricas RTO/RPO.

---

### Questão 3 — Qual é o objetivo do plano de recuperação de desastres (DRP)? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Identificar os possíveis desastres que podem acontecer ao negócio | ❌ Incorreta |
| Identificar os indivíduos responsáveis pelo desastre | ❌ Incorreta |
| Definir como administrar o negócio com capacidade reduzida após a ocorrência de um desastre | ❌ Incorreta |
| **Definir como restaurar a funcionalidade de negócios rapidamente após a ocorrência de um desastre** | ✅ **Correta** |

> **Justificativa Técnica:** O **DRP (*Disaster Recovery Plan*)** estabelece os procedimentos técnicos e operacionais necessários para restabelecer rapidamente sistemas, aplicações, dados e infraestrutura após um desastre, reduzindo o tempo de indisponibilidade.

---

### Questão 4 — Quais declarações descrevem a finalidade do objetivo de ponto de recuperação (RPO)? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| Define o tempo de recuperação de trabalho (WRT). | ❌ Incorreta |
| Foca na recuperação de toda a infraestrutura de TI. | ❌ Incorreta |
| Estabelece a quantia máxima de tempo que um recurso pode ficar indisponível. | ❌ Incorreta |
| **Foca na recuperação apenas de dados.** | ✅ **Correta** |
| **Representa a quantidade de perda de dados tolerada por uma empresa.** | ✅ **Correta** |

> **Justificativa Técnica:** O **RPO (*Recovery Point Objective*)** diz respeito exclusivamente aos **dados**, determinando a janela máxima de perda de dados aceitável entre o último backup e o momento da falha. Já o tempo máximo tolerável de indisponibilidade de um recurso ou da infraestrutura corresponde ao **RTO (*Recovery Time Objective*)**.

---

### Questão 5 — Qual das opções de recuperação de desastres abaixo é uma versão mínima de um ambiente executado em nuvem? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| **Chama piloto** | ✅ **Correta** |
| Backup | ❌ Incorreta |
| Bucket do S3 | ❌ Incorreta |
| Replicação | ❌ Incorreta |

> **Justificativa Técnica:** Na arquitetura **Chama Piloto (*Pilot Light*)**, apenas os componentes centrais e críticos do ambiente (como bancos de dados replicados) permanecem continuamente ativos em uma região secundária na nuvem, enquanto os servidores de aplicação ficam desligados ou não provisionados, sendo rapidamente escalados quando ocorre um desastre.

---

## 🔗 Portfólio de Estudos em Segurança AWS

* **Ciclo de Vida de Segurança — Detecção:** [aws-security-detection-lifecycle-guide](../aws-security-detection-lifecycle-guide)
* **Auditoria e Governança com AWS CloudTrail:** [aws-cloudtrail-security-auditing-guide](../aws-cloudtrail-security-auditing-guide)
* **Governança e Conformidade com AWS Config:** [aws-config-compliance-governance-guide](../aws-config-compliance-governance-guide)
* **Ciclo de Vida de Segurança — Resposta:** `aws-security-response-lifecycle-guide` *(este repositório)*
