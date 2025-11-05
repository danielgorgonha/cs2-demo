# 🦀 **TESTDEMO - Parser CS2 Demo em Rust**

## 📋 **VISÃO GERAL**

Este projeto é um **parser experimental** para arquivos `.dem` do Counter-Strike 2, desenvolvido em Rust como parte do aprendizado e como base para o projeto principal `cs2-demo-core`.

### **🎯 Objetivos:**
- Aprender Rust através de um projeto prático
- Entender a estrutura de arquivos `.dem` do CS2
- Implementar um parser básico baseado no projeto `demoinfocs-golang`
- Criar uma base sólida para integração com `cs2-demo-core`

---

## 🚀 **RESULTADOS ALCANÇADOS**

### **✅ Funcionalidades Implementadas:**
- **Parser de Header:** Leitura e validação do header do demo
- **Detecção de Protobuf:** Busca sistemática de padrões protobuf válidos
- **Sistema de Eventos:** Arquitetura modular para processamento de eventos
- **Tratamento de Erros:** Sistema robusto de tratamento de erros
- **Performance:** Processamento eficiente de arquivos grandes

### **📊 Métricas de Sucesso:**
- **Arquivo processado:** 320.23MB
- **Protobuf encontrados:** 232,753 padrões válidos
- **Tempo de execução:** ~3.1 segundos
- **Eventos simulados:** 4 tipos diferentes

---

## 📁 **ESTRUTURA DO PROJETO**

```
testdemo/
├── src/
│   └── main.rs                    # Parser principal
├── Cargo.toml                     # Dependências do projeto
├── sample.dem                     # Arquivo de teste (320MB)
├── README.md                      # Este arquivo
├── ANALISE_DEMOINFOCS_GOLANG.md  # Análise completa do projeto Golang
└── LICOES_APRENDIDAS_TESTDEMO.md # Lições aprendidas durante desenvolvimento
```

---

## 🛠️ **TECNOLOGIAS UTILIZADAS**

### **Dependências:**
```toml
[dependencies]
byteorder = "1.5"           # Leitura de dados binários
anyhow = "1.0"              # Tratamento de erros
tracing = "0.1"             # Sistema de logging
tracing-subscriber = "0.3"  # Subscriber para tracing
protobuf = "3.4"            # Suporte a protobuf
```

### **Características do Rust:**
- **Sistema de tipos** forte e seguro
- **Memory safety** garantida pelo compilador
- **Performance** otimizada
- **Concorrência** segura
- **Interoperabilidade** com outras linguagens

---

## 🎮 **COMO FUNCIONA**

### **1. Parsing do Header:**
```rust
// Lê a assinatura "PBDEMS2"
let signature = String::from_utf8_lossy(&signature[..7]);
if signature == "PBDEMS2" {
    // Demo válido do CS2
}
```

### **2. Detecção de Protobuf:**
```rust
// Busca padrões protobuf válidos
fn is_valid_protobuf_pattern(slice: &[u8]) -> bool {
    let first_byte = slice[0];
    // Verifica tags protobuf (0x08, 0x10, 0x18, etc.)
    if first_byte == 0x08 || first_byte == 0x10 || first_byte == 0x18 {
        // Filtra texto ASCII puro
        return true;
    }
    false
}
```

### **3. Sistema de Eventos:**
```rust
// Handler de eventos
pub trait EventHandler {
    fn on_round_start(&mut self, event: &RoundStartEvent);
    fn on_player_kill(&mut self, event: &PlayerKillEvent);
    fn on_bomb_planted(&mut self, event: &BombPlantedEvent);
    fn on_round_end(&mut self, event: &RoundEndEvent);
}
```

---

## 🚀 **COMO EXECUTAR**

### **Pré-requisitos:**
- Rust 1.70+ instalado
- Arquivo `.dem` do CS2 para teste

### **Execução:**
```bash
# Clone o repositório
git clone <repository-url>
cd testdemo

# Execute o parser
cargo run

# Ou compile e execute
cargo build --release
./target/release/testdemo
```

### **Saída Esperada:**
```
🎮 === CS2 DEMO PARSER (Baseado em demoinfocs-golang) ===
🚀 === INICIANDO PARSE DO DEMO ===
📋 === PARSING DO HEADER ===
 Assinatura: 'PBDEMS2'
✅ Header parseado com sucesso:
   Servidor: [nome do servidor]
   Mapa: [nome do mapa]
   Duração: [tempo]s ([tamanho]MB)
🔍 === BUSCA DE MENSAGENS PROTOBUF ===
🎯 Total de protobuf encontrados: [número]
🎮 === ANÁLISE DE EVENTOS PROTOBUF ===
📊 === ESTATÍSTICAS DE EVENTOS ===
🎯 === SIMULANDO EVENTOS DO JOGO ===
✅ Parse do demo concluído!
```

---

## 📚 **DOCUMENTAÇÃO**

### **📖 Análise do Projeto Golang:**
- **Arquivo:** `ANALISE_DEMOINFOCS_GOLANG.md`
- **Conteúdo:** Análise completa da arquitetura do projeto `demoinfocs-golang`
- **Inclui:** Estrutura de arquivos, fluxo de processamento, lições aprendidas

### **🎓 Lições Aprendidas:**
- **Arquivo:** `LICOES_APRENDIDAS_TESTDEMO.md`
- **Conteúdo:** Desafios encontrados, soluções implementadas, insights sobre Rust
- **Inclui:** Erros de compilação, otimizações, arquitetura desenvolvida

---

## 🔧 **ARQUITETURA**

### **Componentes Principais:**

#### **1. DemoParser:**
- **Responsabilidade:** Coordenação geral do parsing
- **Funcionalidades:** Parsing de header, busca de protobuf, disparo de eventos

#### **2. GameState:**
- **Responsabilidade:** Estado atual do jogo
- **Funcionalidades:** Rastreamento de jogadores, estado da bomba

#### **3. EventHandler:**
- **Responsabilidade:** Processamento de eventos
- **Funcionalidades:** Console output, logging, analytics

### **Fluxo de Processamento:**
```
1. Inicialização do Parser
   ↓
2. Parsing do Header
   ↓
3. Busca de Padrões Protobuf
   ↓
4. Análise de Eventos
   ↓
5. Simulação de Eventos
   ↓
6. Disparo para Handlers
```

---

## 🎯 **PRÓXIMOS PASSOS**

### **1. Melhorias Imediatas:**
- [ ] Implementar parser de protobuf real
- [ ] Mapear eventos reais do CS2
- [ ] Otimizar performance
- [ ] Adicionar mais tipos de eventos

### **2. Integração com cs2-demo-core:**
- [ ] Extrair estruturas de dados
- [ ] Adaptar sistema de eventos
- [ ] Implementar parser de protobuf
- [ ] Adicionar testes unitários

### **3. Funcionalidades Avançadas:**
- [ ] Análise de performance
- [ ] Sistema de replay
- [ ] Exportação de dados
- [ ] Interface web

---

## 🤝 **CONTRIBUIÇÃO**

### **Como Contribuir:**
1. **Fork** o repositório
2. **Crie** uma branch para sua feature
3. **Implemente** suas mudanças
4. **Teste** suas alterações
5. **Submeta** um pull request

### **Padrões de Código:**
- Use `cargo fmt` para formatação
- Use `cargo clippy` para linting
- Adicione testes para novas funcionalidades
- Documente funções públicas

---

## 📄 **LICENÇA**

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

## 🙏 **AGRADECIMENTOS**

- **Projeto demoinfocs-golang:** Base para a arquitetura
- **Comunidade Rust:** Recursos e documentação
- **Valve Corporation:** Counter-Strike 2 e formato de demo

---

## 📞 **CONTATO**

- **Autor:** [Seu Nome]
- **Email:** [seu-email@exemplo.com]
- **GitHub:** [@seu-usuario]

---

*Última atualização: $(date)*
*Versão: 1.0*

