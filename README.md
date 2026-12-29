# PsiVitória | Showcase

**Plataforma de gestão de atendimentos psicológicos**

O PsiVitória é uma aplicação web voltada à organização da rotina de atendimento psicológico. O projeto reúne, em um mesmo ambiente, atividades que normalmente exigem ferramentas distintas, como agendamento, acompanhamento de pacientes, registros de atendimento e controle financeiro.

Seu objetivo é reduzir tarefas administrativas, facilitar o acompanhamento da rotina profissional e proporcionar ao paciente uma experiência digital mais organizada.

> Este repositório é exclusivamente uma vitrine e documentação pública do projeto. O código-fonte de produção é privado. Nenhum ambiente operacional, dado pessoal ou implementação interna é disponibilizado aqui.

## Público-alvo

- Profissionais de psicologia que desejam centralizar a gestão de seus atendimentos.
- Consultórios que precisam organizar agendas, registros e informações administrativas.
- Pacientes que buscam consultar informações relacionadas aos próprios atendimentos.
- Recrutadores e profissionais de tecnologia interessados em conhecer o projeto sob a perspectiva funcional.

## Principais funcionalidades

| Módulo | Finalidade |
| --- | --- |
| Agenda e horários | Organizar a disponibilidade, os agendamentos e as alterações de atendimento. |
| Gestão de pacientes | Centralizar informações necessárias ao acompanhamento profissional. |
| Prontuário | Apoiar o registro e a consulta do histórico de atendimento por profissionais autorizados. |
| Portal do paciente | Oferecer acesso às informações e aos recursos disponibilizados ao próprio paciente. |
| Documentos e atividades | Organizar materiais, registros e atividades vinculados ao acompanhamento. |
| Linha do tempo | Facilitar a consulta cronológica de acontecimentos e registros pertinentes ao paciente. |
| Financeiro | Acompanhar recebimentos, valores pendentes e informações administrativas dos atendimentos. |
| Relatórios e produtividade | Apoiar a análise da ocupação da agenda, dos atendimentos e dos resultados financeiros, incluindo exportação de relatórios. |
| Notificações e lembretes | Ajudar na comunicação de compromissos e informações relevantes. |
| Segurança e auditoria | Apoiar o controle de acesso e o acompanhamento de eventos relevantes. |

A aplicação possui interface adaptável a computadores e dispositivos móveis, com recursos de Progressive Web App (PWA).

## Tecnologias utilizadas

A solução utiliza tecnologias consolidadas do ecossistema web, apresentadas aqui sem configurações operacionais ou versões de dependências.

| Área | Tecnologias |
| --- | --- |
| Backend | Python e Flask |
| Interface web | HTML, CSS e JavaScript |
| Persistência de dados | MySQL e SQLAlchemy |
| Recursos auxiliares | Redis |
| Experiência multiplataforma | Design responsivo e PWA |
| Qualidade de software | pytest e Playwright |

## Fluxo conceitual de utilização

O diagrama ilustra a experiência geral, sem representar componentes internos, interfaces privadas ou uma topologia operacional.

```mermaid
flowchart TD
    U["Profissional ou paciente"] --> I["Interface web"]
    I --> A["Recursos disponíveis ao perfil"]
    A --> P["Processamento da solicitação"]
    P --> R["Resultado ou confirmação"]
    R --> I
```

## Capturas de tela

Espaço reservado para demonstrações visuais com dados inteiramente fictícios.

| Tela | Captura de demonstração |
| --- | --- |
| Visão geral do painel profissional | *[Inserir captura do painel com dados fictícios]* |
| Agenda de atendimentos | *[Inserir captura da agenda demonstrativa]* |
| Acompanhamento do paciente | *[Inserir captura de histórico fictício, sem informações clínicas reais]* |
| Portal do paciente | *[Inserir captura do portal com usuário fictício]* |
| Financeiro e produtividade | *[Inserir captura de indicadores e valores simulados]* |
| Experiência mobile | *[Inserir captura da interface em dispositivo móvel]* |

Antes de publicar uma imagem, confira se todos os dados, identificadores, notificações, metadados e elementos visíveis são adequados para divulgação. Utilize preferencialmente um ambiente demonstrativo com dados sintéticos.

## Documentação

- [Arquitetura conceitual](docs/arquitetura-conceitual.md): visão geral das responsabilidades das camadas.
- [Módulos funcionais](docs/modulos.md): descrição dos recursos e exemplos fictícios de uso.
- [Segurança e boas práticas](docs/seguranca-e-boas-praticas.md): princípios de proteção de informações e qualidade do software.

## Aviso de uso

Este material é destinado à apresentação profissional e à consulta da documentação pública. Não é uma distribuição do sistema, não disponibiliza acesso ao ambiente de produção e não concede licença de uso, reprodução ou distribuição do software proprietário.

Consulte o [aviso de direitos reservados](LICENSE).
