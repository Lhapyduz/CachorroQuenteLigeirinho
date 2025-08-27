# Sistema ERP Dog Ligeirinho

## 1. Visão Geral

O Dog Ligeirinho é um sistema ERP completo para gerenciamento de negócio de cachorro quente, com controle de estoque, pedidos de clientes, registro de vendas e geração de relatórios.

### 1.1 Objetivos do Sistema
- Controle de estoque de ingredientes e produtos
- Interface para clientes selecionarem pedidos
- Registro completo de todas as vendas
- Geração de relatórios diários, semanais, quinzenais e mensais
- Design moderno com tema vermelho e detalhes amarelos

### 1.2 Público-Alvo
- Donos de negócio de cachorro quente
- Funcionários que atendem os clientes
- Clientes que fazem pedidos

### 1.3 Escopo do Projeto
- Sistema web responsivo para administradores
- Aplicativo móvel para clientes
- Integração em tempo real entre todos os componentes
- Banco de dados centralizado

## 2. Arquitetura do Sistema

### 2.1 Arquitetura Geral
```
[Cliente Web/Mobile] ←→ [API Gateway] ←→ [Serviços Backend] ←→ [Banco de Dados]
                                          ↑
                                   [Serviços de Relatórios]
                                          ↑
                                   [Serviços de Notificação]
```

### 2.2 Tecnologias Sugeridas
- Frontend: React Native (móvel) + React (web)
- Backend: Node.js com Express
- Banco de Dados: PostgreSQL
- Autenticação: JWT
- Relatórios: Biblioteca de geração de PDF
- Hospedagem: Docker containers
- CI/CD: GitHub Actions
- Testes: Jest e Cypress
- Cache: Redis para dados frequentes
- Mensageria: RabbitMQ para processos assíncronos

## 3. Funcionalidades Principais

### 3.1 Gestão de Estoque
- Cadastro de ingredientes com unidades de medida
- Controle de quantidades disponíveis em tempo real
- Alertas de estoque baixo configuráveis
- Histórico de movimentações de entrada e saída
- Integração automática com pedidos para redução de estoque
- Relatórios de consumo de ingredientes

### 3.2 Sistema de Pedidos
- Catálogo de produtos com fotos e descrições
- Interface de seleção de pedidos intuitiva
- Personalização de itens (adicionar/remover ingredientes)
- Acompanhamento de status do pedido em tempo real
- Histórico de pedidos por cliente
- Impressão de comandas para cozinha

### 3.3 Registro de Vendas
- Registro automático de vendas ao finalizar pedido
- Detalhamento de itens vendidos com preços
- Valores totais por venda (subtotal, descontos, total)
- Histórico de transações com filtros
- Integração com métodos de pagamento (dinheiro, cartão, pix)
- Cancelamento e reembolso de vendas

### 3.4 Relatórios
- Relatórios diários de vendas e produtos
- Relatórios semanais de desempenho
- Relatórios quinzenais de consumo de estoque
- Relatórios mensais financeiros
- Análise de produtos mais vendidos por período
- Faturamento por período e método de pagamento
- Relatórios exportáveis em PDF e Excel
- Gráficos de vendas e tendências

## 4. Design e Interface

### 4.1 Paleta de Cores
- Cor primária: Vermelho (#DC143C) - para botões e elementos principais
- Cor secundária: Amarelo (#FFD700) - para detalhes e elementos de destaque
- Cores complementares: Branco (#FFFFFF) para fundos e preto (#000000) para textos
- Cores de status: Verde para sucesso, vermelho para erros, azul para informações

### 4.2 Componentes da Interface

#### 4.2.1 Dashboard Administrativo
- Resumo de vendas do dia em tempo real
- Indicadores de desempenho (KPIs)
- Gráficos de vendas por período
- Alertas de estoque baixo
- Pedidos pendentes
- Filtros por data e período

#### 4.2.2 Interface de Pedidos para Clientes
- Catálogo visual com fotos dos produtos
- Carrinho de compras flutuante
- Processo de checkout simplificado
- Acompanhamento do status do pedido
- Histórico de pedidos
- Recomendações personalizadas

#### 4.2.3 Telas de Gerenciamento de Estoque
- Lista de ingredientes com quantidades
- Filtros e busca
- Formulários para entrada de mercadorias
- Histórico de movimentações
- Gráficos de consumo

#### 4.2.4 Visualização de Relatórios
- Painéis com filtros por data
- Gráficos interativos
- Tabelas com dados detalhados
- Opções de exportação
- Comparação entre períodos

### 4.3 Princípios de Design
- Interface limpa e intuitiva
- Design responsivo para todos os dispositivos
- Ícones e elementos visuais consistentes
- Tipografia legível
- Feedback visual para ações do usuário
- Acessibilidade para usuários com deficiência
- Animações sutis para melhor experiência
- Design consistente entre web e mobile

## 5. Modelo de Dados

### 5.1 Entidades Principais
- Usuários (administradores, funcionários, clientes)
- Produtos (cachorros quentes e outros itens)
- Ingredientes
- Estoque
- Pedidos
- Itens de pedido
- Vendas
- Relatórios

### 5.2 Diagrama Entidade-Relacionamento
```mermaid
erDiagram
    USUARIOS ||--o{ PEDIDOS : faz
    PEDIDOS ||--o{ ITENSPEDIDO : contem
    PRODUTOS ||--o{ ITENSPEDIDO : inclui
    INGREDIENTES ||--o{ ESTOQUE : possui
    PEDIDOS ||--|| VENDAS : gera
    PRODUTOS }o--o{ INGREDIENTES : composto
    
    USUARIOS {
        int id
        string nome
        string email
        string senha
        string tipo
    }
    
    PRODUTOS {
        int id
        string nome
        string descricao
        decimal preco
        string categoria
    }
    
    INGREDIENTES {
        int id
        string nome
        string unidadeMedida
    }
    
    ESTOQUE {
        int id
        int ingredienteId
        decimal quantidade
        datetime dataAtualizacao
    }
    
    PEDIDOS {
        int id
        int usuarioId
        datetime dataPedido
        string status
        decimal valorTotal
    }
    
    ITENSPEDIDO {
        int id
        int pedidoId
        int produtoId
        int quantidade
        decimal precoUnitario
    }
    
    VENDAS {
        int id
        int pedidoId
        datetime dataVenda
        decimal valorTotal
        string metodoPagamento
    }
```

### 5.3 Descrição das Tabelas

**Tabela Usuários**
- id: Identificador único do usuário
- nome: Nome completo do usuário
- email: E-mail para login
- senha: Senha criptografada
- tipo: Tipo de usuário (admin, funcionario, cliente)

**Tabela Produtos**
- id: Identificador único do produto
- nome: Nome do produto (ex: Cachorro Quente Tradicional)
- descricao: Descrição dos ingredientes
- preco: Preço de venda
- categoria: Categoria do produto

**Tabela Ingredientes**
- id: Identificador único do ingrediente
- nome: Nome do ingrediente
- unidadeMedida: Unidade de medida (kg, g, unidade, etc.)

**Tabela Estoque**
- id: Identificador único do registro
- ingredienteId: Referência ao ingrediente
- quantidade: Quantidade disponível
- dataAtualizacao: Data da última atualização

**Tabela Pedidos**
- id: Identificador único do pedido
- usuarioId: Cliente que fez o pedido
- dataPedido: Data e hora do pedido
- status: Status atual (pendente, preparando, pronto, entregue)
- valorTotal: Valor total do pedido

**Tabela ItensPedido**
- id: Identificador único do item
- pedidoId: Pedido ao qual pertence
- produtoId: Produto selecionado
- quantidade: Quantidade solicitada
- precoUnitario: Preço unitário no momento da compra

## 6. Casos de Uso

### 6.1 Casos de Uso Administrativos

#### 6.1.1 Gerenciar Produtos
- **Ator**: Administrador
- **Descrição**: Cadastrar, editar e remover produtos do cardápio
- **Pré-condições**: Usuário autenticado como administrador
- **Fluxo principal**:
  1. Administrador acessa o painel de produtos
  2. Seleciona a opção de adicionar/editar produto
  3. Preenche as informações do produto
  4. Salva as alterações
- **Pós-condições**: Produto adicionado/atualizado no sistema

#### 6.1.2 Gerenciar Estoque
- **Ator**: Administrador
- **Descrição**: Controlar a quantidade de ingredientes disponíveis
- **Pré-condições**: Usuário autenticado como administrador
- **Fluxo principal**:
  1. Administrador acessa o painel de estoque
  2. Visualiza a lista de ingredientes
  3. Atualiza quantidades conforme entrada de mercadorias
  4. Sistema gera alertas para estoque baixo
- **Pós-condições**: Estoque atualizado

#### 6.1.3 Visualizar Relatórios
- **Ator**: Administrador
- **Descrição**: Acessar relatórios de vendas por diferentes períodos
- **Pré-condições**: Usuário autenticado como administrador
- **Fluxo principal**:
  1. Administrador acessa o painel de relatórios
  2. Seleciona o período desejado
  3. Sistema gera o relatório
  4. Administrador visualiza ou exporta o relatório
- **Pós-condições**: Relatório gerado e disponível

### 6.2 Casos de Uso para Clientes

#### 6.2.1 Realizar Pedido
- **Ator**: Cliente
- **Descrição**: Selecionar produtos e realizar pedido
- **Pré-condições**: Cliente cadastrado e logado
- **Fluxo principal**:
  1. Cliente acessa o cardápio
  2. Seleciona produtos desejados
  3. Personaliza os itens conforme preferência
  4. Confirma o pedido e realiza pagamento
  5. Recebe confirmação do pedido
- **Pós-condições**: Pedido registrado no sistema

#### 6.2.2 Acompanhar Pedido
- **Ator**: Cliente
- **Descrição**: Visualizar o status atual do pedido
- **Pré-condições**: Cliente com pedido em andamento
- **Fluxo principal**:
  1. Cliente acessa a seção de pedidos
  2. Visualiza o status atual do pedido
  3. Recebe atualizações em tempo real
- **Pós-condições**: Cliente informado sobre o status do pedido

## 7. Requisitos Técnicos

### 7.1 Requisitos Funcionais
- RF001: Cadastrar e gerenciar produtos
- RF002: Controlar estoque de ingredientes
- RF003: Permitir pedidos via interface web/app
- RF004: Registrar todas as vendas
- RF005: Gerar relatórios em diferentes períodos
- RF006: Autenticação de usuários
- RF007: Personalizar produtos com ingredientes
- RF008: Processar pagamentos
- RF009: Enviar notificações de status
- RF010: Exportar relatórios em diferentes formatos
- RF011: Personalizar interface com tema vermelho e amarelo
- RF012: Controlar permissões por tipo de usuário

### 7.2 Requisitos Não-Funcionais
- RNF001: Interface responsiva para dispositivos móveis
- RNF002: Tempo de resposta inferior a 2 segundos
- RNF003: Sistema disponível 99% do tempo
- RNF004: Design atrativo com tema vermelho e amarelo
- RNF005: Suporte a múltiplos usuários simultâneos
- RNF006: Backup automático de dados
- RNF007: Criptografia de dados sensíveis
- RNF008: Compatibilidade com principais navegadores
- RNF009: Escalabilidade para períodos de pico
- RNF010: Tempo de recuperação inferior a 30 minutos

## 8. API Endpoints

### 8.1 Autenticação
- `POST /api/auth/login` - Login de usuário
- `POST /api/auth/register` - Registro de novo usuário
- `GET /api/auth/profile` - Perfil do usuário
- `POST /api/auth/logout` - Logout

### 8.2 Produtos
- `GET /api/products` - Listar todos os produtos
- `GET /api/products/:id` - Obter detalhes de um produto
- `POST /api/products` - Criar novo produto
- `PUT /api/products/:id` - Atualizar produto
- `DELETE /api/products/:id` - Remover produto

### 8.3 Pedidos
- `GET /api/orders` - Listar todos os pedidos
- `GET /api/orders/:id` - Obter detalhes de um pedido
- `POST /api/orders` - Criar novo pedido
- `PUT /api/orders/:id/status` - Atualizar status do pedido

### 8.4 Estoque
- `GET /api/inventory` - Listar estoque
- `GET /api/inventory/:id` - Obter detalhes de item de estoque
- `POST /api/inventory` - Adicionar item ao estoque
- `PUT /api/inventory/:id` - Atualizar item de estoque

### 8.5 Relatórios
- `GET /api/reports/daily` - Relatório diário
- `GET /api/reports/weekly` - Relatório semanal
- `GET /api/reports/biweekly` - Relatório quinzenal
- `GET /api/reports/monthly` - Relatório mensal
- `GET /api/reports/sales` - Relatório de vendas com filtros

## 9. Segurança

- Autenticação de usuários com JWT
- Criptografia de senhas com bcrypt
- Criptografia de dados sensíveis em trânsito (HTTPS)
- Controle de acesso por perfis (administrador, funcionário, cliente)
- Proteção contra ataques comuns (SQL Injection, XSS)
- Validação de entrada de dados
- Limitação de tentativas de login
- Logs de auditoria para ações críticas

## 10. Testes

### 10.1 Testes Unitários
- Validação de regras de negócio de cálculo de preços
- Testes de API para todas as rotas
- Testes de funções de cálculo de estoque
- Validação de regras de autenticação
- Testes de validação de dados de entrada

### 10.2 Testes de Integração
- Fluxo completo de pedidos (criação, pagamento, preparação, entrega)
- Integração com sistema de estoque (redução automática)
- Geração de relatórios com dados reais
- Integração com métodos de pagamento
- Sincronização entre interfaces administrativa e cliente

### 10.3 Testes de Usabilidade
- Avaliação da interface com usuários reais (funcionários e clientes)
- Verificação de acessibilidade em diferentes dispositivos
- Testes de desempenho em condições de pico
- Avaliação da experiência do cliente no processo de pedido
- Testes A/B para elementos de interface críticos

### 10.4 Testes de Segurança
- Testes de penetração
- Validação de autenticação e autorização
- Verificação de proteção contra ataques comuns
- Testes de validação de entrada de dados

### 10.5 Ambientes de Teste
- Desenvolvimento: Ambiente local dos desenvolvedores
- Staging: Ambiente de pré-produção
- Produção: Ambiente real com dados reais

## 11. Plano de Implementação

### 11.1 Fase 1: Backend e Banco de Dados (4 semanas)
- Desenvolvimento da API REST
- Modelagem e implementação do banco de dados
- Sistema de autenticação e autorização
- CRUD de entidades principais

### 11.2 Fase 2: Interface Administrativa (3 semanas)
- Dashboard de controle com métricas em tempo real
- Módulo de gestão de estoque com alertas
- Sistema de relatórios com filtros
- Interface para gerenciamento de produtos

### 11.3 Fase 3: Interface para Clientes (3 semanas)
- Catálogo de produtos com fotos
- Sistema de pedidos intuitivo
- Acompanhamento de status em tempo real
- Histórico de pedidos

### 11.4 Fase 4: Testes e Implantação (2 semanas)
- Testes de integração
- Testes de usabilidade
- Ajustes finais
- Implantação em ambiente de produção

## 12. Métricas de Desempenho e KPIs

### 12.1 Métricas Técnicas
- Tempo de resposta médio: < 2 segundos
- Disponibilidade do sistema: 99%
- Tempo de carregamento da interface: < 3 segundos
- Taxa de sucesso de transações: > 99.5%
- Tempo de recuperação após falha: < 30 minutos

### 12.2 KPIs de Negócio
- Número de pedidos por hora
- Ticket médio por pedido
- Tempo médio de preparação
- Taxa de conversão de pedidos
- Produtos mais vendidos
- Faturamento por período
- Margem de lucro por produto

## 13. Manutenção e Suporte

### 13.1 Monitoramento
- Monitoramento de desempenho
- Alertas de erros em produção
- Monitoramento de uso de recursos
- Monitoramento de segurança

### 13.2 Atualizações
- Atualizações de segurança regulares
- Novas funcionalidades conforme necessidade
- Melhorias de desempenho
- Atualizações de dependências

### 13.3 Suporte
- Documentação técnica
- Suporte para usuários
- Processo de reporte de bugs
- Treinamento para novos usuários

## 14. Considerações Finais

O sistema ERP Dog Ligeirinho foi projetado para atender todas as necessidades de um negócio de cachorro quente moderno, com foco em eficiência operacional, experiência do cliente e inteligência de negócios através de relatórios detalhados. A arquitetura escalável permite o crescimento do negócio, enquanto a interface intuitiva facilita a adoção por funcionários e clientes.