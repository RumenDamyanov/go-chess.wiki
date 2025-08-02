# LLM AI Guide

Complete guide to using Large Language Model powered AI opponents in go-chess. This advanced feature brings conversational AI opponents that can both play chess strategically and engage in meaningful discussions about the game.

## Table of Contents

- [Overview](#overview)
- [Supported Providers](#supported-providers)
- [Setup and Configuration](#setup-and-configuration)
- [Basic Usage](#basic-usage)
- [Advanced Features](#advanced-features)
- [API Integration](#api-integration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

The LLM AI system provides:

- **🎯 Strategic Chess Play**: AI that understands positions and plays thoughtfully
- **💬 Conversational Interface**: Chat with your AI opponent about moves and strategy
- **🎭 Move Commentary**: AI provides reactions and analysis of moves
- **🎚️ Difficulty Scaling**: Different AI personalities based on skill level
- **🔄 Fallback Safety**: Graceful degradation to traditional AI if LLM fails
- **🌐 Multi-Provider**: Support for OpenAI, Anthropic, Gemini, xAI, and DeepSeek

## Supported Providers

| Provider | Models | Strengths | Use Cases |
|----------|--------|-----------|-----------|
| **OpenAI** | GPT-4o, GPT-4, GPT-3.5 | Excellent chess understanding, balanced responses | General purpose, teaching |
| **Anthropic** | Claude 3.5 Sonnet, Claude 3 | Detailed analysis, helpful explanations | Educational, analysis |
| **Google Gemini** | Gemini 1.5 Pro | Fast responses, good chess knowledge | Quick games, mobile |
| **xAI Grok** | Grok Beta | Creative commentary, entertaining reactions | Fun games, entertainment |
| **DeepSeek** | DeepSeek Chat | Cost-effective, solid chess play | Budget-friendly, volume |

## Setup and Configuration

### 1. Get API Keys

First, obtain API keys from your chosen providers:

- **OpenAI**: Visit [platform.openai.com](https://platform.openai.com/api-keys)
- **Anthropic**: Visit [console.anthropic.com](https://console.anthropic.com/)
- **Google**: Visit [ai.google.dev](https://ai.google.dev/)
- **xAI**: Visit [console.x.ai](https://console.x.ai/)
- **DeepSeek**: Visit [platform.deepseek.com](https://platform.deepseek.com/)

### 2. Environment Variables

```bash
# Set up your API keys
export OPENAI_API_KEY="sk-your-openai-key"
export ANTHROPIC_API_KEY="sk-ant-your-anthropic-key"
export GEMINI_API_KEY="your-gemini-key"
export XAI_API_KEY="xai-your-xai-key"
export DEEPSEEK_API_KEY="sk-your-deepseek-key"
```

### 3. Configuration File

Create a `config.json` file:

```json
{
  "llm_ai": {
    "enabled": true,
    "default_provider": "openai",
    "chat_enabled": true,
    "providers": {
      "openai": {
        "api_key": "sk-your-openai-key",
        "model": "gpt-4o",
        "endpoint": "https://api.openai.com/v1/chat/completions",
        "enabled": true
      },
      "anthropic": {
        "api_key": "sk-ant-your-anthropic-key",
        "model": "claude-3-5-sonnet-20241022",
        "endpoint": "https://api.anthropic.com/v1/messages",
        "enabled": true
      },
      "gemini": {
        "api_key": "your-gemini-key",
        "model": "gemini-1.5-pro",
        "endpoint": "https://generativelanguage.googleapis.com/v1beta/models",
        "enabled": true
      },
      "xai": {
        "api_key": "xai-your-xai-key",
        "model": "grok-beta",
        "endpoint": "https://api.x.ai/v1/chat/completions",
        "enabled": true
      },
      "deepseek": {
        "api_key": "sk-your-deepseek-key",
        "model": "deepseek-chat",
        "endpoint": "https://api.deepseek.com/chat/completions",
        "enabled": true
      }
    }
  }
}
```

## Basic Usage

### Creating LLM AI Engine

```go
import (
    "github.com/rumendamyanov/go-chess/ai"
    "github.com/rumendamyanov/go-chess/config"
)

// Load configuration
cfg, err := config.LoadFromFile("config.json")
if err != nil {
    log.Fatal("Config error:", err)
}

// Create LLM AI engine
llmConfig := ai.LLMConfig{
    Provider:    ai.ProviderOpenAI,
    APIKey:      cfg.LLMAI.Providers["openai"].APIKey,
    Model:       cfg.LLMAI.Providers["openai"].Model,
    Endpoint:    cfg.LLMAI.Providers["openai"].Endpoint,
    Difficulty:  ai.DifficultyMedium,
    Personality: "friendly",
    ChatEnabled: true,
}

llmAI, err := ai.NewLLMAIEngine(llmConfig)
if err != nil {
    log.Fatal("LLM AI creation failed:", err)
}
```

### Getting AI Moves

```go
// Get a strategic move from the AI
ctx := context.Background()
move, err := llmAI.GetBestMove(ctx, game)
if err != nil {
    log.Printf("LLM failed, using fallback: %v", err)
    // Automatically falls back to traditional AI
} else {
    fmt.Printf("AI suggests: %s\n", move.String())
    game.MakeMove(move)
}
```

### Chatting with AI

```go
// Have a conversation with your AI opponent
response, err := llmAI.Chat(ctx, "What do you think about my opening?", game)
if err != nil {
    log.Printf("Chat failed: %v", err)
} else {
    fmt.Printf("AI: %s\n", response)
}

// Ask for move explanations
response, err = llmAI.Chat(ctx, "Why did you play that move?", game)
if err == nil {
    fmt.Printf("AI explains: %s\n", response)
}
```

### Getting Move Reactions

```go
// Get AI reaction to a player move
lastMove := game.LastMove()
reaction, err := llmAI.ReactToMove(ctx, lastMove, game)
if err != nil {
    log.Printf("Reaction failed: %v", err)
} else if reaction != "" {
    fmt.Printf("AI reacts: %s\n", reaction)
}
```

## Advanced Features

### Difficulty-Based Personalities

Each difficulty level has a different AI personality:

```go
// Beginner: Encouraging and helpful
beginnerAI := ai.LLMConfig{
    Difficulty:  ai.DifficultyBeginner,
    Personality: "encouraging_teacher",
}

// Expert: Confident and analytical
expertAI := ai.LLMConfig{
    Difficulty:  ai.DifficultyExpert,
    Personality: "grandmaster",
}
```

**Personality Traits by Difficulty:**

- **Beginner**: Encouraging, explains basics, makes obvious moves
- **Easy**: Friendly, helpful, plays casually
- **Medium**: Balanced, conversational, strategic
- **Hard**: Confident, challenging, sharp play
- **Expert**: Analytical, professional, near-perfect play

### Provider-Specific Features

```go
// OpenAI: Balanced and reliable
openaiConfig := ai.LLMConfig{
    Provider: ai.ProviderOpenAI,
    Model:    "gpt-4o",  // Best for chess understanding
}

// Anthropic: Detailed analysis
claudeConfig := ai.LLMConfig{
    Provider: ai.ProviderAnthropic,
    Model:    "claude-3-5-sonnet-20241022",  // Excellent for teaching
}

// Gemini: Fast responses
geminiConfig := ai.LLMConfig{
    Provider: ai.ProviderGemini,
    Model:    "gemini-1.5-pro",  // Quick and efficient
}

// xAI: Creative commentary
grokConfig := ai.LLMConfig{
    Provider: ai.ProviderXAI,
    Model:    "grok-beta",  // Entertaining and witty
}

// DeepSeek: Cost-effective
deepseekConfig := ai.LLMConfig{
    Provider: ai.ProviderDeepSeek,
    Model:    "deepseek-chat",  // Budget-friendly
}
```

### Context Management

```go
// The AI maintains conversation context automatically
llmAI.Chat(ctx, "I'm trying to develop my pieces quickly", game)
// AI remembers this in subsequent conversations

llmAI.Chat(ctx, "What should I focus on next?", game)
// AI will refer back to your development strategy
```

### Custom Prompts

```go
// Advanced: Custom system prompts
config := ai.LLMConfig{
    Provider:      ai.ProviderOpenAI,
    Difficulty:    ai.DifficultyHard,
    Personality:   "aggressive_attacker",
    CustomPrompt:  "You are a chess grandmaster who loves tactical combinations...",
}
```

## API Integration

### HTTP Endpoints

Use the LLM AI through the HTTP API:

#### Request AI Move

```bash
curl -X POST http://localhost:8080/api/games/1/ai-move \
  -H "Content-Type: application/json" \
  -d '{
    "engine": "llm",
    "provider": "openai",
    "level": "expert"
  }'
```

Response:
```json
{
  "move": "Nf3",
  "from": "g1",
  "to": "f3",
  "notation": "Nf3",
  "provider": "openai"
}
```

#### Chat with AI

```bash
curl -X POST http://localhost:8080/api/games/1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "That was a brilliant sacrifice!",
    "provider": "anthropic"
  }'
```

Response:
```json
{
  "response": "Thank you! I calculated that sacrificing the knight would give me a decisive attack on your king. The key was seeing that after your king moves, I can follow up with Qh5+ and mate in three moves.",
  "provider": "anthropic"
}
```

#### Get Move Reaction

```bash
curl -X POST http://localhost:8080/api/games/1/react \
  -H "Content-Type: application/json" \
  -d '{
    "move": "Qh5",
    "provider": "xai"
  }'
```

Response:
```json
{
  "reaction": "Wow! That's a bold queen move! Either you've spotted a brilliant attack, or you're about to learn why we don't bring the queen out too early. I'm intrigued! 😏",
  "provider": "xai"
}
```

### WebSocket Integration

```javascript
// Real-time AI chat through WebSocket
const ws = new WebSocket('ws://localhost:8080/ws/games/1');

// Send chat message
ws.send(JSON.stringify({
  type: 'chat',
  message: 'What do you think of this position?',
  provider: 'openai'
}));

// Receive AI response
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  if (data.type === 'chat_response') {
    console.log('AI:', data.response);
  }
};
```

## Best Practices

### Error Handling

```go
// Always handle LLM failures gracefully
move, err := llmAI.GetBestMove(ctx, game)
if err != nil {
    log.Printf("LLM error: %v", err)
    // Fallback to traditional AI
    fallbackAI := ai.NewRandomAI()
    move, err = fallbackAI.GetBestMove(ctx, game)
    if err != nil {
        return fmt.Errorf("both AIs failed: %w", err)
    }
}
```

### Rate Limiting

```go
// Implement rate limiting to avoid API limits
import "golang.org/x/time/rate"

limiter := rate.NewLimiter(rate.Every(time.Second), 1)

func makeAIMove() error {
    if err := limiter.Wait(ctx); err != nil {
        return err
    }

    move, err := llmAI.GetBestMove(ctx, game)
    // ... rest of the logic
}
```

### Timeout Management

```go
// Use timeouts for LLM requests
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

move, err := llmAI.GetBestMove(ctx, game)
if err != nil {
    if errors.Is(err, context.DeadlineExceeded) {
        log.Println("AI thinking too long, using quick move")
        // Use faster fallback
    }
}
```

### Cost Optimization

```go
// Use cheaper models for less critical interactions
chatConfig := ai.LLMConfig{
    Provider: ai.ProviderOpenAI,
    Model:    "gpt-3.5-turbo",  // Cheaper for chat
}

moveConfig := ai.LLMConfig{
    Provider: ai.ProviderOpenAI,
    Model:    "gpt-4o",  // Better for move generation
}
```

## Troubleshooting

### Common Issues

#### API Key Problems

```go
// Validate API keys before use
if err := llmAI.ValidateConfig(); err != nil {
    log.Fatal("Invalid configuration:", err)
}
```

#### Network Issues

```go
// Handle network timeouts
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

move, err := llmAI.GetBestMove(ctx, game)
if err != nil {
    if errors.Is(err, context.DeadlineExceeded) {
        log.Println("Network timeout, retrying with fallback")
    }
}
```

#### Rate Limiting

```go
// Handle rate limit errors
if strings.Contains(err.Error(), "rate limit") {
    log.Println("Rate limited, waiting before retry")
    time.Sleep(60 * time.Second)
    // Retry with exponential backoff
}
```

### Debug Mode

```go
// Enable debug logging
config := ai.LLMConfig{
    Provider: ai.ProviderOpenAI,
    Debug:    true,  // Logs all API calls
}
```

### Performance Monitoring

```go
// Monitor LLM performance
start := time.Now()
move, err := llmAI.GetBestMove(ctx, game)
duration := time.Since(start)

log.Printf("LLM response time: %v", duration)
if duration > 10*time.Second {
    log.Println("LLM response slow, consider optimization")
}
```

## Example Applications

### Educational Chess Tutor

```go
func chessLesson(game *engine.Game) {
    tutor := createEducationalAI("anthropic", "patient_teacher")

    // Explain position
    explanation, _ := tutor.Chat(ctx, "Can you explain this position to a beginner?", game)
    fmt.Println("Tutor:", explanation)

    // Suggest next move with reasoning
    move, _ := tutor.GetBestMove(ctx, game)
    reasoning, _ := tutor.Chat(ctx, "Why is this move good?", game)
    fmt.Printf("Suggested move: %s\nReasoning: %s\n", move, reasoning)
}
```

### Entertainment Mode

```go
func funChess(game *engine.Game) {
    entertainer := createEntertainingAI("xai", "witty_commentator")

    // Get move with personality
    move, _ := entertainer.GetBestMove(ctx, game)
    game.MakeMove(move)

    // Add entertaining commentary
    reaction, _ := entertainer.ReactToMove(ctx, move, game)
    fmt.Printf("🎭 AI: %s\n", reaction)
}
```

### Analysis Engine

```go
func deepAnalysis(game *engine.Game) {
    analyst := createAnalyticalAI("openai", "analytical_master")

    analysis, _ := analyst.Chat(ctx, "Please provide a deep analysis of this position, including tactical and strategic considerations.", game)
    fmt.Println("📊 Analysis:", analysis)
}
```

## Next Steps

- **Performance Tuning**: See [Performance Optimization](Performance-Optimization)
- **Advanced API**: Check [API Reference](API-Reference)
- **Production Deployment**: Read [Deployment Guide](Deployment-Guide)
- **Custom Models**: Explore [Advanced Usage](Advanced-Usage)
