# Advanced Usage

Comprehensive guide for advanced features and production deployment of go-chess.

## Table of Contents

- [Production Deployment](#production-deployment)
- [Configuration Management](#configuration-management)
- [LLM Provider Integration](#llm-provider-integration)
- [Custom AI Engines](#custom-ai-engines)
- [Performance Optimization](#performance-optimization)
- [Security Considerations](#security-considerations)
- [Monitoring and Logging](#monitoring-and-logging)
- [WebSocket Integration](#websocket-integration)
- [Database Integration](#database-integration)
- [Testing and Validation](#testing-and-validation)

## Production Deployment

### Docker Deployment

Create a production-ready Docker setup:

**Dockerfile:**

```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o chess-server ./cmd/server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/chess-server .
COPY --from=builder /app/config.json .

EXPOSE 8080
CMD ["./chess-server"]
```

**docker-compose.yml:**

```yaml
version: '3.8'
services:
  chess-api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - CHESS_PORT=8080
      - CHESS_LOG_LEVEL=info
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    volumes:
      - ./logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    restart: unless-stopped

volumes:
  redis_data:
```

### Kubernetes Deployment

**deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chess-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chess-api
  template:
    metadata:
      labels:
        app: chess-api
    spec:
      containers:
      - name: chess-api
        image: your-registry/chess-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: CHESS_PORT
          value: "8080"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: chess-secrets
              key: openai-api-key
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: chess-api-service
spec:
  selector:
    app: chess-api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: LoadBalancer
```

## Configuration Management

### Environment-Based Configuration

```go
// config/config.go
package config

import (
    "encoding/json"
    "os"
    "strconv"
    "time"
)

type Config struct {
    Server   ServerConfig   `json:"server"`
    LLM      LLMConfig      `json:"llm"`
    Database DatabaseConfig `json:"database"`
    Redis    RedisConfig    `json:"redis"`
    Logging  LoggingConfig  `json:"logging"`
}

type ServerConfig struct {
    Port         int           `json:"port"`
    ReadTimeout  time.Duration `json:"read_timeout"`
    WriteTimeout time.Duration `json:"write_timeout"`
    IdleTimeout  time.Duration `json:"idle_timeout"`
    MaxGames     int           `json:"max_games"`
}

type LLMConfig struct {
    DefaultProvider string                    `json:"default_provider"`
    Providers       map[string]ProviderConfig `json:"providers"`
    RateLimit       RateLimitConfig           `json:"rate_limit"`
}

type ProviderConfig struct {
    APIKey      string  `json:"api_key"`
    Model       string  `json:"model"`
    MaxTokens   int     `json:"max_tokens"`
    Temperature float64 `json:"temperature"`
    Enabled     bool    `json:"enabled"`
}

func LoadConfig() (*Config, error) {
    config := &Config{
        Server: ServerConfig{
            Port:         getEnvInt("CHESS_PORT", 8080),
            ReadTimeout:  time.Duration(getEnvInt("READ_TIMEOUT", 30)) * time.Second,
            WriteTimeout: time.Duration(getEnvInt("WRITE_TIMEOUT", 30)) * time.Second,
            IdleTimeout:  time.Duration(getEnvInt("IDLE_TIMEOUT", 120)) * time.Second,
            MaxGames:     getEnvInt("MAX_GAMES", 1000),
        },
        LLM: LLMConfig{
            DefaultProvider: getEnv("DEFAULT_LLM_PROVIDER", "openai"),
            Providers: map[string]ProviderConfig{
                "openai": {
                    APIKey:      getEnv("OPENAI_API_KEY", ""),
                    Model:       getEnv("OPENAI_MODEL", "gpt-4"),
                    MaxTokens:   getEnvInt("OPENAI_MAX_TOKENS", 1000),
                    Temperature: getEnvFloat("OPENAI_TEMPERATURE", 0.7),
                    Enabled:     getEnvBool("OPENAI_ENABLED", true),
                },
                "anthropic": {
                    APIKey:      getEnv("ANTHROPIC_API_KEY", ""),
                    Model:       getEnv("ANTHROPIC_MODEL", "claude-3-5-sonnet-20241022"),
                    MaxTokens:   getEnvInt("ANTHROPIC_MAX_TOKENS", 1000),
                    Temperature: getEnvFloat("ANTHROPIC_TEMPERATURE", 0.7),
                    Enabled:     getEnvBool("ANTHROPIC_ENABLED", true),
                },
            },
            RateLimit: RateLimitConfig{
                RequestsPerMinute: getEnvInt("LLM_RATE_LIMIT", 10),
                BurstSize:         getEnvInt("LLM_BURST_SIZE", 5),
            },
        },
    }

    // Load from config file if exists
    if configFile := getEnv("CONFIG_FILE", "config.json"); configFile != "" {
        if data, err := os.ReadFile(configFile); err == nil {
            json.Unmarshal(data, config)
        }
    }

    return config, nil
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}

func getEnvInt(key string, defaultValue int) int {
    if value := os.Getenv(key); value != "" {
        if parsed, err := strconv.Atoi(value); err == nil {
            return parsed
        }
    }
    return defaultValue
}
```

### Dynamic Configuration

```go
// config/manager.go
package config

import (
    "context"
    "sync"
    "time"
)

type Manager struct {
    config *Config
    mu     sync.RWMutex

    // Watchers for config changes
    watchers []chan *Config
}

func NewManager(config *Config) *Manager {
    return &Manager{
        config:   config,
        watchers: make([]chan *Config, 0),
    }
}

func (m *Manager) Get() *Config {
    m.mu.RLock()
    defer m.mu.RUnlock()
    return m.config
}

func (m *Manager) Update(newConfig *Config) {
    m.mu.Lock()
    oldConfig := m.config
    m.config = newConfig
    m.mu.Unlock()

    // Notify watchers
    for _, watcher := range m.watchers {
        select {
        case watcher <- newConfig:
        default:
            // Non-blocking send
        }
    }

    log.Printf("Configuration updated: %+v -> %+v", oldConfig, newConfig)
}

func (m *Manager) Watch() <-chan *Config {
    ch := make(chan *Config, 1)
    m.watchers = append(m.watchers, ch)
    return ch
}

// Hot reload from file
func (m *Manager) StartFileWatcher(ctx context.Context, filename string) {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()

    var lastModTime time.Time

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            if stat, err := os.Stat(filename); err == nil {
                if stat.ModTime().After(lastModTime) {
                    lastModTime = stat.ModTime()
                    if newConfig, err := LoadConfigFromFile(filename); err == nil {
                        m.Update(newConfig)
                    }
                }
            }
        }
    }
}
```

## LLM Provider Integration

### Custom Provider Implementation

```go
// llm/provider.go
package llm

import (
    "context"
    "fmt"
)

type Provider interface {
    Chat(ctx context.Context, messages []Message) (*Response, error)
    React(ctx context.Context, position string, lastMove string) (*Response, error)
    AnalyzePosition(ctx context.Context, fen string) (*Analysis, error)
    GetMoveRecommendation(ctx context.Context, fen string, difficulty string) (*MoveRecommendation, error)
}

type Message struct {
    Role    string `json:"role"`    // "user", "assistant", "system"
    Content string `json:"content"`
}

type Response struct {
    Content   string            `json:"content"`
    Usage     TokenUsage        `json:"usage"`
    Metadata  map[string]string `json:"metadata"`
}

type TokenUsage struct {
    InputTokens  int `json:"input_tokens"`
    OutputTokens int `json:"output_tokens"`
    TotalTokens  int `json:"total_tokens"`
}

// Custom provider example
type CustomProvider struct {
    apiKey  string
    baseURL string
    model   string
    client  *http.Client
}

func NewCustomProvider(apiKey, baseURL, model string) *CustomProvider {
    return &CustomProvider{
        apiKey:  apiKey,
        baseURL: baseURL,
        model:   model,
        client:  &http.Client{Timeout: 30 * time.Second},
    }
}

func (p *CustomProvider) Chat(ctx context.Context, messages []Message) (*Response, error) {
    // Implement custom API call
    request := map[string]interface{}{
        "model":    p.model,
        "messages": messages,
        "max_tokens": 1000,
    }

    // Make HTTP request to custom API
    response, err := p.makeRequest(ctx, "/chat/completions", request)
    if err != nil {
        return nil, fmt.Errorf("custom provider chat error: %w", err)
    }

    return p.parseResponse(response)
}

// Provider registry
type Registry struct {
    providers map[string]Provider
    mu        sync.RWMutex
}

func NewRegistry() *Registry {
    return &Registry{
        providers: make(map[string]Provider),
    }
}

func (r *Registry) Register(name string, provider Provider) {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.providers[name] = provider
}

func (r *Registry) Get(name string) (Provider, bool) {
    r.mu.RLock()
    defer r.mu.RUnlock()
    provider, exists := r.providers[name]
    return provider, exists
}

func (r *Registry) List() []string {
    r.mu.RLock()
    defer r.mu.RUnlock()

    names := make([]string, 0, len(r.providers))
    for name := range r.providers {
        names = append(names, name)
    }
    return names
}
```

### Provider Load Balancing

```go
// llm/balancer.go
package llm

import (
    "context"
    "errors"
    "math/rand"
    "sync"
    "time"
)

type LoadBalancer struct {
    providers []WeightedProvider
    strategy  BalanceStrategy
    mu        sync.RWMutex
}

type WeightedProvider struct {
    Provider Provider
    Weight   int
    Enabled  bool

    // Health metrics
    ErrorRate    float64
    AvgLatency   time.Duration
    LastError    time.Time
    RequestCount int64
}

type BalanceStrategy int

const (
    RoundRobin BalanceStrategy = iota
    WeightedRandom
    LeastConnections
    HealthBased
)

func NewLoadBalancer(strategy BalanceStrategy) *LoadBalancer {
    return &LoadBalancer{
        providers: make([]WeightedProvider, 0),
        strategy:  strategy,
    }
}

func (lb *LoadBalancer) AddProvider(provider Provider, weight int) {
    lb.mu.Lock()
    defer lb.mu.Unlock()

    lb.providers = append(lb.providers, WeightedProvider{
        Provider: provider,
        Weight:   weight,
        Enabled:  true,
    })
}

func (lb *LoadBalancer) Chat(ctx context.Context, messages []Message) (*Response, error) {
    provider, err := lb.selectProvider()
    if err != nil {
        return nil, err
    }

    start := time.Now()
    response, err := provider.Provider.Chat(ctx, messages)
    duration := time.Since(start)

    // Update metrics
    lb.updateMetrics(provider, err, duration)

    return response, err
}

func (lb *LoadBalancer) selectProvider() (*WeightedProvider, error) {
    lb.mu.RLock()
    defer lb.mu.RUnlock()

    enabled := lb.getEnabledProviders()
    if len(enabled) == 0 {
        return nil, errors.New("no enabled providers available")
    }

    switch lb.strategy {
    case WeightedRandom:
        return lb.selectWeightedRandom(enabled), nil
    case HealthBased:
        return lb.selectHealthBased(enabled), nil
    default:
        return lb.selectRoundRobin(enabled), nil
    }
}

func (lb *LoadBalancer) selectWeightedRandom(providers []*WeightedProvider) *WeightedProvider {
    totalWeight := 0
    for _, p := range providers {
        totalWeight += p.Weight
    }

    r := rand.Intn(totalWeight)
    for _, p := range providers {
        r -= p.Weight
        if r < 0 {
            return p
        }
    }
    return providers[0]
}

func (lb *LoadBalancer) selectHealthBased(providers []*WeightedProvider) *WeightedProvider {
    best := providers[0]
    bestScore := lb.calculateHealthScore(best)

    for _, p := range providers[1:] {
        score := lb.calculateHealthScore(p)
        if score > bestScore {
            best = p
            bestScore = score
        }
    }
    return best
}

func (lb *LoadBalancer) calculateHealthScore(p *WeightedProvider) float64 {
    // Higher score = better health
    score := 1.0 - p.ErrorRate

    // Penalty for high latency
    if p.AvgLatency > time.Second {
        score *= 0.5
    }

    // Penalty for recent errors
    if time.Since(p.LastError) < 5*time.Minute {
        score *= 0.7
    }

    return score * float64(p.Weight)
}
```

## Custom AI Engines

### Minimax Engine

```go
// engine/minimax.go
package engine

import (
    "math"
    "time"
)

type MinimaxEngine struct {
    maxDepth     int
    timeLimit    time.Duration
    evaluator    PositionEvaluator
    transTable   map[string]TranspositionEntry
}

type TranspositionEntry struct {
    Score     float64
    Depth     int
    NodeType  NodeType
    BestMove  Move
    Timestamp time.Time
}

type NodeType int

const (
    ExactNode NodeType = iota
    AlphaNode
    BetaNode
)

func NewMinimaxEngine(depth int, timeLimit time.Duration) *MinimaxEngine {
    return &MinimaxEngine{
        maxDepth:  depth,
        timeLimit: timeLimit,
        evaluator: NewStandardEvaluator(),
        transTable: make(map[string]TranspositionEntry),
    }
}

func (e *MinimaxEngine) GetBestMove(position *Position) (Move, float64) {
    start := time.Now()

    var bestMove Move
    bestScore := math.Inf(-1)

    // Iterative deepening
    for depth := 1; depth <= e.maxDepth; depth++ {
        if time.Since(start) > e.timeLimit {
            break
        }

        score, move := e.minimax(position, depth, math.Inf(-1), math.Inf(1), true, start)
        if move != (Move{}) {
            bestMove = move
            bestScore = score
        }
    }

    return bestMove, bestScore
}

func (e *MinimaxEngine) minimax(pos *Position, depth int, alpha, beta float64, maximizing bool, start time.Time) (float64, Move) {
    // Time check
    if time.Since(start) > e.timeLimit {
        return e.evaluator.Evaluate(pos), Move{}
    }

    // Check transposition table
    hash := pos.Hash()
    if entry, exists := e.transTable[hash]; exists && entry.Depth >= depth {
        switch entry.NodeType {
        case ExactNode:
            return entry.Score, entry.BestMove
        case AlphaNode:
            if entry.Score <= alpha {
                return entry.Score, entry.BestMove
            }
        case BetaNode:
            if entry.Score >= beta {
                return entry.Score, entry.BestMove
            }
        }
    }

    // Terminal node
    if depth == 0 || pos.IsGameOver() {
        score := e.evaluator.Evaluate(pos)
        e.storeTransposition(hash, score, depth, ExactNode, Move{})
        return score, Move{}
    }

    moves := pos.GetLegalMoves()
    e.orderMoves(moves, pos)

    var bestMove Move
    nodeType := AlphaNode

    if maximizing {
        maxScore := math.Inf(-1)
        for _, move := range moves {
            newPos := pos.MakeMove(move)
            score, _ := e.minimax(newPos, depth-1, alpha, beta, false, start)

            if score > maxScore {
                maxScore = score
                bestMove = move
            }

            alpha = math.Max(alpha, score)
            if beta <= alpha {
                nodeType = BetaNode
                break // Beta cutoff
            }
        }

        if maxScore > alpha {
            nodeType = ExactNode
        }

        e.storeTransposition(hash, maxScore, depth, nodeType, bestMove)
        return maxScore, bestMove
    } else {
        minScore := math.Inf(1)
        for _, move := range moves {
            newPos := pos.MakeMove(move)
            score, _ := e.minimax(newPos, depth-1, alpha, beta, true, start)

            if score < minScore {
                minScore = score
                bestMove = move
            }

            beta = math.Min(beta, score)
            if beta <= alpha {
                nodeType = AlphaNode
                break // Alpha cutoff
            }
        }

        if minScore < beta {
            nodeType = ExactNode
        }

        e.storeTransposition(hash, minScore, depth, nodeType, bestMove)
        return minScore, bestMove
    }
}

func (e *MinimaxEngine) orderMoves(moves []Move, pos *Position) {
    // Sort moves by estimated value (MVV-LVA, killer moves, etc.)
    sort.Slice(moves, func(i, j int) bool {
        return e.moveValue(moves[i], pos) > e.moveValue(moves[j], pos)
    })
}

func (e *MinimaxEngine) moveValue(move Move, pos *Position) int {
    value := 0

    // Captures
    if captured := pos.GetPieceAt(move.To); captured != nil {
        value += captured.Value() * 10 - pos.GetPieceAt(move.From).Value()
    }

    // Promotions
    if move.Promotion != nil {
        value += move.Promotion.Value() * 10
    }

    // Checks
    if pos.MakeMove(move).IsInCheck() {
        value += 50
    }

    return value
}
```

### Position Evaluator

```go
// engine/evaluator.go
package engine

type PositionEvaluator interface {
    Evaluate(position *Position) float64
}

type StandardEvaluator struct {
    pieceValues map[PieceType]int
    pst         map[PieceType][64]int // Piece-square tables
}

func NewStandardEvaluator() *StandardEvaluator {
    return &StandardEvaluator{
        pieceValues: map[PieceType]int{
            Pawn:   100,
            Knight: 320,
            Bishop: 330,
            Rook:   500,
            Queen:  900,
            King:   20000,
        },
        pst: initializePieceSquareTables(),
    }
}

func (e *StandardEvaluator) Evaluate(pos *Position) float64 {
    if pos.IsCheckmate() {
        if pos.ToMove == White {
            return -math.Inf(1) // Black wins
        }
        return math.Inf(1) // White wins
    }

    if pos.IsStalemate() || pos.IsInsufficientMaterial() {
        return 0 // Draw
    }

    score := 0.0

    // Material and position evaluation
    for square := 0; square < 64; square++ {
        piece := pos.Board[square]
        if piece == nil {
            continue
        }

        value := float64(e.pieceValues[piece.Type()])
        value += float64(e.pst[piece.Type()][square]) / 100.0

        if piece.Color() == White {
            score += value
        } else {
            score -= value
        }
    }

    // Positional factors
    score += e.evaluatePawnStructure(pos)
    score += e.evaluateKingSafety(pos)
    score += e.evaluatePieceMobility(pos)
    score += e.evaluateCenter(pos)

    // Endgame adjustments
    if e.isEndgame(pos) {
        score += e.evaluateEndgame(pos)
    }

    return score
}

func (e *StandardEvaluator) evaluatePawnStructure(pos *Position) float64 {
    score := 0.0

    whitePawns := pos.GetPieces(White, Pawn)
    blackPawns := pos.GetPieces(Black, Pawn)

    // Doubled pawns penalty
    for file := 0; file < 8; file++ {
        whiteCount := e.countPawnsOnFile(whitePawns, file)
        blackCount := e.countPawnsOnFile(blackPawns, file)

        if whiteCount > 1 {
            score -= float64(whiteCount-1) * 20
        }
        if blackCount > 1 {
            score += float64(blackCount-1) * 20
        }
    }

    // Isolated pawns penalty
    for _, pawn := range whitePawns {
        if e.isIsolatedPawn(pawn, whitePawns) {
            score -= 15
        }
    }
    for _, pawn := range blackPawns {
        if e.isIsolatedPawn(pawn, blackPawns) {
            score += 15
        }
    }

    // Passed pawns bonus
    for _, pawn := range whitePawns {
        if e.isPassedPawn(pawn, blackPawns, White) {
            score += float64(e.passedPawnBonus(pawn, White))
        }
    }
    for _, pawn := range blackPawns {
        if e.isPassedPawn(pawn, whitePawns, Black) {
            score -= float64(e.passedPawnBonus(pawn, Black))
        }
    }

    return score
}

func (e *StandardEvaluator) evaluateKingSafety(pos *Position) float64 {
    score := 0.0

    whiteKing := pos.GetKing(White)
    blackKing := pos.GetKing(Black)

    // Castling rights
    if pos.CanCastle(White, KingSide) || pos.CanCastle(White, QueenSide) {
        score += 10
    }
    if pos.CanCastle(Black, KingSide) || pos.CanCastle(Black, QueenSide) {
        score -= 10
    }

    // King exposure
    whiteExposure := e.calculateKingExposure(whiteKing, pos, White)
    blackExposure := e.calculateKingExposure(blackKing, pos, Black)

    score -= float64(whiteExposure) * 5
    score += float64(blackExposure) * 5

    return score
}
```

## Performance Optimization

### Caching Strategy

```go
// cache/game_cache.go
package cache

import (
    "context"
    "encoding/json"
    "fmt"
    "time"

    "github.com/go-redis/redis/v8"
)

type GameCache struct {
    redis  *redis.Client
    prefix string
    ttl    time.Duration
}

func NewGameCache(redisURL string) (*GameCache, error) {
    opt, err := redis.ParseURL(redisURL)
    if err != nil {
        return nil, err
    }

    client := redis.NewClient(opt)

    return &GameCache{
        redis:  client,
        prefix: "chess:game:",
        ttl:    24 * time.Hour,
    }, nil
}

func (c *GameCache) GetGame(ctx context.Context, gameID string) (*Game, error) {
    key := c.prefix + gameID

    data, err := c.redis.Get(ctx, key).Result()
    if err == redis.Nil {
        return nil, ErrGameNotFound
    }
    if err != nil {
        return nil, err
    }

    var game Game
    if err := json.Unmarshal([]byte(data), &game); err != nil {
        return nil, err
    }

    return &game, nil
}

func (c *GameCache) SetGame(ctx context.Context, game *Game) error {
    key := c.prefix + game.ID

    data, err := json.Marshal(game)
    if err != nil {
        return err
    }

    return c.redis.Set(ctx, key, data, c.ttl).Err()
}

func (c *GameCache) DeleteGame(ctx context.Context, gameID string) error {
    key := c.prefix + gameID
    return c.redis.Del(ctx, key).Err()
}

// Move cache for position analysis
type MoveCache struct {
    redis  *redis.Client
    prefix string
    ttl    time.Duration
}

func (c *MoveCache) GetAnalysis(ctx context.Context, fen string) (*Analysis, error) {
    key := c.prefix + "analysis:" + fen

    data, err := c.redis.Get(ctx, key).Result()
    if err == redis.Nil {
        return nil, nil
    }
    if err != nil {
        return nil, err
    }

    var analysis Analysis
    if err := json.Unmarshal([]byte(data), &analysis); err != nil {
        return nil, err
    }

    return &analysis, nil
}

func (c *MoveCache) SetAnalysis(ctx context.Context, fen string, analysis *Analysis) error {
    key := c.prefix + "analysis:" + fen

    data, err := json.Marshal(analysis)
    if err != nil {
        return err
    }

    return c.redis.Set(ctx, key, data, c.ttl).Err()
}
```

### Connection Pooling

```go
// server/pool.go
package server

import (
    "context"
    "sync"
    "time"
)

type ConnectionPool struct {
    connections chan *Connection
    factory     func() (*Connection, error)
    maxSize     int
    minSize     int
    mu          sync.Mutex
    closed      bool
}

type Connection struct {
    conn      net.Conn
    createdAt time.Time
    lastUsed  time.Time
}

func NewConnectionPool(factory func() (*Connection, error), minSize, maxSize int) *ConnectionPool {
    pool := &ConnectionPool{
        connections: make(chan *Connection, maxSize),
        factory:     factory,
        maxSize:     maxSize,
        minSize:     minSize,
    }

    // Initialize minimum connections
    for i := 0; i < minSize; i++ {
        if conn, err := factory(); err == nil {
            pool.connections <- conn
        }
    }

    return pool
}

func (p *ConnectionPool) Get(ctx context.Context) (*Connection, error) {
    select {
    case conn := <-p.connections:
        if p.isValid(conn) {
            conn.lastUsed = time.Now()
            return conn, nil
        }
        // Connection invalid, create new one
        return p.factory()
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
        // No available connections, create new one if under limit
        if len(p.connections) < p.maxSize {
            return p.factory()
        }

        // Wait for available connection
        select {
        case conn := <-p.connections:
            conn.lastUsed = time.Now()
            return conn, nil
        case <-ctx.Done():
            return nil, ctx.Err()
        }
    }
}

func (p *ConnectionPool) Put(conn *Connection) {
    if p.closed || !p.isValid(conn) {
        conn.Close()
        return
    }

    select {
    case p.connections <- conn:
        // Successfully returned to pool
    default:
        // Pool is full, close connection
        conn.Close()
    }
}

func (p *ConnectionPool) isValid(conn *Connection) bool {
    // Check if connection is still valid
    maxAge := 30 * time.Minute
    maxIdle := 5 * time.Minute

    if time.Since(conn.createdAt) > maxAge {
        return false
    }

    if time.Since(conn.lastUsed) > maxIdle {
        return false
    }

    return true
}

func (p *ConnectionPool) Close() {
    p.mu.Lock()
    defer p.mu.Unlock()

    if p.closed {
        return
    }

    p.closed = true
    close(p.connections)

    // Close all connections
    for conn := range p.connections {
        conn.Close()
    }
}
```

## Security Considerations

### Rate Limiting

```go
// middleware/ratelimit.go
package middleware

import (
    "net/http"
    "time"

    "golang.org/x/time/rate"
)

type RateLimiter struct {
    limiters map[string]*rate.Limiter
    mu       sync.RWMutex
    rate     rate.Limit
    burst    int
}

func NewRateLimiter(rps int, burst int) *RateLimiter {
    return &RateLimiter{
        limiters: make(map[string]*rate.Limiter),
        rate:     rate.Limit(rps),
        burst:    burst,
    }
}

func (rl *RateLimiter) getLimiter(key string) *rate.Limiter {
    rl.mu.Lock()
    defer rl.mu.Unlock()

    limiter, exists := rl.limiters[key]
    if !exists {
        limiter = rate.NewLimiter(rl.rate, rl.burst)
        rl.limiters[key] = limiter
    }

    return limiter
}

func (rl *RateLimiter) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        key := getClientIP(r)
        limiter := rl.getLimiter(key)

        if !limiter.Allow() {
            http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
            return
        }

        next.ServeHTTP(w, r)
    })
}

// LLM-specific rate limiting
type LLMRateLimiter struct {
    limiters map[string]*TokenBucket
    mu       sync.RWMutex
}

type TokenBucket struct {
    tokens    int
    maxTokens int
    refillRate int
    lastRefill time.Time
    mu        sync.Mutex
}

func (tb *TokenBucket) Allow(cost int) bool {
    tb.mu.Lock()
    defer tb.mu.Unlock()

    now := time.Now()
    elapsed := now.Sub(tb.lastRefill).Seconds()

    // Refill tokens
    tokensToAdd := int(elapsed * float64(tb.refillRate))
    tb.tokens = min(tb.maxTokens, tb.tokens + tokensToAdd)
    tb.lastRefill = now

    if tb.tokens >= cost {
        tb.tokens -= cost
        return true
    }

    return false
}
```

### Input Validation

```go
// validation/game.go
package validation

import (
    "errors"
    "regexp"
    "strings"
)

var (
    algebraicNotationRegex = regexp.MustCompile(`^[a-h][1-8]([a-h][1-8])?[NBRQ]?[+#]?$`)
    fenRegex              = regexp.MustCompile(`^[rnbqkpRNBQKP1-8/]+\s[bw]\s[KQkq-]+\s[a-h1-8-]+\s\d+\s\d+$`)
)

type GameValidator struct{}

func NewGameValidator() *GameValidator {
    return &GameValidator{}
}

func (v *GameValidator) ValidateMove(move string) error {
    if move == "" {
        return errors.New("move cannot be empty")
    }

    if len(move) > 10 {
        return errors.New("move notation too long")
    }

    // Sanitize input
    move = strings.TrimSpace(move)

    // Check for SQL injection patterns
    if containsSQLInjection(move) {
        return errors.New("invalid characters in move")
    }

    // Validate format
    if !algebraicNotationRegex.MatchString(move) && !isValidCoordinateMove(move) {
        return errors.New("invalid move notation")
    }

    return nil
}

func (v *GameValidator) ValidateFEN(fen string) error {
    if fen == "" {
        return errors.New("FEN cannot be empty")
    }

    if len(fen) > 100 {
        return errors.New("FEN too long")
    }

    if containsSQLInjection(fen) {
        return errors.New("invalid characters in FEN")
    }

    if !fenRegex.MatchString(fen) {
        return errors.New("invalid FEN format")
    }

    return nil
}

func (v *GameValidator) ValidateMessage(message string) error {
    if len(message) == 0 {
        return errors.New("message cannot be empty")
    }

    if len(message) > 1000 {
        return errors.New("message too long")
    }

    // Check for harmful content
    if containsHarmfulContent(message) {
        return errors.New("message contains harmful content")
    }

    return nil
}

func containsSQLInjection(input string) bool {
    dangerous := []string{
        "SELECT", "INSERT", "UPDATE", "DELETE", "DROP", "CREATE",
        "--", "/*", "*/", "xp_", "sp_", "UNION", "OR 1=1",
    }

    upper := strings.ToUpper(input)
    for _, pattern := range dangerous {
        if strings.Contains(upper, pattern) {
            return true
        }
    }

    return false
}

func containsHarmfulContent(message string) bool {
    // Implement content filtering
    // Check for abusive language, spam patterns, etc.
    return false
}
```

## Monitoring and Logging

### Structured Logging

```go
// logging/logger.go
package logging

import (
    "context"
    "os"
    "time"

    "github.com/sirupsen/logrus"
)

type Logger struct {
    *logrus.Logger
    component string
}

func NewLogger(component string) *Logger {
    logger := logrus.New()

    // Configure format
    logger.SetFormatter(&logrus.JSONFormatter{
        TimestampFormat: time.RFC3339,
        FieldMap: logrus.FieldMap{
            logrus.FieldKeyTime:  "timestamp",
            logrus.FieldKeyLevel: "level",
            logrus.FieldKeyMsg:   "message",
        },
    })

    // Set level from environment
    if level := os.Getenv("LOG_LEVEL"); level != "" {
        if parsedLevel, err := logrus.ParseLevel(level); err == nil {
            logger.SetLevel(parsedLevel)
        }
    }

    return &Logger{
        Logger:    logger,
        component: component,
    }
}

func (l *Logger) WithContext(ctx context.Context) *logrus.Entry {
    entry := l.WithField("component", l.component)

    // Add request ID if available
    if reqID := ctx.Value("request_id"); reqID != nil {
        entry = entry.WithField("request_id", reqID)
    }

    // Add user ID if available
    if userID := ctx.Value("user_id"); userID != nil {
        entry = entry.WithField("user_id", userID)
    }

    return entry
}

func (l *Logger) LogGameEvent(ctx context.Context, gameID string, event string, data map[string]interface{}) {
    entry := l.WithContext(ctx).WithFields(logrus.Fields{
        "game_id": gameID,
        "event":   event,
    })

    for k, v := range data {
        entry = entry.WithField(k, v)
    }

    entry.Info("Game event")
}

func (l *Logger) LogLLMRequest(ctx context.Context, provider string, model string, tokenCount int, duration time.Duration) {
    l.WithContext(ctx).WithFields(logrus.Fields{
        "provider":    provider,
        "model":       model,
        "tokens":      tokenCount,
        "duration_ms": duration.Milliseconds(),
    }).Info("LLM request completed")
}
```

### Metrics Collection

```go
// metrics/collector.go
package metrics

import (
    "context"
    "sync"
    "time"

    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

type Collector struct {
    // Game metrics
    gamesCreated     prometheus.Counter
    gamesCompleted   prometheus.Counter
    movesMade        prometheus.Counter
    gamesDuration    prometheus.Histogram

    // LLM metrics
    llmRequests      *prometheus.CounterVec
    llmDuration      *prometheus.HistogramVec
    llmTokens        *prometheus.CounterVec

    // API metrics
    apiRequests      *prometheus.CounterVec
    apiDuration      *prometheus.HistogramVec

    // System metrics
    activeGames      prometheus.Gauge
    memoryUsage      prometheus.Gauge
    goroutines       prometheus.Gauge
}

func NewCollector() *Collector {
    return &Collector{
        gamesCreated: promauto.NewCounter(prometheus.CounterOpts{
            Name: "chess_games_created_total",
            Help: "Total number of chess games created",
        }),

        gamesCompleted: promauto.NewCounter(prometheus.CounterOpts{
            Name: "chess_games_completed_total",
            Help: "Total number of chess games completed",
        }),

        movesMade: promauto.NewCounter(prometheus.CounterOpts{
            Name: "chess_moves_made_total",
            Help: "Total number of moves made",
        }),

        gamesDuration: promauto.NewHistogram(prometheus.HistogramOpts{
            Name:    "chess_game_duration_seconds",
            Help:    "Duration of chess games in seconds",
            Buckets: prometheus.ExponentialBuckets(60, 2, 10), // 1min to 17+ hours
        }),

        llmRequests: promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "chess_llm_requests_total",
                Help: "Total number of LLM requests",
            },
            []string{"provider", "model", "type"},
        ),

        llmDuration: promauto.NewHistogramVec(
            prometheus.HistogramOpts{
                Name:    "chess_llm_request_duration_seconds",
                Help:    "Duration of LLM requests",
                Buckets: prometheus.ExponentialBuckets(0.1, 2, 10),
            },
            []string{"provider", "model"},
        ),

        llmTokens: promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "chess_llm_tokens_total",
                Help: "Total number of LLM tokens used",
            },
            []string{"provider", "model", "type"},
        ),

        apiRequests: promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "chess_api_requests_total",
                Help: "Total number of API requests",
            },
            []string{"method", "endpoint", "status"},
        ),

        apiDuration: promauto.NewHistogramVec(
            prometheus.HistogramOpts{
                Name:    "chess_api_request_duration_seconds",
                Help:    "Duration of API requests",
                Buckets: prometheus.DefBuckets,
            },
            []string{"method", "endpoint"},
        ),

        activeGames: promauto.NewGauge(prometheus.GaugeOpts{
            Name: "chess_active_games",
            Help: "Number of active chess games",
        }),
    }
}

func (c *Collector) RecordGameCreated() {
    c.gamesCreated.Inc()
}

func (c *Collector) RecordGameCompleted(duration time.Duration) {
    c.gamesCompleted.Inc()
    c.gamesDuration.Observe(duration.Seconds())
}

func (c *Collector) RecordMove() {
    c.movesMade.Inc()
}

func (c *Collector) RecordLLMRequest(provider, model, requestType string, duration time.Duration, inputTokens, outputTokens int) {
    c.llmRequests.WithLabelValues(provider, model, requestType).Inc()
    c.llmDuration.WithLabelValues(provider, model).Observe(duration.Seconds())
    c.llmTokens.WithLabelValues(provider, model, "input").Add(float64(inputTokens))
    c.llmTokens.WithLabelValues(provider, model, "output").Add(float64(outputTokens))
}

func (c *Collector) RecordAPIRequest(method, endpoint, status string, duration time.Duration) {
    c.apiRequests.WithLabelValues(method, endpoint, status).Inc()
    c.apiDuration.WithLabelValues(method, endpoint).Observe(duration.Seconds())
}

func (c *Collector) SetActiveGames(count int) {
    c.activeGames.Set(float64(count))
}
```

## Next Steps

For more specific implementation details, see:

- **[API Reference](API-Reference)** - Complete HTTP API documentation
- **[LLM AI Guide](LLM-AI-Guide)** - Detailed LLM integration guide
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Basic Usage](Basic-Usage)** - Fundamental concepts and patterns
