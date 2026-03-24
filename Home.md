Sistem para Criação de uma estrutura de microserviços para transação de vendas de veiculos:

# 1. Domain-Driven Design (DDD)
## Agregados:
- **Veículo**: Responsável por gerenciar informações de cadastro, edição e venda de veículos.
- **Comprador**: Responsável por gerenciar os dados dos compradores.
- **Transação de Venda**: Lida com o processo de venda, incluindo reserva e pagamento.
- **Vendedor**: Responsável pelo processo de venda, incluindo cadastro e gestão de transações.
- **Empresa de Venda**: Responsável pela administração dos vendedores e transações vinculadas à empresa.

## Entidades:
- **Veículo**: Marca, modelo, ano, cor, preço, status (disponível, reservado, vendido).
- **Comprador**: Nome, CPF, endereço, histórico de compras.
- **Transação**: Veículo, comprador, vendedor, status (iniciado, reservado, pago, cancelado).
- **Vendedor**: Nome, CPF, e-mail, telefone, empresa de venda vinculada.
- **Empresa de Venda**: Nome da empresa, CNPJ, endereço, lista de vendedores.

## Value Objects:
- **Preço**: Moeda, valor.
- **Documentação**: Dados do veículo para documentação.
- **Contato do Vendedor**: E-mail, telefone.

## Repositórios:
- Repositórios para Veículos, Compradores, Transações, Vendedores e Empresas de Venda.

## Serviços de Domínio:
- **Serviços de Transação**: Processar venda, calcular preço final, validar dados de compra e venda.
- **Serviços de Vendedor**: Cadastrar vendedor, associar vendedor à empresa, validar dados do vendedor.
- **Serviços de Empresa de Venda**: Cadastrar empresa, gerir vendedores associados, gerir transações da empresa.

## Eventos de Domínio:
- **VeiculoReservadoEvent**
- **PagamentoRecebidoEvent**
- **VeiculoVendidoEvent**
- **CompraCanceladaEvent**
- **VendedorCadastradoEvent**
- **EmpresaCadastradaEvent**

# 2. Arquitetura Hexagonal
## Camada de Domínio:
- Onde ficam os objetos e regras de negócio (entidades, agregados, serviços de domínio).

## Portas e Adaptadores:
- **Portas Primárias (Entrada)**:
   - APIs REST para interação externa (CRUD de veículos, compradores, vendedores e empresas de venda).
- **Portas Secundárias (Saída)**:
   - Repositórios para persistência de dados (veículos, compradores, vendedores, empresas de venda).
   - Integração com serviços externos, como gateway de pagamento e serviços de envio de documentos.

## Camada de Aplicação:
- Orquestração do fluxo de dados e interação com as portas e adaptadores.
- Exemplo: Quando uma transação é iniciada, o fluxo envolve a validação do veículo, comprador e vendedor, e a integração com o gateway de pagamento.

# 3. Diagrama de Entidades-Relacionamentos (DER)
- **Tabela Veículos**:
  - ID, Marca, Modelo, Ano, Cor, Preço, Status.
  
- **Tabela Compradores**:
  - ID, Nome, CPF, Endereço, Histórico de Compras.

- **Tabela Vendedores**:
  - ID, Nome, CPF, E-mail, Telefone, ID_EmpresaVenda.

- **Tabela Empresas de Venda**:
  - ID, Nome, CNPJ, Endereço.

- **Tabela Transações**:
  - ID, ID_Veículo, ID_Comprador, ID_Vendedor, Status, Data de Criação, Data de Conclusão.

- **Tabela Pagamentos**:
  - ID, ID_Transação, Valor, Status, Data de Pagamento.

# 4. Event Storming
## Eventos Importantes:
- VeiculoCadastrado
- VeiculoReservado
- PagamentoRecebido
- VeiculoVendido
- CompraCancelada
- **VendedorCadastrado**
- **EmpresaCadastrada**

## Comandos:
- CadastrarVeiculo
- ReservarVeiculo
- ProcessarPagamento
- CancelarCompra
- **CadastrarVendedor**
- **CadastrarEmpresa**

## Agregados:
- Veículo
- Comprador
- Transação
- **Vendedor**
- **Empresa de Venda**

# 5. Domain Storytelling
## Fluxo de Trabalho (Exemplo com Vendedor e Empresa de Venda):
1. **Vendedor**: Cadastra um veículo no sistema, associando-o à **Empresa de Venda**.
2. **Comprador**: Seleciona o veículo e faz uma reserva.
3. O sistema verifica a disponibilidade do veículo.
4. O **Vendedor** é notificado da reserva.
5. O **Comprador** realiza o pagamento.
6. O sistema de pagamento confirma o pagamento e a transação é concluída.
7. O status do veículo é atualizado para "Vendido".
8. A **Empresa de Venda** gera a documentação do veículo e o **Vendedor** entrega ao **Comprador**.

# 6. Justificativa da Arquitetura
- **Serverless**: Para serviços mais dinâmicos e escaláveis, como processamento de pagamento e geração de documentação.
- **Spring Boot**: Para serviços que exigem maior controle e customização, como gestão de veículos, compradores, vendedores e empresas.
- **Segurança**: IAM roles, políticas de segurança restritivas, criptografia em repouso e em trânsito para proteger dados sensíveis.

# 7. Próximos Passos
- Criar os diagramas no Miro (Domain Storytelling, Event Storming).
- Implementar os serviços conforme a arquitetura descrita.
- Criar um relatório de segurança detalhando as políticas e riscos.
