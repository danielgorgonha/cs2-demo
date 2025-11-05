# 🔗 **INTEGRAÇÃO COM CS2-DEMO-CORE**

## 📋 **VISÃO GERAL**

Este documento explica como integrar o conhecimento adquirido no projeto `testdemo` com o projeto principal `cs2-demo-core`, fornecendo um roadmap detalhado para a implementação.

---

## 🎯 **OBJETIVOS DA INTEGRAÇÃO**

### **1. Transferência de Conhecimento:**
- Aplicar lições aprendidas do `testdemo`
- Adaptar arquitetura baseada no `demoinfocs-golang`
- Implementar sistema de eventos robusto
- Criar parser de protobuf funcional

### **2. Melhorias no Projeto Principal:**
- Estrutura modular e extensível
- Sistema de tipos forte e seguro
- Performance otimizada
- Tratamento de erros robusto

---

## 🏗️ **ESTRUTURA PROPOSTA PARA CS2-DEMO-CORE**

### **📁 Nova Estrutura de Arquivos:**

```
cs2-demo-core/
├── src/
│   ├── lib.rs                    # Interface principal
│   ├── parser/
│   │   ├── mod.rs               # Módulo parser
│   │   ├── demo_parser.rs       # Parser principal (baseado em testdemo)
│   │   ├── game_state.rs        # Estado do jogo
│   │   ├── events.rs            # Sistema de eventos
│   │   ├── protobuf_parser.rs   # Parser de protobuf
│   │   └── string_tables.rs     # Parsing de string tables
│   ├── common/
│   │   ├── mod.rs               # Módulo common
│   │   ├── player.rs            # Estrutura de jogador
│   │   ├── equipment.rs         # Equipamentos e armas
│   │   ├── game_rules.rs        # Regras do jogo
│   │   ├── teams.rs             # Equipes (T/CT)
│   │   └── events.rs            # Definição de eventos
│   ├── protobuf/
│   │   ├── mod.rs               # Módulo protobuf
│   │   ├── messages.rs          # Mensagens protobuf
│   │   └── schemas.rs           # Schemas baseados nos .proto da Valve
│   └── utils/
│       ├── mod.rs               # Módulo utils
│       ├── bit_reader.rs        # Leitor de bits
│       └── error.rs             # Tratamento de erros
├── examples/
│   ├── basic_parser.rs          # Exemplo básico
│   ├── event_handling.rs        # Exemplo de eventos
│   └── performance_analysis.rs  # Análise de performance
└── tests/
    ├── integration_tests.rs     # Testes de integração
    └── unit_tests.rs            # Testes unitários
```

---

## 🔄 **MIGRAÇÃO DE CÓDIGO**

### **1. Estruturas de Dados (testdemo → cs2-demo-core)**

#### **DemoHeader:**
```rust
// testdemo/src/main.rs → cs2-demo-core/src/parser/demo_parser.rs
#[derive(Debug, Clone)]
pub struct DemoHeader {
    pub filestamp: String,           // "PBDEMS2" para CS2
    pub network_protocol: u32,       // Versão do protocolo
    pub server_name: String,         // Nome do servidor
    pub client_name: String,         // Nome do cliente
    pub map_name: String,            // Nome do mapa
    pub game_directory: String,      // Diretório do jogo
    pub playback_time: f32,          // Duração em segundos
    pub playback_ticks: u32,         // Duração em ticks
    pub playback_frames: u32,        // Número de frames
}
```

#### **GameState:**
```rust
// testdemo/src/main.rs → cs2-demo-core/src/parser/game_state.rs
#[derive(Debug, Default)]
pub struct GameState {
    pub players: HashMap<u32, Player>,
    pub teams: HashMap<Team, TeamState>,
    pub bomb: BombState,
    pub round: RoundState,
    pub grenades: HashMap<u32, GrenadeProjectile>,
    pub infernos: HashMap<u32, Inferno>,
}
```

#### **Player:**
```rust
// testdemo/src/main.rs → cs2-demo-core/src/common/player.rs
#[derive(Debug, Clone)]
pub struct Player {
    pub user_id: u32,
    pub name: String,
    pub steam_id: String,
    pub team: Team,
    pub health: u32,
    pub armor: u32,
    pub position: Option<Vector3>,
    pub is_alive: bool,
    pub score: u32,
    pub kills: u32,
    pub deaths: u32,
    pub assists: u32,
    pub inventory: HashMap<u32, Equipment>,
}
```

### **2. Sistema de Eventos**

#### **Trait EventHandler:**
```rust
// testdemo/src/main.rs → cs2-demo-core/src/parser/events.rs
pub trait EventHandler: Send + Sync {
    fn on_round_start(&mut self, event: &RoundStartEvent);
    fn on_player_kill(&mut self, event: &PlayerKillEvent);
    fn on_bomb_planted(&mut self, event: &BombPlantedEvent);
    fn on_bomb_defused(&mut self, event: &BombDefusedEvent);
    fn on_bomb_exploded(&mut self, event: &BombExplodedEvent);
    fn on_round_end(&mut self, event: &RoundEndEvent);
    fn on_player_spawn(&mut self, event: &PlayerSpawnEvent);
    fn on_player_death(&mut self, event: &PlayerDeathEvent);
    fn on_weapon_fire(&mut self, event: &WeaponFireEvent);
    fn on_flash_detonate(&mut self, event: &FlashDetonateEvent);
    fn on_he_detonate(&mut self, event: &HEDetonateEvent);
    fn on_smoke_detonate(&mut self, event: &SmokeDetonateEvent);
    fn on_molotov_detonate(&mut self, event: &MolotovDetonateEvent);
}
```

#### **Eventos Baseados no demoinfocs-golang:**
```rust
// cs2-demo-core/src/common/events.rs
#[derive(Debug, Clone)]
pub struct RoundStartEvent {
    pub time_limit: u32,
    pub frag_limit: u32,
    pub objective: String,
    pub tick: u32,
}

#[derive(Debug, Clone)]
pub struct PlayerKillEvent {
    pub killer: Option<Player>,
    pub victim: Player,
    pub weapon: Equipment,
    pub headshot: bool,
    pub tick: u32,
}

#[derive(Debug, Clone)]
pub struct BombPlantedEvent {
    pub planter: Player,
    pub site: Bombsite,
    pub tick: u32,
}
```

### **3. Parser Principal**

#### **DemoParser:**
```rust
// testdemo/src/main.rs → cs2-demo-core/src/parser/demo_parser.rs
pub struct DemoParser {
    file: File,
    file_size: u64,
    header: Option<DemoHeader>,
    game_state: GameState,
    event_handlers: Vec<Box<dyn EventHandler>>,
    bit_reader: BitReader,
    current_frame: u32,
    current_tick: u32,
}

impl DemoParser {
    pub fn new<P: AsRef<Path>>(path: P) -> Result<Self, DemoError> {
        // Implementação baseada no testdemo
    }
    
    pub fn parse(&mut self) -> Result<(), DemoError> {
        // Implementação baseada no testdemo
    }
    
    pub fn add_event_handler<H: EventHandler + 'static>(&mut self, handler: H) {
        self.event_handlers.push(Box::new(handler));
    }
    
    pub fn game_state(&self) -> &GameState {
        &self.game_state
    }
    
    pub fn header(&self) -> Option<&DemoHeader> {
        self.header.as_ref()
    }
}
```

---

## 🎮 **IMPLEMENTAÇÃO DE PROTOBUF**

### **1. Schemas Baseados na Valve**

#### **Arquivos .proto Necessários:**
```protobuf
// cs2-demo-core/src/protobuf/schemas/demo.proto
syntax = "proto3";

package cs2.demo;

message CDemoFileHeader {
    required string demo_file_stamp = 1;      // "PBDEMS2"
    optional int32 network_protocol = 2;      // Protocolo de rede
    optional string server_name = 3;          // Nome do servidor
    optional string client_name = 4;          // Nome do cliente
    optional string map_name = 5;             // Nome do mapa
    optional string game_directory = 6;       // Diretório do jogo
    optional float playback_time = 7;         // Duração em segundos
    optional int32 playback_ticks = 8;        // Duração em ticks
    optional int32 playback_frames = 9;       // Número de frames
}

message CDemoPacket {
    optional int32 tick = 1;
    optional bytes data = 2;
}
```

#### **Implementação em Rust:**
```rust
// cs2-demo-core/src/protobuf/messages.rs
use prost::Message;

#[derive(Clone, PartialEq, Message)]
pub struct CDemoFileHeader {
    #[prost(string, required, tag = "1")]
    pub demo_file_stamp: String,
    #[prost(int32, optional, tag = "2")]
    pub network_protocol: Option<i32>,
    #[prost(string, optional, tag = "3")]
    pub server_name: Option<String>,
    #[prost(string, optional, tag = "4")]
    pub client_name: Option<String>,
    #[prost(string, optional, tag = "5")]
    pub map_name: Option<String>,
    #[prost(string, optional, tag = "6")]
    pub game_directory: Option<String>,
    #[prost(float, optional, tag = "7")]
    pub playback_time: Option<f32>,
    #[prost(int32, optional, tag = "8")]
    pub playback_ticks: Option<i32>,
    #[prost(int32, optional, tag = "9")]
    pub playback_frames: Option<i32>,
}
```

### **2. Parser de Protobuf**

#### **Implementação Baseada no testdemo:**
```rust
// cs2-demo-core/src/parser/protobuf_parser.rs
pub struct ProtobufParser {
    buffer: Vec<u8>,
    position: usize,
}

impl ProtobufParser {
    pub fn new() -> Self {
        Self {
            buffer: Vec::new(),
            position: 0,
        }
    }
    
    pub fn parse_message<T: Message + Default>(&mut self, data: &[u8]) -> Result<T, ProtobufError> {
        T::decode(data).map_err(ProtobufError::DecodeError)
    }
    
    pub fn is_valid_protobuf_pattern(&self, slice: &[u8]) -> bool {
        if slice.len() < 4 { return false; }
        let first_byte = slice[0];
        // Verificar tags protobuf válidos (baseado no testdemo)
        if first_byte == 0x08 || first_byte == 0x10 || first_byte == 0x18 ||
           first_byte == 0x20 || first_byte == 0x28 || first_byte == 0x30 || first_byte == 0x38 {
            // Filtrar texto ASCII puro
            let mut ascii_count = 0;
            for &byte in &slice[1..4] {
                if byte >= 32 && byte <= 126 { ascii_count += 1; }
            }
            if ascii_count >= 2 { return false; }
            return true;
        }
        false
    }
}
```

---

## 🧪 **TESTES E EXEMPLOS**

### **1. Testes Unitários**

#### **Teste do Parser:**
```rust
// cs2-demo-core/tests/unit_tests.rs
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_demo_header_parsing() {
        let mut parser = DemoParser::new("test_data/sample.dem").unwrap();
        let header = parser.parse_header().unwrap();
        
        assert_eq!(header.filestamp, "PBDEMS2");
        assert!(header.playback_time > 0.0);
        assert!(header.playback_frames > 0);
    }
    
    #[test]
    fn test_protobuf_detection() {
        let mut protobuf_parser = ProtobufParser::new();
        let valid_pattern = [0x08, 0x01, 0x10, 0x02];
        let invalid_pattern = [0x48, 0x65, 0x6c, 0x6c]; // "Hell"
        
        assert!(protobuf_parser.is_valid_protobuf_pattern(&valid_pattern));
        assert!(!protobuf_parser.is_valid_protobuf_pattern(&invalid_pattern));
    }
}
```

### **2. Exemplos de Uso**

#### **Exemplo Básico:**
```rust
// cs2-demo-core/examples/basic_parser.rs
use cs2_demo_core::{DemoParser, ConsoleEventHandler};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut parser = DemoParser::new("sample.dem")?;
    
    // Adicionar handler de eventos
    parser.add_event_handler(ConsoleEventHandler::new());
    
    // Parsear o demo
    parser.parse()?;
    
    // Acessar informações
    if let Some(header) = parser.header() {
        println!("Demo: {} ({:.1}s)", header.map_name, header.playback_time);
    }
    
    let game_state = parser.game_state();
    println!("Jogadores: {}", game_state.players.len());
    
    Ok(())
}
```

#### **Exemplo de Eventos:**
```rust
// cs2-demo-core/examples/event_handling.rs
use cs2_demo_core::{EventHandler, PlayerKillEvent, RoundStartEvent};

struct AnalyticsHandler {
    total_kills: u32,
    headshots: u32,
    rounds_played: u32,
}

impl EventHandler for AnalyticsHandler {
    fn on_player_kill(&mut self, event: &PlayerKillEvent) {
        self.total_kills += 1;
        if event.headshot {
            self.headshots += 1;
        }
    }
    
    fn on_round_start(&mut self, _event: &RoundStartEvent) {
        self.rounds_played += 1;
    }
}
```

---

## 🚀 **ROADMAP DE IMPLEMENTAÇÃO**

### **Fase 1: Estrutura Base (1-2 semanas)**
- [ ] Migrar estruturas de dados do testdemo
- [ ] Implementar DemoParser básico
- [ ] Criar sistema de eventos
- [ ] Adicionar testes unitários

### **Fase 2: Parsing de Protobuf (2-3 semanas)**
- [ ] Implementar parser de protobuf real
- [ ] Definir schemas baseados na Valve
- [ ] Integrar com sistema de eventos
- [ ] Otimizar performance

### **Fase 3: Eventos CS2 (2-3 semanas)**
- [ ] Mapear eventos reais do CS2
- [ ] Implementar handlers específicos
- [ ] Adicionar mais tipos de eventos
- [ ] Testes de integração

### **Fase 4: Otimizações (1-2 semanas)**
- [ ] Otimizar performance
- [ ] Implementar cache de dados
- [ ] Paralelizar processamento
- [ ] Benchmarking

### **Fase 5: Documentação e Exemplos (1 semana)**
- [ ] Documentar API
- [ ] Criar exemplos avançados
- [ ] Atualizar README
- [ ] Preparar para release

---

## 📊 **MÉTRICAS DE SUCESSO**

### **Performance:**
- **Tempo de parsing:** < 2 segundos para demos de 300MB
- **Uso de memória:** < 100MB para demos grandes
- **Throughput:** > 150MB/s de processamento

### **Funcionalidade:**
- **Eventos suportados:** > 50 tipos diferentes
- **Cobertura de testes:** > 90%
- **Documentação:** 100% das APIs documentadas

### **Qualidade:**
- **Erros de compilação:** 0 warnings
- **Memory safety:** 100% garantida
- **Thread safety:** Suporte completo

---

## 🔧 **CONFIGURAÇÃO DO PROJETO**

### **Cargo.toml Atualizado:**
```toml
[package]
name = "cs2-demo-core"
version = "0.2.0"
edition = "2021"
authors = ["Seu Nome <seu-email@exemplo.com>"]
description = "Parser para arquivos .dem do Counter-Strike 2"
license = "MIT"
repository = "https://github.com/seu-usuario/cs2-demo-core"

[dependencies]
byteorder = "1.5"
anyhow = "1.0"
tracing = "0.1"
tracing-subscriber = "0.3"
prost = "0.12"
prost-types = "0.12"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
thiserror = "1.0"

[dev-dependencies]
tokio = { version = "1.0", features = ["full"] }
criterion = "0.5"

[build-dependencies]
prost-build = "0.12"

[features]
default = ["full"]
full = ["protobuf", "events", "analytics"]
protobuf = ["prost", "prost-types"]
events = ["tracing"]
analytics = ["serde", "serde_json"]
```

---

## 📝 **CONCLUSÃO**

### **🎯 Benefícios da Integração:**

1. **Código Testado:** O testdemo serviu como prova de conceito
2. **Arquitetura Validada:** Estrutura baseada no projeto Golang maduro
3. **Performance Garantida:** Rust oferece melhor performance que Go
4. **Segurança:** Memory safety garantida pelo compilador
5. **Extensibilidade:** Sistema modular permite fácil expansão

### **🚀 Impacto Esperado:**

- **Parser mais robusto** e performático
- **Sistema de eventos** flexível e extensível
- **API mais limpa** e bem documentada
- **Base sólida** para funcionalidades avançadas
- **Comunidade mais engajada** com exemplos claros

### **📚 Próximos Passos:**

1. **Implementar** estrutura base
2. **Migrar** código do testdemo
3. **Adicionar** parser de protobuf real
4. **Criar** testes abrangentes
5. **Documentar** API completa
6. **Lançar** nova versão

---

*Documento criado em: $(date)*
*Versão: 1.0*
*Autor: Roadmap para integração do testdemo com cs2-demo-core*

