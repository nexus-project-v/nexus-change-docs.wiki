## 📌 Status
Accepted

## 📅 Contexto

CORRETAMENTE, A solução proposta consiste em um **mini SaaS de gestão de mudanças (GMUD)**, cujo objetivo é permitir o registro, validação, acompanhamento e execução de mudanças em sistemas distribuídos.

O sistema deve ser capaz de:

- receber solicitações de mudança via API    
- validar regras de negócio    
- orquestrar processos de deploy    
- acompanhar o ciclo de vida da mudança        
- garantir rastreabilidade e auditabilidade        

Além disso, o sistema deve operar em um contexto de:

- múltiplos serviços independentes        
- processamento assíncrono        
- integração com pipelines de deploy    
- alta escalabilidade e resiliência    

## ⚖️ Decisão

Adotar uma arquitetura baseada em:
- **Event-Driven Architecture (EDA)**
- **Separação de serviços por responsabilidade (Change Service e Deploy Service)**
- **Comunicação assíncrona via Apache Kafka**

## 🏗️ Arquitetura definida

Frontend → API Gateway (Kong) → Change Service → Kafka → Deploy Service → Kafka → Change Service

## 🧠 Justificativa

### 1. Natureza do domínio (GMUD)

O domínio de gestão de mudanças envolve processos que:

- não são instantâneos    
- dependem de múltiplas etapas    
- podem falhar ou ser reprocessados    
- exigem rastreabilidade    

👉 Isso caracteriza um fluxo naturalmente **assíncrono e orientado a eventos**.

### 2. Separação de responsabilidades

O sistema foi dividido em dois serviços principais:

| Serviço         | Responsabilidade |
|----------------|------------------|
| Change Service | Receber comandos, validar e publicar eventos |
| Deploy Service | Executar o deploy e retornar resultado |

👉 Essa separação permite:

- isolamento de responsabilidades    
- evolução independente dos serviços        
- melhor organização do domínio        

### 3. Comunicação baseada em eventos

Foi adotado o uso de eventos como mecanismo principal de comunicação:

CHANGE_PREPARED → DEPLOY_EXECUTION → DEPLOY_FINISHED

Benefícios:

- desacoplamento entre serviços    
- tolerância a falhas    
- possibilidade de retry e replay    
- escalabilidade independente    

### 4. Uso de API no Deploy Service (justificativa)

O Deploy Service foi implementado como uma API, mesmo sendo acionado via eventos, pelos seguintes motivos:

- padronização tecnológica (Spring Boot)        
- facilidade de observabilidade (logs, tracing, métricas)    
- possibilidade de exposição futura de endpoints administrativos        
- facilidade de testes e simulações (mock de deploy)    

👉 Embora o fluxo principal seja orientado a eventos, a API no Deploy Service permite:

- controle operacional    
- integração com ferramentas externas    
- evolução para cenários híbridos (sync + async)    

### 5. Aderência ao modelo Command-driven

O sistema segue o padrão:
Command → Event → Processing → Result

Exemplo:
POST /changes → CHANGE_PREPARED → DEPLOY → DEPLOY_FINISHED

👉 O frontend envia comandos, e o backend processa de forma assíncrona.


## ❌ Alternativas consideradas

### 1. Arquitetura síncrona
Frontend → Gateway → Change Service → Deploy Service (REST)

**Motivos para rejeição:**

- alto acoplamento    
- baixa resiliência    
- dificuldade de retry    
- menor escalabilidade    

### 2. Monolito

**Motivos para rejeição:**
- baixa flexibilidade    
- dificuldade de evolução    
- acoplamento de responsabilidades    

## 📈 Consequências

### ✅ Positivas

- arquitetura desacoplada    
- maior resiliência    
- escalabilidade horizontal    
- melhor aderência a sistemas distribuídos    
- facilidade de integração com pipelines    

### ⚠️ Negativas

- maior complexidade operacional    
- necessidade de observabilidade distribuída    
- necessidade de governança de eventos    

## 🔮 Evolução futura

- implementação de Saga Pattern para orquestração    
- adoção de CQRS (separação de leitura e escrita)  
- integração com ferramentas reais de deploy    
- observabilidade completa com OpenTelemetry    
- dashboards de acompanhamento em tempo real    

## 🧩 Referências

- Event-Driven Architecture    
- Microservices Architecture    
- Command-driven Architecture    
- Apache Kafka Documentation    
- Domain-Driven Design (DDD)    

## 🧠 Decisão final

> A arquitetura orientada a eventos foi escolhida por refletir a natureza assíncrona do domínio de gestão de mudanças, permitindo desacoplamento entre serviços, maior resiliência e escalabilidade.  
> A separação entre Change Service e Deploy Service garante clareza de resp