## 🧾 Status
**Accepted**

## 🧠 Contexto
A aplicação foi projetada com base em uma arquitetura orientada a microserviços e event sourcing, em que múltiplos serviços independentes interagem entre si de forma assíncrona (via eventos) e síncrona (via APIs REST).

No escopo da POC temos 2 APIs com broker Kafka sobre elas. Vide Draw.io

Nesse contexto, surgem dois desafios principais:
1. **Persistência confiável e escalável**
2. **Geração de identificadores únicos em ambiente distribuído**

Soluções centralizadas para geração de IDs (como sequences globais) não são adequadas, pois introduzem:
* acoplamento entre serviços
* ponto único de falha
* limitações de escalabilidade

## ⚖️ Decisão
Adotar:

### 🗄️ Banco de Dados
👉 **PostgreSQL** como banco relacional padrão.

### 🆔 Estratégia de Identificação
👉 **UUID-based Identifier Strategy**
(Geração descentralizada de identificadores únicos)

---
## 🏗️ Justificativa

### 🔹 1. Uso do PostgreSQL
O PostgreSQL foi escolhido devido aos seguintes fatores:

* ✔ **Suporte nativo ao tipo UUID**
  * armazenamento eficiente (16 bytes)
  * melhor performance comparado a string

* ✔ **Transações ACID**
  * Consistência garantida em operações críticas.

* ✔ **Alta confiabilidade**
  * amplamente utilizado em sistemas enterprise.

* ✔ **Extensibilidade**
  * suporte a JSONB, índices avançados, extensões.

* ✔ **Escalabilidade**
  * replicação, particionamento e clustering.

* ✔ **Compatibilidade com microserviços**
  * cada serviço pode ter seu próprio schema ou database

### 🔹 2. UUID-based Identifier Strategy
Foi adotada a estratégia de geração de identificadores baseada em UUIDs.

Essa abordagem segue os princípios de:
* ✔ **Distributed Identifier Generation**
* ✔ **Decentralized Architecture**
* ✔ **Globally Unique Identifiers (GUID)**

## 🚀 Benefícios da estratégia UUID

### ✔ Desacoplamento
Cada serviço gera seus próprios IDs, sem depender de outro sistema.

### ✔ Escalabilidade
Não há gargalo de geração de IDs.

### ✔ Unicidade global
IDs são únicos em todo o sistema distribuído.

### ✔ Compatibilidade com eventos
Ideal para sistemas baseados em:
* Kafka
* Event-driven
* CQRS

### ✔ Segurança e previsibilidade
Evita exposição de sequências incrementais (ex: 1, 2, 3...)

## ⚠️ Trade-offs

### ❌ Tamanho maior que bigint
* UUID (16 bytes) vs BIGINT (8 bytes)

**Mitigação:**
* uso de índices adequados
* PostgreSQL otimiza bem UUID

### ❌ Performance em índices
* UUIDs aleatórios podem fragmentar índices.

**Mitigação:**
* uso de UUID v7 (ordenável)
* ou prefixos temporais

### ❌ Legibilidade
* UUID é menos legível que números sequenciais

**Mitigação:**
* uso de logs estruturados
* uso de correlationId

## 🔄 Alternativas consideradas

### 🔹 BIGINT com sequence
❌ Rejeitado

* dependência centralizada
* Não escala bem em microserviços.

### 🔹 Snowflake IDs

⚠️ Considerado
* bom desempenho
* porém adiciona complexidade operacional

### 🔹 ULID

⚠️ Considerado
* ordenável
* boa alternativa futura

## 🧩 Consequência

### ✔ Positivas
* arquitetura desacoplada
* melhor suporte a sistemas distribuídos
* facilidade de integração entre serviços
* rastreabilidade via correlationId

### ❌ Negativas
* maior uso de armazenamento
* necessidade de boas práticas de indexação

## 📌 Boas práticas adotadas
* uso de `UUID` como chave primária
* uso de `correlationId` em eventos
* logs estruturados com `traceId`
* indexação de colunas UUID críticas
* possível evolução para UUID v7

## 🧠 Decisão final

> O PostgreSQL foi escolhido como banco principal devido à sua robustez, suporte nativo a UUID e compatibilidade com arquiteturas distribuídas.
> A estratégia de identificadores baseada em UUID foi adotada para permitir geração descentralizada, garantindo unicidade global e escalabilidade em ambientes de microserviços.
