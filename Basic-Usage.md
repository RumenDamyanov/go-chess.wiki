# Basic Usage

This guide covers the fundamental concepts and common usage patterns for the go-chess library.

## Table of Contents

- [Creating Games](#creating-games)
- [Making Moves](#making-moves)
- [Game State](#game-state)
- [Board Analysis](#board-analysis)
- [AI Integration](#ai-integration)
- [Error Handling](#error-handling)
- [Common Patterns](#common-patterns)

## Creating Games

### New Game

```go
import "github.com/rumendamyanov/go-chess/engine"

// Create a new game with standard starting position
game := engine.NewGame()

// Check initial state
fmt.Printf("Turn: %s\n", game.CurrentPlayer())
fmt.Printf("Status: %s\n", game.Status())
```

### Load from FEN

```go
// Load a specific position
fen := "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1"
game, err := engine.NewGameFromFEN(fen)
if err != nil {
    log.Fatal("Invalid FEN:", err)
}
```

### Load from PGN

```go
// Load a game from PGN
pgn := `1. e4 e5 2. Nf3 Nc6 3. Bb5`
game, err := engine.NewGameFromPGN(pgn)
if err != nil {
    log.Fatal("Invalid PGN:", err)
}
```

## Making Moves

### Parse and Make Moves

```go
// Standard algebraic notation
move, err := game.ParseMove("e4")
if err != nil {
    log.Fatal("Invalid move:", err)
}

if err := game.MakeMove(move); err != nil {
    log.Fatal("Cannot make move:", err)
}
```

### Coordinate Notation

```go
// From-to notation
move, err := game.ParseMove("e2e4")
if err != nil {
    log.Fatal("Invalid move:", err)
}

if err := game.MakeMove(move); err != nil {
    log.Fatal("Cannot make move:", err)
}
```

### Direct Move Creation

```go
// Create move directly
from := engine.NewSquare("e2")
to := engine.NewSquare("e4")
move := engine.NewMove(from, to)

if game.IsLegalMove(move) {
    game.MakeMove(move)
} else {
    log.Println("Illegal move!")
}
```

### Special Moves

```go
// Castling
move, _ := game.ParseMove("O-O")    // Kingside castling
move, _ := game.ParseMove("O-O-O")  // Queenside castling

// Pawn promotion
move, _ := game.ParseMove("e8=Q")   // Promote to queen
move, _ := game.ParseMove("a1=N")   // Promote to knight

// En passant (handled automatically when conditions are met)
move, _ := game.ParseMove("exd6")
```

## Game State

### Current Position

```go
// Get current board
board := game.Board()
fmt.Println(board.String())

// Get specific piece
piece := board.PieceAt(engine.NewSquare("e4"))
if !piece.IsEmpty() {
    fmt.Printf("Piece at e4: %s\n", piece.String())
}
```

### Game Status

```go
// Check game status
switch game.Status() {
case engine.StatusInProgress:
    fmt.Println("Game is ongoing")
case engine.StatusCheckmate:
    fmt.Printf("%s wins by checkmate!\n", game.Winner())
case engine.StatusStalemate:
    fmt.Println("Game drawn by stalemate")
case engine.StatusDraw:
    fmt.Println("Game drawn")
}

// Check for check
if game.IsInCheck(game.CurrentPlayer()) {
    fmt.Printf("%s is in check!\n", game.CurrentPlayer())
}
```

### Move History

```go
// Get all moves played
moves := game.MoveHistory()
for i, move := range moves {
    fmt.Printf("%d. %s\n", i+1, move.String())
}

// Get last move
if len(moves) > 0 {
    lastMove := moves[len(moves)-1]
    fmt.Printf("Last move: %s\n", lastMove.String())
}

// Undo last move
if game.CanUndo() {
    game.UndoMove()
}
```

## Board Analysis

### Legal Moves

```go
// Get all legal moves for current player
legalMoves := game.LegalMoves()
fmt.Printf("Legal moves: %d\n", len(legalMoves))

for _, move := range legalMoves {
    fmt.Printf("- %s\n", move.String())
}

// Get legal moves for specific piece
from := engine.NewSquare("e2")
movesFromE2 := game.LegalMovesFrom(from)
```

### Position Evaluation

```go
// Basic position evaluation
eval := game.Evaluate()
fmt.Printf("Position evaluation: %.2f\n", eval)

// Material count
material := game.MaterialCount()
fmt.Printf("White material: %d\n", material.White)
fmt.Printf("Black material: %d\n", material.Black)
```

### Square Analysis

```go
// Check if square is attacked
square := engine.NewSquare("e4")
if game.IsSquareAttacked(square, engine.White) {
    fmt.Println("e4 is attacked by white")
}

// Get attacking pieces
attackers := game.AttackersOf(square, engine.White)
fmt.Printf("Attackers of e4: %d\n", len(attackers))
```

## AI Integration

### Basic AI

```go
import "github.com/rumendamyanov/go-chess/ai"

// Create AI player
aiPlayer := ai.NewRandomAI()
aiPlayer.SetDifficulty(ai.DifficultyEasy)

// Get AI move
ctx := context.Background()
move, err := aiPlayer.GetBestMove(ctx, game)
if err != nil {
    log.Fatal("AI error:", err)
}

fmt.Printf("AI suggests: %s\n", move.String())
game.MakeMove(move)
```

### Minimax AI

```go
// More sophisticated AI
aiPlayer := ai.NewMinimaxAI(ai.DifficultyMedium)

// Configure thinking time
aiPlayer.SetMaxThinkTime(5 * time.Second)

// Get best move
move, err := aiPlayer.GetBestMove(ctx, game)
if err != nil {
    log.Fatal("AI error:", err)
}
```

### LLM AI (Advanced)

```go
// Configure LLM AI
config := ai.LLMConfig{
    Provider: ai.ProviderOpenAI,
    APIKey:   "your-api-key",
    Model:    "gpt-4o",
    Difficulty: ai.DifficultyHard,
}

llmAI, err := ai.NewLLMAIEngine(config)
if err != nil {
    log.Fatal("LLM AI error:", err)
}

// Get AI move with commentary
move, err := llmAI.GetBestMove(ctx, game)
if err != nil {
    log.Fatal("LLM AI error:", err)
}

// Chat with AI
response, err := llmAI.Chat(ctx, "What do you think of this position?", game)
if err != nil {
    log.Printf("Chat response: %s\n", response)
}
```

## Error Handling

### Common Errors

```go
// Parse move error
move, err := game.ParseMove("invalid")
if err != nil {
    switch {
    case errors.Is(err, engine.ErrInvalidNotation):
        fmt.Println("Invalid move notation")
    case errors.Is(err, engine.ErrInvalidSquare):
        fmt.Println("Invalid square")
    default:
        fmt.Printf("Parse error: %v\n", err)
    }
}

// Make move error
err = game.MakeMove(move)
if err != nil {
    switch {
    case errors.Is(err, engine.ErrIllegalMove):
        fmt.Println("Illegal move")
    case errors.Is(err, engine.ErrGameOver):
        fmt.Println("Game is already over")
    default:
        fmt.Printf("Move error: %v\n", err)
    }
}
```

### Validation

```go
// Validate before making moves
if !game.IsLegalMove(move) {
    fmt.Println("Move is not legal")
    return
}

if game.Status() != engine.StatusInProgress {
    fmt.Println("Game is not in progress")
    return
}

// Safe move execution
func makeMove(game *engine.Game, notation string) error {
    move, err := game.ParseMove(notation)
    if err != nil {
        return fmt.Errorf("parse error: %w", err)
    }

    if !game.IsLegalMove(move) {
        return fmt.Errorf("illegal move: %s", notation)
    }

    return game.MakeMove(move)
}
```

## Common Patterns

### Game Loop

```go
func playGame() {
    game := engine.NewGame()
    ai := ai.NewRandomAI()

    for game.Status() == engine.StatusInProgress {
        // Display board
        fmt.Println(game.Board().String())

        if game.CurrentPlayer() == engine.White {
            // Human player move
            fmt.Print("Your move: ")
            var notation string
            fmt.Scanln(&notation)

            move, err := game.ParseMove(notation)
            if err != nil {
                fmt.Println("Invalid move:", err)
                continue
            }

            if err := game.MakeMove(move); err != nil {
                fmt.Println("Illegal move:", err)
                continue
            }
        } else {
            // AI move
            ctx := context.Background()
            move, err := ai.GetBestMove(ctx, game)
            if err != nil {
                log.Fatal("AI error:", err)
            }

            fmt.Printf("AI plays: %s\n", move.String())
            game.MakeMove(move)
        }
    }

    // Game over
    fmt.Printf("Game over: %s\n", game.Status())
}
```

### Position Analysis

```go
func analyzePosition(game *engine.Game) {
    fmt.Printf("FEN: %s\n", game.FEN())
    fmt.Printf("Turn: %s\n", game.CurrentPlayer())
    fmt.Printf("Legal moves: %d\n", len(game.LegalMoves()))

    if game.IsInCheck(game.CurrentPlayer()) {
        fmt.Printf("%s is in check\n", game.CurrentPlayer())
    }

    eval := game.Evaluate()
    fmt.Printf("Evaluation: %.2f\n", eval)

    material := game.MaterialCount()
    fmt.Printf("Material: W=%d, B=%d\n", material.White, material.Black)
}
```

### Save and Load

```go
// Save game state
func saveGame(game *engine.Game, filename string) error {
    pgn := game.PGN()
    return ioutil.WriteFile(filename, []byte(pgn), 0644)
}

// Load game state
func loadGame(filename string) (*engine.Game, error) {
    data, err := ioutil.ReadFile(filename)
    if err != nil {
        return nil, err
    }

    return engine.NewGameFromPGN(string(data))
}
```

## Next Steps

- **Advanced Features**: See [Advanced Usage](Advanced-Usage)
- **API Integration**: Check [API Reference](API-Reference)
- **AI Deep Dive**: Explore [AI Integration](AI-Integration)
- **Performance**: Read [Performance Optimization](Performance-Optimization)
