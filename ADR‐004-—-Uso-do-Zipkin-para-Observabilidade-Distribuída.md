a## 📌 Status
Accepted

## 📅 Contexto

A arquitetura do sistema é baseada em:
- microserviços independentes (Change Service e Deploy Service)    
- comunicação assíncrona via Apache Kafka    
- modelo orientado a eventos (Event-Driven Architecture)    
- padrão Command-driven    

Fluxo principal:

Frontend → API Gateway → Change Service → Kafka → Deploy Service → Kafka → Change Service

Nesse modelo distribuído, uma única requisição pode atravessar múltiplos serviços e eventos, tornando difícil:
- rastrear o fluxo completo de uma operação    
- identificar gargalos de performance    
- diagnosticar falhas em produção.  
- correlacionar logs entre serviços.  

## ⚖️ Decisão
Adotar o **Zipkin** como solução de **distributed tracing**, integrado via **OpenTelemetry/Micrometer Tracing**.

## 🧠 Justificativa

### 1. Necessidade de rastreamento distribuído
Em uma arquitetura baseada em eventos, o fluxo de execução é fragmentado entre múltiplos serviços.

Exemplo:
POST /changes → CHANGE_PREPARED → DEPLOY_PROCESS → DEPLOY_FINISHED

👉 Sem tracing distribuído, não é possível visualizar esse fluxo ponta a ponta.

### 2. Correlação entre serviços

O Zipkin permite o uso de:
- `traceId` → identifica toda a requisição    
- `spanId` → identifica cada etapa    

Exemplo de log:
INFO [change-service,abc123,xyz456] Change criada
INFO [deploy-service,abc123,def789] Deploy iniciado


👉 Isso permite correlacionar eventos entre serviços diferentes.

### 3. Integração com Kafka e eventos

Mesmo com comunicação assíncrona, o tracing pode ser propagado através de:
- headers Kafka    
- event envelopes    
- MDC (Mapped Diagnostic Context)    

👉 Isso garante continuidade do trace mesmo fora de chamadas HTTP.

### 4. Baixo custo de adoção.

O Zipkin:
- é open-source    
- fácil de configurar via Docker    
- possui integração nativa com Spring Boot 3    
- pode ser usado como backend inicial antes de evoluir para Grafana Tempo    

### 5. Suporte ao modelo Command-driven

No padrão:
Command → Event → Processing → Result

O Zipkin permite visualizar:
- início do comando    
- publicação de eventos    
- processamento assíncrono    
- resultado final    

👉 Isso é essencial para debugging e auditoria de fluxo.


## 🏗️ Arquitetura de observabilidade

Spring Boot Services
↓
Micrometer Tracing / OpenTelemetry
↓
Zipkin (Collector + Storage)
↓
Visualização via UI

## ❌ Alternativas consideradas

### 1. Sem tracing distribuído

**Motivos para rejeição:**

- difícil diagnóstico de erros    
- falta de visibilidade do fluxo    
- alto tempo de resolução de incidentes    

### 2. Logs apenas (sem tracing)

**Motivos para rejeição:**

- logs não mostram relacionamento entre serviços    
- difícil correlacionar eventos    
- baixa observabilidade em sistemas distribuídos    

### 3. Grafana Tempo (direto)

**Motivos para não adoção inicial:**

- maior complexidade de setup    
- necessidade de stack adicional (Grafana + Loki)  

👉 Pode ser adotado futuramente.


## 📈 Consequências

### ✅ Positivas

- rastreamento ponta a ponta (end-to-end)  
- correlacionar serviços.  
- melhor debugging    
- identificação de gargalos    
- melhoria na observabilidade    

### ⚠️ Negativas

- necessidade de propagação de contexto (traceId)    
- leve overhead de processamento    
- dependência de infraestrutura adicional    

## 🔮 Evolução futura

- integração com Grafana Tempo    
- correlacionar com logs (Loki).  
- dashboards unificados (logs + traces)    
- alertas baseados em tracing    
- visualização de fluxo por changeId    

## 🧩 Referências

- Distributed Tracing    
- OpenTelemetry Specification    
- Micrometer Tracing    
- Zipkin Documentation    
- Observability Patterns    

## 🧠 Decisão final

> O Zipkin foi adotado como solução de tracing distribuído para permitir rastreamento 