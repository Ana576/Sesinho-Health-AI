# Arquitetura de referência — Sesinho

> Documento conceitual para portfólio. Não equivale a uma especificação de produção ou comprovação de implementação.

## Componentes planejados

| Componente | Responsabilidade conceitual |
| --- | --- |
| Canal conversacional | Possibilitar uma interação de linguagem simples para abertura de solicitações. |
| WhatsApp Cloud API | Integração de mensagens e eventos do canal. |
| FastAPI | Integração dos componentes e organização das requisições. |
| n8n | Orquestração de fluxos de atendimento e encaminhamento. |
| Camada conversacional | Interpretar solicitações administrativas simples e respeitar limites de escopo. |
| Equipe responsável | Receber encaminhamentos, avaliar as solicitações e realizar o atendimento apropriado. |

## Fluxo ilustrativo com dados sintéticos

1. Pessoa inicia atendimento, recebe uma apresentação dos limites do assistente.
2. Pessoa solicita contato com a equipe.
3. Assistente organiza a solicitação em linguagem administrativa.
4. A automação prepara o encaminhamento.
5. A equipe humana decide a continuidade do atendimento.

Esse exemplo não usa informações clínicas, sintomas ou prontuários. Nenhuma decisão clínica ou classificação de risco é demonstrada.

## Requisitos a estudar antes de qualquer piloto

- Revisão por profissionais de saúde.
- Escopo de atendimento e protocolos institucionais definidos.
- Segurança de credenciais, controle de acesso e minimização de dados.
- Validação de integrações e tratamento de falhas.
- Governança e privacidade.
- Informação clara sobre limites do assistente.
- Procedimentos de encaminhamento e atendimento humano.

## Estado da documentação

O código, as integrações, os prompts e as automações não foram fornecidos para composição desta versão. A arquitetura aqui apresentada organiza as tecnologias associadas ao conceito e deve ser validada contra os artefatos originais antes de atribuir funcionalidades implementadas.
