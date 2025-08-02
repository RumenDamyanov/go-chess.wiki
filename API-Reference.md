# API Reference

Complete HTTP API documentation for the go-chess server.

## Table of Contents

- [Base URL](#base-url)
- [Authentication](#authentication)
- [Response Format](#response-format)
- [Error Handling](#error-handling)
- [Game Management](#game-management)
- [Game Actions](#game-actions)
- [LLM AI Endpoints](#llm-ai-endpoints)
- [Game Analysis](#game-analysis)
- [WebSocket API](#websocket-api)

## Base URL

```
http://localhost:8080/api
```

Default server runs on port 8080. Configure with `CHESS_PORT` environment variable.

## Authentication

Currently, the API does not require authentication. For production use, implement authentication middleware.

## Response Format

All responses return JSON with consistent structure:

### Success Response

```json
{
  "data": { ... },
  "status": "success"
}
```

### Error Response

```json
{
  "error": "Error message",
  "status": "error",
  "code": "ERROR_CODE"
}
```

## Error Handling

### HTTP Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (invalid input)
- `404` - Not Found (game/resource not found)
- `409` - Conflict (illegal move, game over)
- `429` - Too Many Requests (rate limited)
- `500` - Internal Server Error

### Error Types

```json
{
  "error": "Invalid move notation",
  "code": "INVALID_MOVE",
  "details": {
    "move": "invalid",
    "reason": "not in algebraic notation"
  }
}
```

## Game Management

### Create Game

Create a new chess game.

```http
POST /api/games
Content-Type: application/json
```

**Request Body (Optional):**

```json
{
  "fen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
  "players": {
    "white": "human",
    "black": "ai"
  }
}
```

**Response:**

```json
{
  "id": 1,
  "status": "in_progress",
  "current_player": "white",
  "board": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR",
  "fen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
  "created_at": "2025-08-02T17:00:00Z"
}
```

### Get Game

Retrieve game state.

```http
GET /api/games/{id}
```

**Response:**

```json
{
  "id": 1,
  "status": "in_progress",
  "current_player": "white",
  "board": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR",
  "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1",
  "move_count": 1,
  "last_move": {
    "from": "e2",
    "to": "e4",
    "notation": "e4",
    "piece": "pawn"
  },
  "in_check": false,
  "winner": null,
  "created_at": "2025-08-02T17:00:00Z",
  "updated_at": "2025-08-02T17:01:00Z"
}
```

### List Games

Get all active games.

```http
GET /api/games
```

**Query Parameters:**

- `status` - Filter by status (`in_progress`, `finished`)
- `limit` - Maximum number of games (default: 50)
- `offset` - Pagination offset (default: 0)

**Response:**

```json
{
  "games": [
    {
      "id": 1,
      "status": "in_progress",
      "current_player": "white",
      "move_count": 5,
      "created_at": "2025-08-02T17:00:00Z"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

### Delete Game

Delete a game.

```http
DELETE /api/games/{id}
```

**Response:**

```json
{
  "message": "Game deleted successfully"
}
```

## Game Actions

### Make Move

Make a player move.

```http
POST /api/games/{id}/moves
Content-Type: application/json
```

**Request Body:**

```json
{
  "from": "e2",
  "to": "e4"
}
```

**Alternative notation:**

```json
{
  "move": "e4"
}
```

**Response:**

```json
{
  "move": {
    "from": "e2",
    "to": "e4",
    "notation": "e4",
    "piece": "pawn",
    "captured": null,
    "promotion": null
  },
  "game": {
    "status": "in_progress",
    "current_player": "black",
    "board": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR",
    "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1",
    "in_check": false
  }
}
```

### Get Move History

Get all moves in the game.

```http
GET /api/games/{id}/moves
```

**Response:**

```json
{
  "moves": [
    {
      "number": 1,
      "white": {
        "from": "e2",
        "to": "e4",
        "notation": "e4",
        "piece": "pawn"
      },
      "black": {
        "from": "e7",
        "to": "e5",
        "notation": "e5",
        "piece": "pawn"
      }
    }
  ],
  "pgn": "1. e4 e5"
}
```

### Get AI Move

Request a move from an AI opponent.

```http
POST /api/games/{id}/ai-move
Content-Type: application/json
```

**Request Body:**

```json
{
  "engine": "minimax",
  "level": "medium"
}
```

**LLM AI Request:**

```json
{
  "engine": "llm",
  "provider": "openai",
  "level": "expert"
}
```

**Response:**

```json
{
  "move": {
    "from": "e7",
    "to": "e5",
    "notation": "e5",
    "piece": "pawn"
  },
  "engine": "minimax",
  "thinking_time": "1.2s",
  "evaluation": 0.1
}
```

**LLM AI Response:**

```json
{
  "move": {
    "from": "g8",
    "to": "f6",
    "notation": "Nf6",
    "piece": "knight"
  },
  "engine": "llm",
  "provider": "openai",
  "thinking_time": "2.8s",
  "reasoning": "I'm developing my knight to a central square where it controls important squares and prepares for castling."
}
```

## LLM AI Endpoints

### Chat with AI

Have a conversation with your AI opponent.

```http
POST /api/games/{id}/chat
Content-Type: application/json
```

**Request Body:**

```json
{
  "message": "What do you think about my opening?",
  "provider": "openai"
}
```

**Response:**

```json
{
  "response": "Your opening is solid! The King's Pawn opening (e4) is one of the most principled first moves. It controls the center and opens lines for your pieces. I'd recommend following up with developing your knight to f3 or your bishop to c4.",
  "provider": "openai",
  "context_length": 3
}
```

### Get AI Reaction

Get AI reaction to a specific move.

```http
POST /api/games/{id}/react
Content-Type: application/json
```

**Request Body:**

```json
{
  "move": "Qh5",
  "provider": "xai"
}
```

**Response:**

```json
{
  "reaction": "Whoa! That's quite an aggressive queen move! Either you've spotted a brilliant attack or you're about to learn why we usually develop knights and bishops first. Let's see how this plays out! 😏",
  "provider": "xai",
  "sentiment": "surprised"
}
```

### Available Providers

| Provider | Models | Best For |
|----------|--------|----------|
| `openai` | gpt-4o, gpt-4 | General chess play |
| `anthropic` | claude-3-5-sonnet | Analysis and teaching |
| `gemini` | gemini-1.5-pro | Fast responses |
| `xai` | grok-beta | Entertainment |
| `deepseek` | deepseek-chat | Budget-friendly |

## Game Analysis

### Get Legal Moves

Get all legal moves for the current position.

```http
GET /api/games/{id}/legal-moves
```

**Response:**

```json
{
  "moves": [
    {
      "from": "a2",
      "to": "a3",
      "notation": "a3",
      "piece": "pawn"
    },
    {
      "from": "a2",
      "to": "a4",
      "notation": "a4",
      "piece": "pawn"
    }
  ],
  "count": 20
}
```

### Analyze Position

Get position analysis and evaluation.

```http
GET /api/games/{id}/analysis
```

**Response:**

```json
{
  "evaluation": 0.2,
  "best_move": {
    "from": "g1",
    "to": "f3",
    "notation": "Nf3"
  },
  "material": {
    "white": 39,
    "black": 39
  },
  "position_type": "opening",
  "threats": [],
  "suggestions": [
    "Develop knights before bishops",
    "Control the center",
    "Castle early for king safety"
  ]
}
```

### Load Position from FEN

Load a specific position.

```http
POST /api/games/{id}/fen
Content-Type: application/json
```

**Request Body:**

```json
{
  "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1"
}
```

**Response:**

```json
{
  "game": {
    "status": "in_progress",
    "current_player": "black",
    "board": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR",
    "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1"
  }
}
```

## WebSocket API

### Connect to Game

```javascript
const ws = new WebSocket('ws://localhost:8080/ws/games/1');
```

### Message Types

#### Game Updates

Received when game state changes:

```json
{
  "type": "game_update",
  "game": {
    "id": 1,
    "status": "in_progress",
    "current_player": "black",
    "last_move": {
      "from": "e2",
      "to": "e4",
      "notation": "e4"
    }
  }
}
```

#### Move Made

Received when a move is made:

```json
{
  "type": "move_made",
  "move": {
    "from": "e2",
    "to": "e4",
    "notation": "e4",
    "player": "white"
  },
  "game_state": {
    "current_player": "black",
    "in_check": false
  }
}
```

#### Chat Message

Real-time chat with AI:

```json
{
  "type": "chat_message",
  "message": "Nice move! I see you're going for the Italian Game opening.",
  "sender": "ai",
  "provider": "openai"
}
```

#### Game Over

Received when game ends:

```json
{
  "type": "game_over",
  "result": "checkmate",
  "winner": "white",
  "final_position": "r1bqkb1r/pppp1ppp/2n2n2/1B2p3/4P3/5N2/PPPP1PPP/RNBQK2R"
}
```

### Send Messages

#### Make Move

```json
{
  "type": "make_move",
  "from": "e2",
  "to": "e4"
}
```

#### Chat with AI

```json
{
  "type": "chat",
  "message": "What's your plan here?",
  "provider": "openai"
}
```

#### Request AI Move

```json
{
  "type": "ai_move",
  "engine": "llm",
  "provider": "anthropic",
  "level": "hard"
}
```

## Rate Limiting

API requests are rate limited:

- **Standard endpoints**: 100 requests/minute
- **LLM endpoints**: 10 requests/minute
- **WebSocket**: 50 messages/minute

Rate limit headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1693852800
```

## SDK Examples

### JavaScript/Node.js

```javascript
class ChessAPI {
  constructor(baseURL = 'http://localhost:8080/api') {
    this.baseURL = baseURL;
  }

  async createGame() {
    const response = await fetch(`${this.baseURL}/games`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' }
    });
    return response.json();
  }

  async makeMove(gameId, from, to) {
    const response = await fetch(`${this.baseURL}/games/${gameId}/moves`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ from, to })
    });
    return response.json();
  }

  async chatWithAI(gameId, message, provider = 'openai') {
    const response = await fetch(`${this.baseURL}/games/${gameId}/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message, provider })
    });
    return response.json();
  }
}

// Usage
const chess = new ChessAPI();
const game = await chess.createGame();
await chess.makeMove(game.id, 'e2', 'e4');
const response = await chess.chatWithAI(game.id, 'Good opening move!');
```

### Python

```python
import requests

class ChessAPI:
    def __init__(self, base_url='http://localhost:8080/api'):
        self.base_url = base_url

    def create_game(self):
        response = requests.post(f'{self.base_url}/games')
        return response.json()

    def make_move(self, game_id, from_square, to_square):
        data = {'from': from_square, 'to': to_square}
        response = requests.post(
            f'{self.base_url}/games/{game_id}/moves',
            json=data
        )
        return response.json()

    def chat_with_ai(self, game_id, message, provider='openai'):
        data = {'message': message, 'provider': provider}
        response = requests.post(
            f'{self.base_url}/games/{game_id}/chat',
            json=data
        )
        return response.json()

# Usage
chess = ChessAPI()
game = chess.create_game()
chess.make_move(game['id'], 'e2', 'e4')
response = chess.chat_with_ai(game['id'], 'How was that move?')
```

### cURL Examples

```bash
# Create game and play a sequence
GAME_ID=$(curl -s -X POST http://localhost:8080/api/games | jq -r '.id')

# Make moves
curl -X POST http://localhost:8080/api/games/$GAME_ID/moves \
  -H "Content-Type: application/json" \
  -d '{"from": "e2", "to": "e4"}'

curl -X POST http://localhost:8080/api/games/$GAME_ID/moves \
  -H "Content-Type: application/json" \
  -d '{"from": "e7", "to": "e5"}'

# Get AI suggestion
curl -X POST http://localhost:8080/api/games/$GAME_ID/ai-move \
  -H "Content-Type: application/json" \
  -d '{"engine": "llm", "provider": "openai", "level": "medium"}'

# Chat with AI
curl -X POST http://localhost:8080/api/games/$GAME_ID/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What do you think of this position?", "provider": "anthropic"}'
```

## Next Steps

- **Quick Start**: See [Quick Start Guide](Quick-Start-Guide) for implementation examples
- **Advanced Usage**: Check [Advanced Usage](Advanced-Usage) for production features
- **LLM Integration**: Read [LLM AI Guide](LLM-AI-Guide) for AI opponent details
- **Troubleshooting**: Visit [Troubleshooting](Troubleshooting) for common issues
