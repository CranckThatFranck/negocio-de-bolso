# Negócio de Bolso

Vender, controlar, crescer.

Projeto Android local para gerenciar vendas, estoque, clientes e arrecadação.
Objetivo: rodar 100% local no smartphone, com foco em escalabilidade futura e facilidade de desenvolvimento individual.

Visão rápida
- Linguagem: Kotlin
- UI: Jetpack Compose
- Arquitetura: Clean Architecture (domain / data / presentation) + MVVM
- DB: Room (migrations versionadas) — considerar SQLCipher para encriptação
- Modular: core/{common,data,domain}, features/{inventory,sales,clients,reports}, app/

Estrutura inicial incluída neste repositório
- app/ — módulo Android mínimo (exemplo Compose + Activity)
- core/ (declarado no settings.gradle.kts; adicione módulos depois)
- features/ (declarado no settings.gradle.kts; adicione módulos depois)
 - .github/workflows/android-ci.yml — pipeline CI mínima
 - docs/ — documentação (ver `docs/README.md`)

## Documentação


## Milestone M2 — Navegação + Cadastro (CONCLUÍDO)

Status: Concluído em 26 de outubro de 2025

O que foi feito (explicação simples):
- Adicionamos telas para listar e cadastrar produtos e clientes.
- Os cadastros salvam os dados no próprio celular (banco local) — nenhuma informação sai do aparelho.
- Foi implementado o fluxo completo de criar, editar, listar e excluir (CRUD) para produtos e clientes.
- Para clientes, o campo de telefone tem máscara visual no padrão brasileiro (ex.: (48)99614-8587) e o e-mail tem validação.
- Para produtos, preços são exibidos no formato financeiro brasileiro (R$ 25,00) e há validação básica nos formulários.

Por que isto importa para usuários leigos:
- Agora você pode registrar seus produtos e clientes diretamente no app e consultá-los rapidamente.
- Os dados ficam guardados no celular e são usados pelo app para registrar vendas e gerar recibos no próximo passo do projeto.

Como testar rapidamente:
1. Rode o app no Android Studio ou instale o APK de debug em `app/build/outputs/apk/debug/app-debug.apk`.
2. No menu inferior, toque em "Produtos" para testar cadastro/listagem de produtos.
3. Toque em "Clientes" para adicionar/editar/excluir clientes.

Se quiser suporte para exportar ou sincronizar os dados, avise que planejo esses recursos nas próximas milestones.

## Ícones e identidade

## Milestone M3 — Recibos, persistência e melhorias de UX (CONCLUÍDO)

Status: Concluído em 26 de outubro de 2025

Principais mudanças e novas funcionalidades (resumo):
- Tela de Recibo (`ReceiptScreen`): exibe recibo completo, itens, totais, pagos e rodapé dinâmico.
- Salvar/compartilhar recibo como imagem: captura a área do recibo, aplica cor de fundo estilo "papel térmico" `#cfd4b6` e salva/compartilha usando MediaStore ou FileProvider (compatibilidade retroativa).
- Rodapé do recibo editável: nova configuração em `Settings` persistida via DataStore (chave `receipt_footer_text`).
- Lógica transacional para vendas: métodos `insertSaleWithItemsAndStock` e `updateSaleWithItemsAndStock` garantem ajuste de estoque atômico com proteção contra estoque insuficiente.
- Testes de integração: testes para fluxo completo de venda e atualização de estoque (cobrem happy path e falhas que fazem rollback).
- Atalho e feedback pós-venda: ao salvar venda mostramos snackbar com ação rápida "Ver recibo" que abre o recibo recém-criado/atualizado.
- Melhorias de acessibilidade/UX:
	- Botões de ação (Cadastrar/Iniciar) movidos do FAB inferior para botões azuis no topo das telas de Produtos, Clientes e Vendas.
	- Atalho "Iniciar Venda" na tela inicial agora abre diretamente o formulário de venda.
- Ferramenta para desenvolvedores: `scripts/launch-app.sh` — constrói, instala e inicia o app via ADB automaticamente.

Arquivos e locais relevantes (exemplos):
- `app/src/main/java/com/negociodebolso/app/ui/screens/ReceiptScreen.kt` — UI do recibo e lógica de captura/compartilhamento
- `app/src/main/java/com/negociodebolso/app/ui/screens/sales/ReceiptViewModel.kt` — ViewModel do recibo (sale/items/footer)
- `app/src/main/java/com/negociodebolso/app/utils/ImageShareUtils.kt` — utilitários para salvar/compartilhar imagens (MediaStore/FileProvider)
- `app/src/main/java/com/negociodebolso/app/data/SettingsRepository.kt` — DataStore para o rodapé do recibo
- `core/data/src/main/java/.../SaleRepositoryImpl.kt` — métodos transacionais de persistência e ajuste de estoque
- `core/data/src/test/.../SaleRepositoryIntegrationTest.kt` — testes de integração do fluxo de vendas
- `scripts/launch-app.sh` — script para build/install/launch via ADB

Como testar as mudanças rapidamente:
1. Rode os testes da JVM (módulos core): `./gradlew test` — os testes de integração adicionados devem passar.
2. Construa e instale o app: `./scripts/launch-app.sh` (o script detecta `adb` e instala no emulador ou dispositivo conectado).
3. Fluxo manual de verificação:
	 - Cadastre um produto e um cliente (se necessário).
	 - Inicie uma nova venda, adicione itens e finalize a venda.
	 - Ao salvar, observe o snackbar de sucesso com a ação "Ver recibo"; clique para abrir o recibo.
	 - Na tela de recibo, use "Salvar" e "Compartilhar" — a imagem gerada deve conter somente o recibo com o fundo `#cfd4b6`.

Notas técnicas e observações:
- A captura da imagem do recibo foi ajustada para usar coordenadas relativas à raiz (`positionInRoot`) e para rastrear diretamente os bounds do `Card` que contém o recibo — isso evita cortes e áreas brancas adicionais.
- Para compatibilidade com Android Q+ usamos MediaStore; para < Q é usado um arquivo compartilhado via FileProvider. Veja `AndroidManifest.xml` e `res/xml/file_paths.xml`.
- A persistência e reconciliação de estoque é feita em transação Room (`db.withTransaction`) para garantir consistência.
- Pequenos polimentos ainda possíveis: salvar o rodapé ao pressionar IME Done, e ajustar ícones de navegação (já convertido para `Icons.AutoMirrored.Filled.ArrowBack`).

Se quiser que eu gere também um changelog mais formal (links para commits/PRs) ou um resumo em inglês, eu preparo em seguida.

## Milestone M4 — Estoque baixo, pedidos e melhorias de busca (CONCLUÍDO)

Status: Concluído em 27 de outubro de 2025

Principais recursos implementados:

### 1. **Alertas de Estoque Baixo**
- Sistema de monitoramento de estoque com limite configurável por produto
- Tela dedicada "Estoque Baixo" (`LowStockScreen`) exibindo produtos que precisam de reposição
- Card de alerta na Home mostrando quantidade de produtos com estoque baixo
- Campo `low_stock_threshold` (limite mínimo) adicionado aos produtos (padrão: 10 unidades)
- Validação no formulário de produtos para garantir limite >= 0

### 2. **Sistema de Pedidos/Encomendas**
- Módulo completo para gerenciar pedidos de clientes
- Estados de pedido: Aberto, Parcial, Concluído
- Controle de entregas: registrar quantidades entregues vs. solicitadas
- Cálculo automático de totais e rastreamento de valores
- Filtro por status de pedido na listagem
- Tela de formulário com adição/remoção de itens e notas

### 3. **Busca e Filtros Aprimorados**
- **Produtos**: Busca com debounce (250ms) e filtro por categoria
- **Clientes**: Busca por nome, telefone ou email
- **Vendas**: Busca por cliente e filtros de data (inicial/final)
- Botões para limpar filtros de data
- Interface responsiva com feedback visual

### 4. **Melhorias no Formulário de Vendas**
- Formas de pagamento personalizáveis
- Campo de valor pago e cálculo de troco (para pagamento em dinheiro)
- Gerenciamento de formas de pagamento em Configurações
- Adicionar/remover métodos de pagamento customizados
- Validação para impedir exclusão de métodos em uso

Arquivos e componentes principais:
- `app/src/main/java/com/negociodebolso/app/ui/screens/LowStockScreen.kt` — Tela de produtos com estoque baixo
- `app/src/main/java/com/negociodebolso/app/ui/screens/home/LowStockAlertCard.kt` — Card de alerta na Home
- `app/src/main/java/com/negociodebolso/app/ui/screens/OrdersScreen.kt` — Listagem de pedidos
- `app/src/main/java/com/negociodebolso/app/ui/screens/orders/OrderFormScreen.kt` — Formulário de pedidos
- `app/src/main/java/com/negociodebolso/app/ui/screens/sales/SaleFormScreen.kt` — Formas de pagamento e troco
- `core/data/.../database/AppDatabase.kt` — Migrações 5→6 (pedidos) e 6→7 (low_stock_threshold)
- `core/domain/.../model/Order.kt` e `OrderItem.kt` — Modelos de domínio

Como testar:
1. **Estoque Baixo**: Cadastre produtos com quantidade abaixo do limite (padrão 10) e veja o alerta na Home
2. **Pedidos**: Crie um pedido, adicione produtos e marque entregas parciais/completas
3. **Busca**: Teste as buscas em Produtos (por nome/categoria), Clientes (nome/telefone/email) e Vendas (por cliente/data)
4. **Formas de Pagamento**: Crie uma venda com pagamento em "Dinheiro" e veja o cálculo de troco

## Milestone M5 — PIN, Acessibilidade e Tema Material 3 (CONCLUÍDO)

Status: Concluído em 27 de outubro de 2025

Principais recursos implementados:

### 1. **Autenticação com PIN**
- Sistema de segurança com PIN de 6 dígitos
- Armazenamento seguro usando `EncryptedSharedPreferences` com AES256_GCM
- Hash SHA-256 do PIN para validação
- Tela de bloqueio (`PinLockScreen`) ao iniciar o app
- Tela de configuração de PIN (`SetupPinScreen`) nas Configurações
- Diálogo opcional no primeiro uso perguntando se deseja criar PIN
- Suporte a ativar/desativar PIN
- Indicadores visuais de preenchimento do PIN

### 2. **Acessibilidade (TalkBack/Contraste)**
- ContentDescription adicionado em todos os ícones interativos (40+ componentes)
- Arquivo centralizado `AccessibilityLabels.kt` com constantes reutilizáveis
- Labels descritivos para:
  - Navegação (voltar, configurações, segurança)
  - Ações (adicionar, excluir, buscar, limpar filtros)
  - Contexto específico (produtos, clientes, pedidos, datas, PIN)
- Contraste WCAG AA garantido pelo tema Material 3
- Testado com TalkBack no emulador

### 3. **Tema Material 3 com Dark Mode**
- Tema completo Material 3 com cores da marca Negócio de Bolso
- **Cores Primárias**: Verde `#2E7D32` (identidade da marca)
- **Cores Secundárias**: Azul claro `#4FC3F7`
- **Dark Mode** automático com detecção do sistema
- Light e Dark ColorSchemes completos (24 cores cada)
- Status bar adaptável ao tema
- Tipografia Material 3 (Typography scale completo)
- Suporte opcional a Dynamic Color (Android 12+)
- Todos os contrastes atendem WCAG AA (4.5:1 mínimo)

### 4. **Correções Importantes**
- Fix: Formas de pagamento duplicadas em instalação limpa (migração 7→8)
- Fix: Campo de confirmação de PIN não aceitava input
- Melhoria: Lógica de inicialização de dados movida para migrações do banco

Arquivos e componentes principais:
- `app/src/main/java/com/negociodebolso/app/ui/screens/PinLockScreen.kt` — Tela de bloqueio com PIN
- `app/src/main/java/com/negociodebolso/app/ui/screens/pin/SetupPinScreen.kt` — Configuração de PIN
- `app/src/main/java/com/negociodebolso/app/security/PinManager.kt` — Gerenciamento seguro de PIN
- `app/src/main/java/com/negociodebolso/app/ui/accessibility/AccessibilityLabels.kt` — Labels centralizados
- `app/src/main/java/com/negociodebolso/app/ui/theme/Theme.kt` — Tema Material 3
- `app/src/main/java/com/negociodebolso/app/ui/theme/Color.kt` — Paleta de cores light/dark
- `app/src/main/java/com/negociodebolso/app/ui/theme/Type.kt` — Tipografia
- `docs/THEME.md` — Documentação completa do tema

Como testar:
1. **PIN**: 
   - Primeiro uso: Aceite criar PIN no diálogo inicial
   - Configure PIN nas Configurações → Segurança
   - Feche e reabra o app para ver a tela de bloqueio
   - Digite o PIN correto para desbloquear
   
2. **Acessibilidade**:
   - Ative TalkBack: `adb shell settings put secure enabled_accessibility_services com.google.android.marvin.talkback/com.google.android.marvin.talkback.TalkBackService`
   - Navegue pelo app e ouça as descrições dos ícones e botões
   
3. **Dark Mode**:
   - Ativar: `adb shell "cmd uimode night yes"`
   - Desativar: `adb shell "cmd uimode night no"`
   - Ou mude nas configurações do dispositivo/emulador


## Milestones M6–M8 e Ajustes Finais do MVP (CONCLUÍDO)

Status: Concluído em 27 de outubro de 2025

Resumo objetivo do que entrou nesse período:

### Relatórios
- Troca de campos manuais por DateRangePicker (Material 3), com localização PT-BR e headline ajustada
- Filtros por forma de pagamento e por cliente diretamente na tela
- Agregações de desempenho: totais por dia via SQL (para bases grandes)
- Exportações: CSV e PDF com paginação, cabeçalhos e melhor formatação

### Backup e Restauração (Configurações)
- Exportação/Importação local via JSON (Gson) usando o SAF
- Seleção por tipo (Clientes, Estoque, Vendas, Pedidos, Todos)
- Feedback de contagem de registros importados

### Polimentos de UX
- Correção de crash em Configurações (nested scroll → `LazyColumn` raiz)
- Seção “Backup e Restauração” com checkboxes e botões Exportar/Importar
- Home: ícone e texto dos atalhos centralizados, sem quebra de linhas (ex.: “Configurações”)
- DateRangePicker: título/headline centralizados e sem clipping

Como testar rapidamente:
1) Relatórios: abra a tela, selecione período com o DateRangePicker, aplique filtros de pagamento/cliente, e exporte CSV/PDF.
2) Backup/Restore: em Configurações → Backup e Restauração, selecione tipos e use Exportar/Importar (SAF abrirá o seletor de arquivos).
3) Home: verifique centralização dos atalhos em telas grandes e ausência de quebra de nomes.

Branch: `milestone-6-7-8` — MVP finalizado.

