## Visão geral

O projeto segue uma separação simples em três camadas, adequada ao escopo da disciplina.

```text
UI (Compose)  →  ViewModel  →  DAO  →  Room/SQLite
```

Regra adotada: **as telas não conhecem o banco**. Elas recebem estado e enviam eventos;
toda a regra fica no ViewModel.

## Camadas

### `data` — persistência

| Arquivo | Papel |
|---|---|
| `Game.kt` | Entidade Room `games` + constante `GAME_GENRES` |
| `GameDao.kt` | Consultas reativas (`Flow`), `insert`, `markAsPlayed`, `delete` |
| `AppDatabase.kt` | `@Database`, singleton com `Room.databaseBuilder` |

### `ui` — estado e regras

`GameViewModel` expõe:

- `games: StateFlow<List<Game>>` — acervo ordenado
- `recentGames: StateFlow<List<Game>>` — últimos 5 sorteados
- `drawnGame: StateFlow<Game?>` — resultado do sorteio (controla o diálogo)
- `message: StateFlow<String?>` — mensagens de feedback (controla o Snackbar)

Funções: `addGame`, `drawRandomGame`, `deleteGame`, `clearDrawnGame`, `clearMessage`.
A instância é criada por `GameViewModel.factory(dao)` com `viewModelFactory`.

### `screens` — interface

| Arquivo | Responsabilidade |
|---|---|
| `GameListScreen.kt` | Lista, seção recente, diálogo de sorteio, confirmação de exclusão |
| `AddGameScreen.kt` | Formulário com validação, estrelas e seletor de capa |
| `theme/Theme.kt` | `lightColorScheme` com Material 3 |

## Fluxo de dados reativo

```text
insert/delete no DAO
        ↓
Flow<List<Game>> emite novo valor
        ↓
stateIn no ViewModel (WhileSubscribed 5s)
        ↓
collectAsState na tela
        ↓
Recomposição da LazyColumn
```

Isso evita recarregar a lista manualmente após cada operação.

## Navegação

`Navigation Compose` com duas rotas em `MainActivity`:

- `lista` (start destination)
- `cadastro`

Salvar e cancelar usam o mesmo `navController.popBackStack()`. Uma única instância de
ViewModel é compartilhada pelas duas telas, criada no `MainActivity`.

## Decisões e justificativas

- **Room em vez de SharedPreferences:** o projeto guarda uma coleção de registros, não um valor único.
- **`Flow` em vez de consulta única:** garante que a lista reflita imediatamente cadastros e exclusões.
- **`ExposedDropdownMenuBox` para gênero:** evita variações de digitação ("rpg", "RPG", "Rpg").
- **Seletor do sistema (SAF) para capa:** dispensa permissão de armazenamento em runtime.
- **Diálogo para o sorteio:** mantém o acervo visível ao fundo, sem perder o contexto.