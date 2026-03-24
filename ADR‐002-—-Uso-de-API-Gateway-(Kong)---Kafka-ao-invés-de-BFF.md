## 📌 Status
Accepted

## 📅 Contexto

O sistema possui um frontend responsável por iniciar requisições de **solicitação de mudança (change request)**, que devem ser processadas por múltiplos serviços backend.

A arquitetura definida envolve:
- Um **API Gateway (Kong)** como ponto único de entrada
- Uma **Change API** responsável por validar e publicar eventos
- Uso de **Apache Kafka** para comunicação assíncrona
- Uma **Deploy API** que consome eventos e executa o processamento

### Fluxo atual:
Frontend → Kong → Change API → Kafka → Deploy API
O sistema segue um modelo **orientado a eventos (event-driven architecture)**, com foco em:

- desacoplamento entre serviços    
- resiliência    
- escalabilidade    

## ⚖️ Decisão
Foi decidido **não utilizar o padrão Backend for Frontend (BFF)** e, em vez disso, adotar:

- **Kong como API Gateway** para governança de entrada    
- **Apache Kafka** para comunicação assíncrona entre serviços    

## 🧠 Justificativa

### 1. Natureza do fluxo (Command-driven)
O frontend atua apenas como iniciador de comandos (ex: criação de change), não sendo necessário:

- agregação de múltiplas APIs    
- adaptação de payloads por canal    
- composição de dados    

👉 Portanto, **não há necessidade de um BFF**.

### 2. Evitar acoplamento desnecessário

A introdução de um BFF resultaria em:
- aumento de acoplamento entre frontend e backend    
- criação de uma camada síncrona adicional    
- duplicação de responsabilidades (validação, autenticação, etc.)  

👉 O BFF **não agregaria valor ao fluxo atual**.

### 3. Separação clara de responsabilidades

| Componente   | Responsabilidade                          |
|--------------|------------------------------------------|
| Kong         | Segurança, rate limiting, roteamento     |
| Change API   | Validação e publicação de eventos        |
| Kafka        | Desacoplamento e mensageria              |
| Deploy API   | Processamento assíncrono                 |

👉 O BFF **não se encaixa naturalmente nesse modelo**.

### 4. Adoção de arquitetura orientada a eventos

O uso de **Apache Kafka** permite:

- comunicação assíncrona    
- resiliência (retry, replay)    
- escalabilidade independente    
- tolerância a falhas    

👉 Um BFF operaria de forma **síncrona**, contrariando esse modelo.

#### Alinhamento com Command-driven Architecture
A arquitetura adotada segue o padrão:
Command → Event → Processing → Result

Exemplo no sistema:
POST /changes → CHANGE_PREPARED → DEPLOY_PROCESS → DEPLOY_FINISHED

Benefícios:
 * separação entre intenção (command) e execução
 * desacoplamento entre entrada e processamento
 * Facilidade de escalar consumidores
 * melhor aderência a CQRS

👉 O uso de Command-driven Architecture elimina a necessidade de uma camada intermediária como BFF.

## ❌ Alternativas consideradas

### 1. Uso de BFF

**Descrição:**
Frontend → BFF → Change API → Kafka

**Motivos para rejeição:**

- não há necessidade de composição de dados    
- adiciona latência    
- aumenta complexidade operacional    
- não contribui para o modelo assíncrono    

### 2. Comunicação síncrona entre serviços

**Descrição:**
Frontend → Gateway → Change API → Deploy API (REST)
**Motivos para rejeição:**

- alto acoplamento entre serviços    
- menor resiliência    
- dificuldade de escalar independentemente    

## 📈 Consequências

### ✅ Positivas

- menor acoplamento entre serviços    
- maior resiliência e tolerância a falhas    
- melhor escalabilidade    
- arquitetura alinhada a eventos    
- simplificação da camada de entrada    

### ⚠️ Negativas

- maior complexidade operacional (Kafka)    
- necessidade de observabilidade distribuída    
- dificuldade maior de rastreamento (tracing)    

## 🔮 Evolução futura

O uso de BFF poderá ser reconsiderado caso:

- múltiplos frontends (web/mobile) exijam adaptações específicas    
- haja necessidade de agregação de dados de múltiplos serviços    
- o sistema evolua para um modelo mais orientado a queries (query-driven)    

## 🧩 Referências

- API Gateway Pattern    
- Backend for Frontend Pattern    
- Event-Driven Architecture    
- Apache Kafka Documentation    
