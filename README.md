![Sesinho | Health AI & Intelligent Automation](assets/hero.svg)
[![Experimente o Sesinho](https://img.shields.io/badge/EXPERIMENTE_O_SESINHO-DEMO_INTERATIVA-16AFA5?style=for-the-badge&logo=github&logoColor=white)](https://ana576.github.io/Sesinho-Health-AI/)

*Demonstração interativa do conceito, com respostas simuladas e sem integração clínica ativa.*
# Sesinho — Health AI & Intelligent Automation

> Conceito de assistente conversacional para acolhimento digital e automação de fluxos de atendimento em saúde, apresentado em contexto de hackathon.

[Visão geral](#visão-geral) · [Experiência](#experiência-conversacional) · [Arquitetura](#arquitetura-proposta) · [Segurança](#segurança-e-responsabilidade) · [Evolução](#possíveis-próximos-passos)

## Visão geral

A comunicação é parte fundamental da experiência de quem procura um serviço de saúde. O **Sesinho** nasceu como proposta de uma interface conversacional humanizada para simplificar o acolhimento inicial, organizar solicitações e facilitar o encaminhamento à equipe responsável.

A iniciativa explorou o potencial da inteligência artificial e da automação para aproximar tecnologia e cuidado, com linguagem acessível e interações de baixa complexidade.

O objetivo não é substituir a avaliação clínica, mas estudar uma experiência de atendimento digital mais clara, acolhedora e integrada.

## Experiência conversacional

A identidade do assistente foi idealizada em torno de quatro atributos:

| Atributo | Intenção de experiência |
| :--- | :--- |
| Confiante | Comunicar de forma clara o que a solução pode fazer. |
| Acolhedor | Receber solicitações com respeito e atenção. |
| Próximo | Utilizar linguagem simples, sem jargões desnecessários. |
| Esclarecedor | Explicar os próximos passos e facilitar o contato com a equipe. |

### Jornada proposta

1. Recepcionar a pessoa no canal de atendimento.
2. Apresentar a finalidade do assistente e seus limites.
3. Entender a solicitação por meio de perguntas simples.
4. Organizar informações administrativas necessárias.
5. Direcionar a solicitação para o atendimento humano.

O conceito também contempla acolhimento e pré-triagem assistida como possibilidades de evolução, condicionadas à supervisão e à validação de profissionais de saúde. Não há classificação automatizada de risco neste case de portfólio.

## Arquitetura proposta

![Arquitetura de referência do Sesinho](assets/architecture.svg)

A arquitetura conceitual combina um canal de comunicação, serviços de integração, orquestração de fluxos e uma camada conversacional.

| Tecnologia | Papel proposto |
| :--- | :--- |
| WhatsApp Cloud API | Recepção e envio de mensagens. |
| FastAPI | Camada de serviços e integração entre componentes. |
| n8n | Organização de fluxos e automações. |
| IA conversacional | Apoio à linguagem natural dentro de limites definidos. |
| Atendimento humano | Continuidade do atendimento e avaliação profissional quando indicada. |

A sequência de integração é ilustrativa e deverá ser reconciliada com o código e os fluxos originais do hackathon antes de ser tratada como arquitetura implementada.

[Especificação conceitual da arquitetura](documentation/architecture.md)

## Segurança e responsabilidade

Por envolver um contexto de saúde, o conceito exige:

- Coleta mínima de informações e finalidade clara.
- Separação entre demonstração e dados reais de atendimento.
- Restrição de acesso a informações sensíveis.
- Encaminhamento para atendimento humano sempre que necessário.
- Validação clínica, privacidade, segurança e revisão institucional antes de qualquer piloto real.
- Transparência sobre limites da automação e da inteligência artificial.

Este repositório não constitui ferramenta clínica, não fornece diagnóstico e não é adequado para uso em emergências ou decisões assistenciais. Não há alegação de conformidade regulatória, implantação ou validação clínica.

## Contexto do projeto

O Sesinho foi concebido no contexto de um hackathon voltado à inovação em saúde, como uma proposta relacionada ao desafio de acolhimento no SESI Saúde.

Este case registra uma experiência de desenvolvimento de solução e aprendizado. A iniciativa não obteve premiação e não é apresentada como produto oficial, serviço homologado ou solução implantada pelo SESI.

## Competências exploradas

- Design de soluções digitais e experiência conversacional.
- Inteligência artificial aplicada a fluxos de atendimento.
- Arquitetura e integração de APIs.
- Automação de processos.
- Documentação técnica e desenho de fluxos.
- Pensamento de produto e inovação em HealthTech.

## Possíveis próximos passos

- Recuperar e documentar os componentes efetivamente desenvolvidos no hackathon.
- Validar a arquitetura em um ambiente de demonstração com dados fictícios.
- Definir métricas de qualidade conversacional e de encaminhamento.
- Avaliar requisitos de segurança, privacidade e supervisão clínica.
- Submeter qualquer evolução para atendimento real à revisão profissional e institucional.

## Sobre este repositório

**Status:** documentação de conceito de hackathon.

O repositório contém material de apresentação e documentação de arquitetura proposta. Não contém backend executável, credenciais, fluxos n8n originais ou integração ativa. A arte do banner é original para o portfólio e não reproduz o mascote ou o logotipo institucional. O nome e o contexto da iniciativa são utilizados de forma descritiva.

---

**Ana Rodrigues** · Data Analytics & Applied AI  
[GitHub @Ana576](https://github.com/Ana576)
