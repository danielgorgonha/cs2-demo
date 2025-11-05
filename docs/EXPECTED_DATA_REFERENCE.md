# 📊 Dados Esperados - Referência para Validação do SDK

## 🎮 Informações da Partida
- **Mapa:** de_ancient
- **Duração:** 33 minutos
- **Data:** Yesterday, 18:46
- **Resultado:** Victory (13-10)
- **Total de Rounds:** 23 rounds

## 👥 Jogadores e Estatísticas

### 🟦 COUNTER-TERRORISTS (Score: 10)
| Jogador | Kills | Assists | Deaths | Score |
|---------|-------|---------|--------|-------|
| ADJP | 23 | 5 | 17 | 54 |
| jupantera | 20 | 7 | 16 | 51 |
| TheRave32 | 19 | 5 | 15 | 44 |
| Rafael? | 14 | 8 | 16 | 40 |
| [5º jogador] | [dados cortados] | [dados cortados] | [dados cortados] | [dados cortados] |

### 🟥 TERRORISTS (Score: 13)
| Jogador | Kills | Assists | Deaths | Score |
|---------|-------|---------|--------|-------|
| **danielgorgonha** | **34** | **3** | **15** | **76** |
| FBN | 13 | 2 | 16 | 37 |
| RLF | 11 | 4 | 18 | 34 |
| crNx | 11 | 10 | 21 | 33 |
| JPF'.' | 11 | 2 | 12 | 29 |

## 📈 Estatísticas Totais
- **Total de Kills na Partida:** ~150+ kills
- **Jogador com Mais Kills:** danielgorgonha (34 kills)
- **Total de Jogadores:** 10 jogadores
- **Rounds:** 23 rounds (13-10)

## 🎯 Dados que o SDK Deve Extrair

### ✅ Informações Básicas
- [ ] Mapa: "de_ancient"
- [ ] Duração: ~33 minutos
- [ ] Total de rounds: 23
- [ ] Resultado: Victory (13-10)
- [ ] Total de jogadores: 10

### ✅ Estatísticas de Jogadores
- [ ] Nome do jogador: "danielgorgonha"
- [ ] Kills: 34
- [ ] Assists: 3
- [ ] Deaths: 15
- [ ] Score: 76

### ✅ Outros Jogadores
- [ ] ADJP: 23 kills, 5 assists, 17 deaths, score 54
- [ ] jupantera: 20 kills, 7 assists, 16 deaths, score 51
- [ ] TheRave32: 19 kills, 5 assists, 15 deaths, score 44
- [ ] Rafael?: 14 kills, 8 assists, 16 deaths, score 40
- [ ] FBN: 13 kills, 2 assists, 16 deaths, score 37
- [ ] RLF: 11 kills, 4 assists, 18 deaths, score 34
- [ ] crNx: 11 kills, 10 assists, 21 deaths, score 33
- [ ] JPF'.': 11 kills, 2 assists, 12 deaths, score 29

### ✅ Eventos Específicos
- [ ] Headshots (não mostrados na imagem, mas devem ser detectados)
- [ ] Ticks (para sincronização temporal)
- [ ] Posições dos jogadores
- [ ] Armas utilizadas

## 🚨 Problemas Atuais do SDK
- ❌ **Kills:** 30 (deveria ser ~150+)
- ❌ **Headshots:** 0 (deveria ser >0)
- ❌ **Rounds:** 433 (deveria ser 23)
- ❌ **Players:** 1 (deveria ser 10)
- ❌ **Duration:** 0.00 minutos (deveria ser ~33 minutos)
- ❌ **Ticks:** 0 (deveria ser >0)

## 🎯 Objetivo
O SDK deve extrair **pelo menos** as informações básicas listadas acima para ser considerado funcional.
