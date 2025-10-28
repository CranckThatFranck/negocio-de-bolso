# Changelog — Negócio de Bolso

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

---

## [0.1.0] - 2025-10-27

### 🎉 Lançamento Inicial - MVP (Minimum Viable Product)

Primeira versão oficial do **Negócio de Bolso**, um aplicativo Android para gestão de vendas offline para pequenos empreendedores.

### ✨ Features Principais

#### Gestão de Produtos
- Cadastro, edição e exclusão de produtos
- Controle de estoque com atualização automática
- Alerta de estoque baixo (< 10 unidades)
- Busca e filtros

#### Gestão de Clientes
- Cadastro, edição e exclusão de clientes
- Histórico de compras por cliente
- Validação de e-mail e formatação de telefone
- Busca e filtros

#### Registro de Vendas
- Criação de vendas com múltiplos produtos
- Associação opcional a clientes
- Seleção de forma de pagamento
- Cálculo automático de totais
- Atualização automática de estoque

#### Gestão de Pedidos
- Listagem e busca de pedidos
- Visualização detalhada
- Filtros por status e período
- Status: Pendente, Concluído, Cancelado

#### Sistema de Recibos
- Geração automática de recibos
- Customização do rodapé
- Compartilhamento (WhatsApp, e-mail, SMS)
- Detalhamento completo da venda

#### Interface
- Design Material 3 (Material You)
- Tema claro/escuro automático
- Navegação por abas intuitiva
- Interface responsiva
- Animações suaves

#### Segurança
- PIN de acesso (4 dígitos) opcional
- EncryptedSharedPreferences (AES256_GCM)
- Bloqueio automático ao minimizar

#### Documentação e Compliance
- **Política de Privacidade (LGPD)** completa e acessível no app
- **Guia de build/teste** (Linux + Android Studio)
- **Guia rápido de uso** com passo a passo
- **CHANGELOG** versionado

### 🏗️ Tecnologias

- **Kotlin** 1.9.23
- **Jetpack Compose** (Material 3)
- **Room Database** 2.6.1
- **Coroutines & Flow**
- **Clean Architecture** (data/domain/presentation)
- **Min SDK 23** (Android 6.0) | **Target SDK 34** (Android 14)

### 🧪 Testes

- **64 testes unitários** (54% cobertura geral)
- **11 smoke tests** em 6 configurações (API 23/29/34 × densidades)
- **100% cobertura** em ClientRepository e PaymentMethodRepository
- **CI/CD** com GitHub Actions

### 📊 Métricas

- **~15.000 linhas** de código (produção)
- **15+ telas** navegáveis
- **7 features** principais
- **APK ~8 MB** (debug)

### ⚠️ Limitações Conhecidas

- Sem sincronização entre dispositivos
- Sem backup automático na nuvem
- Sem edição de pedidos finalizados
- Sem exportação de dados (CSV/Excel)
- Sem relatórios avançados
- Sem suporte a múltiplos usuários

### 📋 Próximos Passos

**v0.2.0**: Exportação de dados, relatórios avançados, edição de pedidos  
**v0.3.0**: Sincronização multi-dispositivo, impressoras Bluetooth, scanner de códigos

### 📝 Issues Resolvidas (Milestone 7)

- #31: Cobertura mínima em DAOs/repos (>70% nos críticos) ✅
- #32: Smoke tests em emuladores API 23/29/34 e 2 densidades ✅
- #34: Guia de build/teste (Linux + Android Studio) ✅
- #35: Guia rápido de uso do MVP ✅
- #36: Política de Privacidade (LGPD) - documento e tela no app ✅
- #37: Changelog v0.1.0 ✅

---

## [1.0.0-milestone5] - 2025-10-27

### Adicionado
- **Autenticação com PIN de 6 dígitos**
  - Armazenamento seguro com `EncryptedSharedPreferences` (AES256_GCM)
  - Hash SHA-256 do PIN para validação
  - Tela de bloqueio (`PinLockScreen`) ao iniciar o app
  - Tela de configuração (`SetupPinScreen`) em Configurações → Segurança
  - Diálogo opcional no primeiro uso
  - Suporte a ativar/desativar PIN
  - Indicadores visuais de preenchimento do PIN

- **Acessibilidade (TalkBack)**
  - ContentDescription em 40+ ícones e botões interativos
  - Arquivo centralizado `AccessibilityLabels.kt` com constantes reutilizáveis
  - Labels para navegação, ações e contextos específicos
  - Contraste WCAG AA garantido pelo tema Material 3

- **Tema Material 3 com Dark Mode**
  - Cores da marca: Verde `#2E7D32` (primária) e Azul `#4FC3F7` (secundária)
  - Light e Dark ColorSchemes completos (24 cores cada)
  - Detecção automática do tema do sistema
  - Status bar adaptável ao tema
  - Typography scale Material 3 completo
  - Suporte opcional a Dynamic Color (Android 12+)
  - Documentação completa em `docs/THEME.md`

### Corrigido
- Bug de formas de pagamento duplicadas em instalação limpa
  - Movida inicialização de dados para Migration 7→8
  - Removida lógica duplicada do SaleFormViewModel
- Campo de confirmação de PIN que não aceitava input
- Diálogo de primeiro uso agora aparece corretamente

### Commits
- `5a4145d` - feat: implement Material 3 theme with dark mode support
- `5b218e9` - feat: add TalkBack accessibility support
- `49efcc4` - fix: PIN confirmation field and first launch dialog
- `59ca81e` - feat: implement PIN authentication with EncryptedSharedPreferences

---

## [1.0.0-milestone4] - 2025-10-27

### Adicionado
- **Sistema de Alertas de Estoque Baixo**
  - Campo `low_stock_threshold` (limite mínimo) em produtos (padrão: 10)
  - Tela dedicada `LowStockScreen` mostrando produtos que precisam reposição
  - Card de alerta na Home com quantidade de produtos abaixo do limite
  - Atalho "Ver produtos" no card de alerta
  - Validação de limite >= 0 no formulário de produtos

- **Sistema de Pedidos/Encomendas**
  - Módulo completo para gerenciar pedidos de clientes
  - Estados: Aberto, Parcial, Concluído
  - Controle de entregas (quantidades solicitadas vs. entregues)
  - Cálculo automático de status e totais
  - Filtro por status na listagem
  - Formulário com adição/remoção de itens e notas

- **Busca e Filtros Aprimorados**
  - Produtos: Busca com debounce (250ms) + filtro por categoria
  - Clientes: Busca por nome, telefone ou email
  - Vendas: Busca por cliente + filtros de data (inicial/final)
  - Botões para limpar filtros de data

- **Melhorias no Formulário de Vendas**
  - Formas de pagamento personalizáveis
  - Campo de valor pago e cálculo de troco (pagamento em dinheiro)
  - Gerenciamento de formas de pagamento em Configurações
  - Adicionar/remover métodos customizados
  - Validação para impedir exclusão de métodos em uso

### Alterado
- Migration do banco de dados para v7 (adiciona `low_stock_threshold`)
- Migration v5→6 adiciona tabelas de pedidos (`orders` e `order_items`)
- Migration v4→5 cria tabela `payment_methods`

### Commits
- `[commit-hash]` - feat: add low stock alerts and threshold management
- `[commit-hash]` - feat: implement orders/encomendas system
- `[commit-hash]` - feat: add search and filters to products/clients/sales
- `[commit-hash]` - feat: add payment methods management and change calculation

---

## [1.0.0-milestone3] - 2025-10-26

### Adicionado
- **Tela de Recibo** (`ReceiptScreen`)
  - Exibição completa com itens, totais e rodapé dinâmico
  - Salvar recibo como imagem (fundo térmico `#cfd4b6`)
  - Compartilhar recibo via apps do sistema
  - Captura com coordenadas relativas e crop nos bounds do Card
  - Compatibilidade MediaStore (Android Q+) e FileProvider

- **Rodapé do Recibo Editável**
  - Configuração persistida via DataStore (`receipt_footer_text`)
  - Editor em Configurações → Recibo

- **Lógica Transacional para Vendas**
  - `insertSaleWithItemsAndStock`: Criação atômica de venda + ajuste de estoque
  - `updateSaleWithItemsAndStock`: Atualização com reconciliação de estoque
  - Proteção contra estoque insuficiente
  - Rollback automático em caso de erro

- **Testes de Integração**
  - `SaleRepositoryIntegrationTest`: Cobertura de fluxos de venda
  - Testes de happy path e cenários de falha
  - Framework: Robolectric + Room + Coroutines Test

- **Melhorias de UX**
  - Snackbar pós-venda com ação "Ver recibo"
  - Botões de ação movidos para topo das telas
  - Atalho "Iniciar Venda" na Home abre formulário diretamente

- **Ferramentas de Desenvolvimento**
  - `scripts/launch-app.sh`: Build/Install/Launch automatizado via ADB

### Alterado
- Botões FAB substituídos por botões no topo das telas
- Melhorada acessibilidade dos botões de ação

---

## [1.0.0-milestone2] - 2025-10-26

### Adicionado
- **Cadastro de Produtos**
  - Formulário completo: nome, categoria, preço, custo, quantidade
  - Validação de campos obrigatórios
  - Edição e exclusão de produtos
  - Listagem com informações financeiras

- **Cadastro de Clientes**
  - Formulário: nome, telefone, email
  - Máscara de telefone no padrão brasileiro
  - Validação de email
  - Edição e exclusão de clientes

- **Navegação Principal**
  - Bottom Navigation Bar
  - Rotas para Produtos, Clientes e Vendas
  - NavGraph com passagem de parâmetros

- **Persistência Local**
  - Room Database com migrações versionadas
  - DAOs para Products e Clients
  - Repositórios implementados

### Commits
- `[commit-hash]` - feat: add products CRUD
- `[commit-hash]` - feat: add clients CRUD with validation
- `[commit-hash]` - feat: implement navigation and bottom bar

---

## [1.0.0-milestone1] - 2025-10-25

### Adicionado
- **Estrutura Inicial do Projeto**
  - Arquitetura Clean (domain/data/presentation)
  - Módulos: app, core/data, core/domain
  - Configuração Gradle KTS
  - Jetpack Compose setup

- **CI/CD**
  - GitHub Actions workflow (`android-ci.yml`)
  - Build automático em push/PR

- **Documentação**
  - README.md inicial
  - Branding.md com identidade visual
  - Estrutura docs/

---

## Tipos de Mudanças

- **Adicionado**: Novas funcionalidades
- **Alterado**: Mudanças em funcionalidades existentes
- **Descontinuado**: Funcionalidades que serão removidas
- **Removido**: Funcionalidades removidas
- **Corrigido**: Correções de bugs
- **Segurança**: Vulnerabilidades corrigidas
