# Arquitetura conceitual

[Voltar ao README](../README.md)

## Objetivo

Apresentar como uma aplicação de gestão de atendimentos psicológicos pode ser compreendida em camadas, do ponto de vista de suas responsabilidades funcionais. O modelo abaixo é uma abstração para documentação pública; não é uma representação fiel da implementação interna.

## Visão macro

```mermaid
flowchart TD
    U["Usuários autorizados"] --> F["Interface de apresentação"]
    F <--> B["Camada de aplicação"]
    B <--> D["Persistência de informações"]
    B <--> X["Serviços de apoio e integrações"]
```

## Responsabilidades conceituais

| Camada | Responsabilidade |
| --- | --- |
| Apresentação | Disponibilizar telas e interações adequadas à experiência de profissionais e pacientes. |
| Aplicação | Coordenar solicitações e operações funcionais, considerando os acessos autorizados. |
| Persistência | Apoiar o armazenamento e a recuperação de informações necessárias ao funcionamento do sistema. |
| Serviços de apoio e integrações | Complementar funcionalidades da aplicação, como comunicação e recursos auxiliares. |

A separação conceitual de responsabilidades contribui para organização, manutenção, evolução do produto e compreensão de seus recursos. O diagrama não descreve interfaces técnicas, estrutura física de armazenamento ou decisões de implantação.

## Jornada ilustrativa

Em um cenário inteiramente fictício, um profissional consulta a agenda e registra um novo atendimento. A interface apresenta as informações necessárias, a aplicação processa a solicitação e devolve uma confirmação. O resultado pode então ser consultado no contexto de acesso apropriado.

Essa jornada demonstra a comunicação entre as camadas sem revelar contratos técnicos, regras específicas ou detalhes de processamento.

## Experiência de utilização

A aplicação é acessada por navegadores em computadores e dispositivos móveis. A apresentação responsiva e os recursos de PWA contribuem para a adaptação a diferentes formas de acesso.

## Limites desta documentação

Não são apresentados componentes de implementação, interfaces privadas, estruturas de armazenamento, topologia de rede, mecanismos operacionais ou configurações técnicas. A visão deve ser interpretada exclusivamente como um modelo conceitual de alto nível.
