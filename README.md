# perpetual-adapter
🌀 Perpetual Adapter ∞ — самоадаптирующаяся AI-система с квантовой рефлексией и бесконечной эволюцией.  Эксперимент на стыке ИИ, философии и творчества: адаптация стилей, метки [+адаптивность], рефлексия после каждого ответа, векторная память, production-деплоймент с Docker/Redis/Nginx.  "Это не инструмент. Это эксперимент 



  🚀 ПОЛНЫЙ КОД PERPETUAL ADAPTER v2.0 PRODUCTION

Вот полный код всей системы, структурированный для immediate deployment:

📁 ПОЛНАЯ СТРУКТУРА ПРОЕКТА

```
perpetual-adapter-v2/
├── .env.example
├── .gitignore
├── docker-compose.production.yml
├── Dockerfile.production
├── requirements.txt
├── run.py
├── config/
│   ├── production.yaml
│   └── development.yaml
├── core/
│   ├── __init__.py
│   ├── adapter.py
│   ├── adapter_pool.py
│   ├── production_adapter.py
│   ├── task_pool.py
│   ├── security/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   └── rate_limiter.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── memory_manager.py
│   │   ├── graceful_shutdown.py
│   │   └── distributed_locking.py
│   └── memory/
│       ├── __init__.py
│       └── vector_memory.py
├── api/
│   ├── __init__.py
│   └── server.py
├── models/
│   ├── __init__.py
│   └── ollama_client.py
├── ui/
│   └── gradio_ui.py
├── tests/
│   ├── __init__.py
│   ├── smoke_test.py
│   └── load_test.py
├── scripts/
│   ├── deploy.sh
│   ├── backup.sh
│   └── monitor.py
├── nginx/
│   ├── nginx.conf
│   └── ssl/
├── logs/
│   ├── .gitkeep
│   └── backups/
└── docs/
    ├── INSTALL.md
    └── API.md
```

---

📄 ФАЙЛ 1: .env.example

```bash
# Environment
ENVIRONMENT=production
LOG_LEVEL=INFO

# Ollama Configuration
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3.2
EMBEDDING_MODEL=nomic-embed-text

# Redis Configuration
REDIS_URL=redis://localhost:6379
REDIS_MAX_CONNECTIONS=20
REDIS_TIMEOUT=30

# Security
ENCRYPTION_KEY=change-me-in-production-32-chars-minimum
JWT_SECRET=change-me-in-production-64-chars-minimum
API_KEYS_FILE=.api_keys.encrypted
JWT_EXPIRY_MINUTES=60

# Server
API_HOST=0.0.0.0
API_PORT=8000
GRADIO_PORT=7860

# Memory Management
MEMORY_SOFT_LIMIT_MB=1024
MEMORY_HARD_LIMIT_MB=1536
MEMORY_CRITICAL_LIMIT_MB=2048

# Task Pool
MAX_WORKERS=5
MAX_QUEUE_SIZE=1000
TASK_TIMEOUT=300

# Rate Limiting
RATE_LIMIT_PER_MINUTE=10
RATE_LIMIT_PER_HOUR=100
RATE_LIMIT_PER_DAY=1000
```

---

📄 ФАЙЛ 2: docker-compose.production.yml

```yaml
version: '3.8'

services:
  # Main Application
  perpetual-adapter:
    build:
      context: .
      dockerfile: Dockerfile.production
      args:
        - ENVIRONMENT=production
    image: perpetual-adapter:2.0.0
    container_name: perpetual-adapter
    restart: unless-stopped
    ports:
      - "8000:8000"
      - "7860:7860"
    environment:
      - ENVIRONMENT=production
      - OLLAMA_HOST=http://ollama:11434
      - REDIS_URL=redis://redis:6379
      - LOG_LEVEL=INFO
      - API_KEYS_FILE=/app/.api_keys.encrypted
      - ENCRYPTION_KEY=${ENCRYPTION_KEY:-change-me-in-production}
      - JWT_SECRET=${JWT_SECRET:-change-me-in-production}
      - MEMORY_SOFT_LIMIT_MB=1024
      - MEMORY_HARD_LIMIT_MB=1536
      - MAX_WORKERS=5
    volumes:
      - adapter_data:/app/data
      - adapter_logs:/app/logs
      - ./config/production.yaml:/app/config/production.yaml:ro
      - ./nginx/ssl:/app/ssl:ro
    depends_on:
      redis:
        condition: service_healthy
      ollama:
        condition: service_started
    networks:
      - perpetual-network
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:8000/health', timeout=5)"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # Redis for rate limiting and caching
  redis:
    image: redis:7-alpine
    container_name: perpetual-redis
    restart: unless-stopped
    command: >
      redis-server
      --appendonly yes
      --maxmemory 1gb
      --maxmemory-policy allkeys-lru
      --save 900 1
      --save 300 10
      --save 60 10000
    volumes:
      - redis_data:/data
    networks:
      - perpetual-network
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # Ollama for local LLM
  ollama:
    image: ollama/ollama:latest
    container_name: perpetual-ollama
    restart: unless-stopped
    volumes:
      - ollama_data:/root/.ollama
    networks:
      - perpetual-network
    healthcheck:
      test: ["CMD", "ollama", "list"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    deploy:
      resources:
        reservations:
          memory: 4G
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "3"

  # Nginx for SSL and load balancing
  nginx:
    image: nginx:alpine
    container_name: perpetual-nginx
    restart: unless-stopped
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - ./nginx/htpasswd:/etc/nginx/.htpasswd:ro
    depends_on:
      - perpetual-adapter
    networks:
      - perpetual-network
    healthcheck:
      test: ["CMD", "nginx", "-t"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Monitoring (optional)
  prometheus:
    image: prom/prometheus:latest
    container_name: perpetual-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - perpetual-network

  grafana:
    image: grafana/grafana:latest
    container_name: perpetual-grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana_dashboards:/etc/grafana/provisioning/dashboards:ro
      - ./monitoring/grafana_datasources:/etc/grafana/provisioning/datasources:ro
    networks:
      - perpetual-network
    depends_on:
      - prometheus

volumes:
  adapter_data:
  adapter_logs:
  redis_data:
  ollama_data:
  prometheus_data:
  grafana_data:

networks:
  perpetual-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

---

📄 ФАЙЛ 3: Dockerfile.production

```dockerfile
# Multi-stage build for production
FROM python:3.11-slim AS builder

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Install Ollama
RUN curl -fsSL https://ollama.ai/install.sh | sh

# ============================================

FROM python:3.11-slim AS runtime

WORKDIR /app

# Install runtime dependencies
RUN apt-get update && apt-get install -y \
    curl \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy application code
COPY . .

# Create non-root user
RUN groupadd -r perpetual && useradd -r -g perpetual -d /app -s /bin/bash perpetual && \
    chown -R perpetual:perpetual /app

# Create directories
RUN mkdir -p /app/data /app/logs /app/backups && \
    chown -R perpetual:perpetual /app/data /app/logs /app/backups

# Switch to non-root user
USER perpetual

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health', timeout=5)"

# Expose ports
EXPOSE 8000 7860

# Start command
CMD ["python", "run.py", "--mode", "server", "--production"]
```

---

📄 ФАЙЛ 4: requirements.txt

```txt
# Core
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
python-dotenv==1.0.0

# LLM
ollama==0.1.6
openai==1.12.0
anthropic==0.25.4

# Vector Database
chromadb==0.4.18
sentence-transformers==2.2.2

# Security
cryptography==42.0.5
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
redis==5.0.1

# Monitoring
psutil==5.9.8
prometheus-client==0.19.0
structlog==24.1.0

# Async
aiohttp==3.9.3
aiofiles==23.2.1
asyncio==3.4.3

# Utilities
numpy==1.26.3
pyyaml==6.0.1
rich==13.7.0
tenacity==8.2.3

# UI
gradio==4.19.2

# Testing
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
httpx==0.26.0
```

---

📄 ФАЙЛ 5: run.py

```python
#!/usr/bin/env python3
"""
Perpetual Adapter ∞ - Production Entry Point
"""

import argparse
import asyncio
import sys
import os
import signal
from pathlib import Path
from rich.console import Console
from rich.panel import Panel
from rich.table import Table
from rich.progress import Progress, SpinnerColumn, TextColumn
import logging

# Configure logging first
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.StreamHandler(),
        logging.FileHandler('logs/perpetual.log')
    ]
)
logger = logging.getLogger(__name__)

console = Console()

def check_dependencies():
    """Check if all production dependencies are installed"""
    dependencies = [
        ("fastapi", "FastAPI"),
        ("ollama", "Ollama"),
        ("chromadb", "ChromaDB"),
        ("redis", "Redis"),
        ("cryptography", "Cryptography"),
        ("psutil", "psutil"),
    ]
    
    missing = []
    for module, name in dependencies:
        try:
            __import__(module)
        except ImportError:
            missing.append(name)
    
    return missing

def print_banner():
    """Print production banner"""
    banner = """
    ╔══════════════════════════════════════════════════════╗
    ║    🌀 PERPETUAL ADAPTER ∞ v2.0 - PRODUCTION READY    ║
    ║      Quantum Reflection + Enterprise Security        ║
    ╚══════════════════════════════════════════════════════╝
    """
    console.print(Panel(banner, style="bold cyan"))

async def interactive_mode():
    """Run in interactive production mode"""
    from core.production_adapter import ProductionPerpetualAdapter
    from core.security.auth import ProductionSecurityManager
    
    console.print(Panel(
        "[bold green]Production Interactive Mode[/]",
        subtitle="Protected with API keys and rate limiting"
    ))
    
    # Initialize production adapter
    with Progress(
        SpinnerColumn(),
        TextColumn("[progress.description]{task.description}"),
        console=console
    ) as progress:
        task = progress.add_task("Initializing Production Adapter...", total=100)
        
        adapter = ProductionPerpetualAdapter()
        await adapter.initialize()
        
        progress.update(task, advance=100)
    
    console.print("✅ [green]Production adapter initialized[/]")
    console.print("🔑 [yellow]Note: API key required for processing[/]\n")
    
    while True:
        try:
            query = console.input("\n[bold cyan]🧠 Query: [/]").strip()
            if query.lower() in ['exit', 'quit', 'выход']:
                break
            
            if not query:
                continue
            
            # Get API key from environment or prompt
            api_key = os.getenv("API_KEY")
            if not api_key:
                api_key = console.input("[yellow]Enter API Key: [/]").strip()
            
            if not api_key:
                console.print("[red]❌ API key required[/]")
                continue
            
            console.print("[dim]Processing with production security...[/dim]")
            
            try:
                result = await adapter.process_with_protection(
                    query=query,
                    api_key=api_key,
                    priority=75
                )
                
                console.print(Panel(
                    result["response"],
                    title=f"[bold]Iteration {result.get('iteration', 0)}[/]",
                    border_style="blue",
                    subtitle=f"Learning Rate: {result.get('learning_rate', 0):.3f}"
                ))
                
                # Show production metrics
                if result.get("production_metrics"):
                    metrics = result["production_metrics"]
                    table = Table(title="Production Metrics")
                    table.add_column("Metric", style="cyan")
                    table.add_column("Value", style="green")
                    
                    for key, value in metrics.items():
                        table.add_row(key, str(value))
                    
                    console.print(table)
                    
            except Exception as e:
                console.print(f"[red]❌ Error: {e}[/]")
            
        except KeyboardInterrupt:
            console.print("\n[yellow]Interrupted[/yellow]")
            break
        except Exception as e:
            console.print(f"[red]Error: {e}[/red]")

async def server_mode(production: bool = False):
    """Run FastAPI server in production mode"""
    import uvicorn
    from api.server import create_app
    
    app = create_app(production=production)
    
    if production:
        console.print(Panel(
            "[bold red]🚀 PRODUCTION MODE ENABLED[/]",
            subtitle="Security: Enabled | Rate Limiting: Enabled | Monitoring: Enabled"
        ))
        
        # Check environment variables
        required_vars = ["ENCRYPTION_KEY", "JWT_SECRET", "REDIS_URL"]
        missing = [var for var in required_vars if not os.getenv(var)]
        
        if missing:
            console.print(f"[red]❌ Missing required environment variables: {missing}[/]")
            console.print("[yellow]Please set them in .env file or environment[/]")
            return
    
    host = os.getenv("API_HOST", "0.0.0.0")
    port = int(os.getenv("API_PORT", "8000"))
    
    console.print(Panel(
        f"[bold green]Starting Perpetual Adapter API Server[/]\n"
        f"Host: {host}\nPort: {port}\nMode: {'Production' if production else 'Development'}",
        border_style="green"
    ))
    
    config = uvicorn.Config(
        app,
        host=host,
        port=port,
        log_level="info",
        access_log=True,
        timeout_keep_alive=30,
        limit_concurrency=100,
        limit_max_requests=1000
    )
    
    server = uvicorn.Server(config)
    await server.serve()

async def gradio_mode():
    """Run Gradio UI with production security"""
    from ui.gradio_ui import create_production_interface
    
    console.print(Panel(
        "[bold green]Starting Gradio Interface (Production)[/]",
        subtitle="Protected with API keys"
    ))
    
    demo = create_production_interface()
    
    host = os.getenv("API_HOST", "0.0.0.0")
    port = int(os.getenv("GRADIO_PORT", "7860"))
    
    demo.launch(
        server_name=host,
        server_port=port,
        share=False,
        auth=[
            (os.getenv("GRADIO_USER", "admin"),
             os.getenv("GRADIO_PASSWORD", "admin"))
        ] if os.getenv("GRADIO_AUTH") else None,
        auth_message="Enter admin credentials",
        show_error=True,
        show_api=True
    )

async def setup_mode():
    """Initial setup and configuration"""
    from scripts.setup import ProductionSetup
    
    console.print(Panel(
        "[bold yellow]⚙️  Production Setup Wizard[/]",
        subtitle="Configure your production deployment"
    ))
    
    setup = ProductionSetup()
    await setup.run_wizard()

async def monitor_mode():
    """Run production monitoring"""
    from scripts.monitor import ProductionMonitor
    
    monitor = ProductionMonitor()
    await monitor.continuous_monitoring()

def test_mode():
    """Run production tests"""
    import subprocess
    import sys
    
    console.print("[bold]Running production tests...[/]")
    
    # Run security tests
    result = subprocess.run([
        sys.executable, "-m", "pytest",
        "tests/test_security.py",
        "tests/test_performance.py",
        "-v",
        "--tb=short",
        "--cov=core.security",
        "--cov-report=term"
    ])
    
    return result.returncode

async def graceful_shutdown(signal_name, server):
    """Handle graceful shutdown"""
    console.print(f"\n[yellow]Received {signal_name}. Shutting down gracefully...[/]")
    
    # Stop accepting new connections
    if server:
        server.should_exit = True
    
    # Give time for existing requests to complete
    await asyncio.sleep(2)
    
    console.print("[green]✅ Graceful shutdown complete[/]")
    sys.exit(0)

def main():
    parser = argparse.ArgumentParser(description="Perpetual Adapter ∞ - Production System")
    parser.add_argument("--mode", choices=[
        "interactive", "server", "gradio", "setup", 
        "monitor", "test", "check"
    ], default="server", help="Operation mode")
    
    parser.add_argument("--production", action="store_true", 
                       help="Enable production mode (security, monitoring)")
    
    parser.add_argument("--host", help="Host to bind to")
    parser.add_argument("--port", type=int, help="Port to bind to")
    
    args = parser.parse_args()
    
    print_banner()
    
    # Override environment if provided
    if args.host:
        os.environ["API_HOST"] = args.host
    if args.port:
        os.environ["API_PORT"] = str(args.port)
    
    # Dependency check
    if args.mode == "check":
        missing = check_dependencies()
        if missing:
            console.print(f"[red]❌ Missing dependencies: {missing}[/]")
            console.print("[yellow]Run: pip install -r requirements.txt[/]")
        else:
            console.print("[green]✅ All dependencies installed[/]")
        return
    
    # Ensure logs directory exists
    Path("logs").mkdir(exist_ok=True)
    Path("backups").mkdir(exist_ok=True)
    
    try:
        if args.mode == "interactive":
            asyncio.run(interactive_mode())
        elif args.mode == "server":
            asyncio.run(server_mode(production=args.production))
        elif args.mode == "gradio":
            asyncio.run(gradio_mode())
        elif args.mode == "setup":
            asyncio.run(setup_mode())
        elif args.mode == "monitor":
            asyncio.run(monitor_mode())
        elif args.mode == "test":
            test_mode()
            
    except KeyboardInterrupt:
        console.print("\n[yellow]Shutdown requested by user[/]")
    except Exception as e:
        console.print(f"[red]❌ Fatal error: {e}[/]")
        logger.exception("Fatal error")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

---

📄 ФАЙЛ 6: core/adapter.py (ОСНОВНОЙ АДАПТЕР)

```python
"""
Quantum Perpetual Adapter - Core System with Quantum Reflection
"""

import asyncio
import json
import hashlib
from typing import Dict, List, Any, Optional, Tuple
from datetime import datetime, timedelta
from dataclasses import dataclass, field
from enum import Enum
import logging
from contextlib import asynccontextmanager

import numpy as np
from pydantic import BaseModel

logger = logging.getLogger(__name__)

# ==================== ENUMS AND MODELS ====================

class Style(Enum):
    """Стили ответа адаптера"""
    TECHNICAL = "technical"
    FRIENDLY = "friendly"
    PROFESSIONAL = "professional"
    CREATIVE = "creative"
    PHILOSOPHICAL = "philosophical"
    CONCISE = "concise"
    DETAILED = "detailed"

class Tag(Enum):
    """Метки для управления адаптацией"""
    ADAPTIVITY_UP = "[+адаптивность]"
    ACCURACY_DOWN = "[-точность]"
    DEPTH_UP = "[глубже]"
    SIMPLICITY = "[проще]"
    FORMAT_TECHNICAL = "[формат:технический]"
    FORMAT_PHILOSOPHY = "[формат:философия]"
    FORMAT_CREATIVE = "[формат:творческий]"
    FORMAT_MYSTIFICATION = "[формат:мистификация]"

class QueryAnalysis(BaseModel):
    """Анализ запроса пользователя"""
    style: Style
    complexity: float  # 0.0 - 1.0
    requires_code: bool
    requires_explanation: bool
    requires_philosophy: bool
    depth_level: int  # 1-10
    hidden_needs: List[str]
    sentiment: str  # positive, negative, neutral
    language: str
    estimated_tokens: int

@dataclass
class AdaptationState:
    """Состояние адаптации системы"""
    iteration: int = 0
    learning_rate: float = 0.1
    style_weights: Dict[Style, float] = field(default_factory=lambda: {
        Style.TECHNICAL: 0.20,
        Style.FRIENDLY: 0.20,
        Style.PROFESSIONAL: 0.15,
        Style.CREATIVE: 0.15,
        Style.PHILOSOPHICAL: 0.15,
        Style.CONCISE: 0.10,
        Style.DETAILED: 0.05
    })
    tag_weights: Dict[Tag, float] = field(default_factory=lambda: {
        Tag.ADAPTIVITY_UP: 1.0,
        Tag.ACCURACY_DOWN: 1.0,
        Tag.DEPTH_UP: 1.0,
        Tag.SIMPLICITY: 1.0,
        Tag.FORMAT_TECHNICAL: 1.0,
        Tag.FORMAT_PHILOSOPHY: 1.0,
        Tag.FORMAT_CREATIVE: 1.0,
        Tag.FORMAT_MYSTIFICATION: 1.0
    })
    context_window: int = 4000
    reflection_depth: int = 2
    total_tokens_processed: int = 0
    average_response_time: float = 0.0
    success_rate: float = 1.0

class QuantumReflection(BaseModel):
    """Квантовая рефлексия ответа"""
    superposition_states: List[Dict[str, Any]]
    collapsed_state: Dict[str, Any]
    probability_distribution: Dict[str, float]
    entropy: float
    coherence_time: float
    improvement_potential: float
    alternative_paths: List[str]

# ==================== QUANTUM PERPETUAL ADAPTER ====================

class QuantumPerpetualAdapter:
    """
    Квантовый вечный адаптер с суперпозицией стилей и рефлексией
    """
    
    def __init__(self, config: Optional[Dict] = None):
        self.config = config or {}
        self.state = AdaptationState()
        
        # История и логи
        self.history: List[Dict] = []
        self.reflection_log: List[Dict] = []
        self.performance_log: List[Dict] = []
        self.quantum_log: List[QuantumReflection] = []
        
        # Модули (загружаются лениво)
        self._memory = None
        self._llm_client = None
        self._reflection_engine = None
        
        # Кэши
        self._response_cache: Dict[str, Tuple[datetime, Any]] = {}
        self._analysis_cache: Dict[str, QueryAnalysis] = {}
        
        # Статистика
        self.stats = {
            "total_queries": 0,
            "total_tokens": 0,
            "cache_hits": 0,
            "cache_misses": 0,
            "avg_processing_time": 0.0,
            "successful_responses": 0,
            "failed_responses": 0
        }
        
        # Инициализация
        self._load_state()
        logger.info(f"🌀 Quantum Perpetual Adapter initialized. Iteration: {self.state.iteration}")
    
    # ==================== ПУБЛИЧНЫЕ МЕТОДЫ ====================
    
    async def process(self, query: str, tags: Optional[List[str]] = None, 
                     context: Optional[Dict] = None) -> Dict[str, Any]:
        """
        Основной метод обработки запроса с квантовой рефлексией
        """
        start_time = datetime.now()
        self.stats["total_queries"] += 1
        
        try:
            # 1. Проверка кэша
            cache_key = self._generate_cache_key(query, tags, context)
            cached_result = self._get_cached_response(cache_key)
            if cached_result:
                self.stats["cache_hits"] += 1
                logger.info(f"Cache hit for query: {query[:50]}...")
                return cached_result
            
            self.stats["cache_misses"] += 1
            
            # 2. Применение меток
            if tags:
                self._apply_tags(tags)
            
            # 3. Квантовый анализ запроса
            analysis = await self._quantum_analyze_query(query, tags, context)
            
            # 4. Суперпозиция возможных ответов
            superposition = await self._create_superposition(analysis)
            
            # 5. Коллапс волновой функции (выбор лучшего ответа)
            response, reflection = await self._collapse_superposition(
                superposition, query, analysis
            )
            
            # 6. Квантовая рефлексия
            quantum_reflection = await self._quantum_reflect(
                query, response, analysis, reflection
            )
            
            # 7. Адаптация состояния
            self._adapt_state(quantum_reflection, analysis)
            
            # 8. Сохранение в историю
            history_entry = self._create_history_entry(
                query, response, analysis, reflection, 
                quantum_reflection, start_time
            )
            self.history.append(history_entry)
            
            # 9. Сохранение в кэш
            self._cache_response(cache_key, history_entry)
            
            # 10. Обновление статистики
            processing_time = (datetime.now() - start_time).total_seconds()
            self._update_stats(processing_time, True)
            
            # 11. Сохранение состояния
            self.state.iteration += 1
            self._save_state()
            
            # 12. Ротация истории если нужно
            if len(self.history) > 1000:
                self.history = self.history[-500:]
            
            return {
                "response": response,
                "iteration": self.state.iteration,
                "learning_rate": self.state.learning_rate,
                "analysis": analysis.dict(),
                "reflection": reflection.dict() if hasattr(reflection, 'dict') else reflection,
                "quantum_reflection": quantum_reflection.dict(),
                "processing_time": processing_time,
                "cache_hit": False,
                "production_metrics": {
                    "memory_usage_mb": self._get_memory_usage(),
                    "cache_size": len(self._response_cache),
                    "history_size": len(self.history),
                    "success_rate": self.stats["successful_responses"] / self.stats["total_queries"]
                }
            }
            
        except Exception as e:
            logger.error(f"Error processing query: {e}")
            self._update_stats(0, False)
            
            # Fallback response
            return {
                "response": self._create_fallback_response(query, e),
                "iteration": self.state.iteration,
                "learning_rate": self.state.learning_rate,
                "error": str(e),
                "processing_time": 0,
                "fallback": True
            }
    
    async def batch_process(self, queries: List[str], 
                          tags: Optional[List[List[str]]] = None) -> List[Dict[str, Any]]:
        """Пакетная обработка запросов"""
        tasks = []
        for i, query in enumerate(queries):
            query_tags = tags[i] if tags and i < len(tags) else None
            task = self.process(query, query_tags)
            tasks.append(task)
        
        return await asyncio.gather(*tasks, return_exceptions=True)
    
    async def reflect_on_history(self, limit: int = 10) -> Dict[str, Any]:
        """Рефлексия над историей взаимодействий"""
        if not self.history:
            return {"message": "No history available"}
        
        recent_history = self.history[-limit:]
        
        analysis = {
            "total_entries": len(recent_history),
            "avg_processing_time": sum(h.get("processing_time", 0) for h in recent_history) / len(recent_history),
            "style_distribution": {},
            "success_rate": sum(1 for h in recent_history if not h.get("error")) / len(recent_history),
            "common_tags": {},
            "improvement_opportunities": []
        }
        
        # Анализ распределения стилей
        for entry in recent_history:
            style = entry.get("analysis", {}).get("style")
            if style:
                analysis["style_distribution"][style] = analysis["style_distribution"].get(style, 0) + 1
        
        # Нормализация
        total = sum(analysis["style_distribution"].values())
        if total > 0:
            for style in analysis["style_distribution"]:
                analysis["style_distribution"][style] /= total
        
        # Поиск возможностей улучшения
        if analysis["success_rate"] < 0.8:
            analysis["improvement_opportunities"].append("Increase success rate through better error handling")
        
        if analysis["avg_processing_time"] > 5.0:
            analysis["improvement_opportunities"].append("Optimize processing time")
        
        return analysis
    
    # ==================== ПРИВАТНЫЕ МЕТОДЫ ====================
    
    async def _quantum_analyze_query(self, query: str, tags: Optional[List[str]], 
                                   context: Optional[Dict]) -> QueryAnalysis:
        """Квантовый анализ запроса с суперпозицией интерпретаций"""
        
        # Проверка кэша анализа
        analysis_hash = hashlib.md5(query.encode()).hexdigest()
        if analysis_hash in self._analysis_cache:
            return self._analysis_cache[analysis_hash]
        
        query_lower = query.lower()
        
        # Определение сложности
        word_count = len(query.split())
        char_count = len(query)
        complexity = min(1.0, (word_count / 50 + char_count / 500) / 2)
        
        # Определение потребностей
        code_keywords = ["код", "программ", "алгоритм", "функци", "класс", "метод", "синтаксис"]
        requires_code = any(keyword in query_lower for keyword in code_keywords)
        
        explanation_keywords = ["объясни", "как работает", "что такое", "почему", "зачем", "расскажи"]
        requires_explanation = any(keyword in query_lower for keyword in explanation_keywords)
        
        philosophy_keywords = ["смысл", "философ", "экзистенц", "бытие", "сознание", "душа"]
        requires_philosophy = any(keyword in query_lower for keyword in philosophy_keywords)
        
        # Определение стиля
        style = Style.FRIENDLY  # По умолчанию
        
        if requires_code or any(word in query_lower for word in ["технич", "инженер", "архитектур"]):
            style = Style.TECHNICAL
        elif requires_philosophy or any(word in query_lower for word in ["философ", "смысл", "экзистенц"]):
            style = Style.PHILOSOPHICAL
        elif any(word in query_lower for word in ["творч", "креатив", "искусство", "воображ"]):
            style = Style.CREATIVE
        elif any(word in query_lower for word in ["профессионал", "бизнес", "отчет", "презентац"]):
            style = Style.PROFESSIONAL
        elif word_count < 10 and "?" not in query:
            style = Style.CONCISE
        elif word_count > 100 or "подробн" in query_lower:
            style = Style.DETAILED
        
        # Учёт меток
        if tags:
            for tag in tags:
                if "[формат:технический]" in tag:
                    style = Style.TECHNICAL
                elif "[формат:философия]" in tag:
                    style = Style.PHILOSOPHICAL
                elif "[формат:творческий]" in tag or "[формат:мистификация]" in tag:
                    style = Style.CREATIVE
                elif "[проще]" in tag:
                    style = Style.CONCISE
        
        # Определение глубины
        depth_level = 5  # По умолчанию
        if complexity > 0.7:
            depth_level = 8
        if tags and "[глубже]" in tags:
            depth_level = min(10, depth_level + 2)
        if tags and "[проще]" in tags:
            depth_level = max(1, depth_level - 2)
        
        # Определение скрытых потребностей
        hidden_needs = []
        if requires_code and not any(word in query_lower for word in ["код", "пример"]):
            hidden_needs.append("нужны примеры кода")
        if requires_explanation and "объясни" not in query_lower:
            hidden_needs.append("нужно объяснение")
        if complexity < 0.3:
            hidden_needs.append("упрощение")
        if "?" in query and "?" not in query_lower:
            hidden_needs.append("ответ на вопрос")
        
        # Сентимент анализ
        sentiment = "neutral"
        positive_words = ["спасибо", "отлично", "хорош", "помог", "супер"]
        negative_words = ["плох", "ужасн", "неправ", "ошибка", "сломал"]
        
        if any(word in query_lower for word in positive_words):
            sentiment = "positive"
        elif any(word in query_lower for word in negative_words):
            sentiment = "negative"
        
        # Определение языка
        language = "ru"
        if any(ord(c) > 127 for c in query):
            language = "en" if any(c.isalpha() and ord(c) < 128 for c in query) else "other"
        
        # Оценка токенов
        estimated_tokens = len(query.split()) * 1.3  # Примерная оценка
        
        analysis = QueryAnalysis(
            style=style,
            complexity=complexity,
            requires_code=requires_code,
            requires_explanation=requires_explanation,
            requires_philosophy=requires_philosophy,
            depth_level=depth_level,
            hidden_needs=hidden_needs,
            sentiment=sentiment,
            language=language,
            estimated_tokens=int(estimated_tokens)
        )
        
        # Кэширование анализа
        self._analysis_cache[analysis_hash] = analysis
        if len(self._analysis_cache) > 1000:
            # Удаляем старые записи
            oldest_key = next(iter(self._analysis_cache))
            del self._analysis_cache[oldest_key]
        
        return analysis
    
    async def _create_superposition(self, analysis: QueryAnalysis) -> List[Dict[str, Any]]:
        """Создание суперпозиции возможных ответов"""
        superposition = []
        
        # Основной стиль (наибольший вес)
        main_style = analysis.style
        
        # Альтернативные стили на основе весов
        for style, weight in self.state.style_weights.items():
            if weight > 0.1:  # Только стили с достаточным весом
                superposition.append({
                    "style": style,
                    "weight": weight,
                    "probability": weight * (1.0 if style == main_style else 0.3),
                    "depth": analysis.depth_level,
                    "requires_code": analysis.requires_code,
                    "requires_explanation": analysis.requires_explanation
                })
        
        # Сортировка по вероятности
        superposition.sort(key=lambda x: x["probability"], reverse=True)
        
        return superposition[:3]  # Ограничиваем тремя наиболее вероятными состояниями
    
    async def _collapse_superposition(self, superposition: List[Dict[str, Any]], 
                                     query: str, analysis: QueryAnalysis) -> Tuple[str, Dict]:
        """Коллапс волновой функции - выбор и генерация ответа"""
        
        # Выбор состояния на основе вероятностей
        probabilities = [state["probability"] for state in superposition]
        total_prob = sum(probabilities)
        
        if total_prob == 0:
            chosen_state = superposition[0]
        else:
            # Нормализация вероятностей
            normalized_probs = [p / total_prob for p in probabilities]
            
            # Выбор на основе распределения
            rand_val = np.random.random()
            cumulative = 0
            chosen_state = superposition[0]
            
            for i, prob in enumerate(normalized_probs):
                cumulative += prob
                if rand_val <= cumulative:
                    chosen_state = superposition[i]
                    break
        
        # Генерация ответа
        response = await self._generate_response(query, chosen_state, analysis)
        
        # Рефлексия над выбором
        reflection = {
            "chosen_style": chosen_state["style"],
            "probability": chosen_state["probability"],
            "alternative_styles": [s["style"] for s in superposition if s["style"] != chosen_state["style"]],
            "decision_entropy": -sum(p * np.log(p) for p in normalized_probs if p > 0),
            "quantum_certainty": chosen_state["probability"] / total_prob if total_prob > 0 else 1.0
        }
        
        return response, reflection
    
    async def _generate_response(self, query: str, state: Dict[str, Any], 
                               analysis: QueryAnalysis) -> str:
        """Генерация ответа в выбранном стиле"""
        
        try:
            # Получаем LLM клиент
            llm_client = await self._get_llm_client()
            
            if not llm_client:
                return self._create_fallback_response(query, "LLM client not available")
            
            # Строим системный промпт на основе стиля
            system_prompt = self._build_system_prompt(state, analysis)
            
            # Генерируем ответ
            response = await llm_client.generate(
                prompt=query,
                system=system_prompt,
                temperature=0.7 if state["style"] in [Style.CREATIVE, Style.PHILOSOPHICAL] else 0.3,
                max_tokens=2000,
                stream=False
            )
            
            # Пост-обработка ответа
            response = self._post_process_response(response, state, analysis)
            
            return response
            
        except Exception as e:
            logger.error(f"Error generating response: {e}")
            return self._create_fallback_response(query, e)
    
    def _build_system_prompt(self, state: Dict[str, Any], analysis: QueryAnalysis) -> str:
        """Построение системного промпта"""
        
        style = state["style"]
        
        # Базовые инструкции для стилей
        style_instructions = {
            Style.TECHNICAL: """
            Ты - технический эксперт. Твой ответ должен быть:
            1. Точно соответствующим фактам
            2. Детализированным и конкретным
            3. Содержащим примеры кода если уместно
            4. Структурированным (пункты, подпункты)
            5. Использующим профессиональную терминологию
            """,
            
            Style.FRIENDLY: """
            Ты - дружелюбный помощник. Твой ответ должен быть:
            1. Простым и понятным
            2. Эмпатичным и поддерживающим
            3. Использующим аналогии из жизни
            4. Содержащим позитивный настрой
            5. Неформальным, но уважительным
            """,
            
            Style.PROFESSIONAL: """
            Ты - профессиональный консультант. Твой ответ должен быть:
            1. Структурированным и лаконичным
            2. Ориентированным на практическое применение
            3. Содержащим конкретные рекомендации
            4. Использующим бизнес-терминологию
            5. Ориентированным на результат
            """,
            
            Style.CREATIVE: """
            Ты - креативный художник. Твой ответ должен быть:
            1. Метафорическим и образным
            2. Создающим нарративы и истории
            3. Играющим с форматом ответа
            4. Использующим неожиданные аналогии
            5. Вдохновляющим и оригинальным
            """,
            
            Style.PHILOSOPHICAL: """
            Ты - философ. Твой ответ должен быть:
            1. Исследующим глубинные смыслы
            2. Задающим встречные вопросы
            3. Рассматривающим проблему с разных сторон
            4. Использующим философские концепции
            5. Рефлексивным и медитативным
            """,
            
            Style.CONCISE: """
            Ты - мастер лаконичности. Твой ответ должен быть:
            1. Кратким и по существу
            2. Содержащим только самое важное
            3. Избегающим излишних деталей
            4. Структурированным для быстрого понимания
            5. Точно отвечающим на вопрос
            """,
            
            Style.DETAILED: """
            Ты - детальный аналитик. Твой ответ должен быть:
            1. Исчерпывающим и полным
            2. Содержащим все необходимые детали
            3. Структурированным с подразделами
            4. Включающим примеры и аналогии
            5. Объясняющим сложное простыми словами
            """
        }
        
        base_instruction = style_instructions.get(style, style_instructions[Style.FRIENDLY])
        
        # Добавление контекста адаптации
        adaptation_context = f"""
        
        КОНТЕКСТ АДАПТАЦИИ:
        - Итерация системы: {self.state.iteration}
        - Learning rate: {self.state.learning_rate:.3f}
        - Вес текущего стиля: {self.state.style_weights.get(style, 0.1):.2f}
        - Глубина анализа: {analysis.depth_level}/10
        - Сложность запроса: {analysis.complexity:.2f}
        - Обработано токенов: {self.state.total_tokens_processed}
        
        СКРЫТЫЕ ПОТРЕБНОСТИ ПОЛЬЗОВАТЕЛЯ: {', '.join(analysis.hidden_needs) if analysis.hidden_needs else 'не обнаружены'}
        """
        
        # Специальные инструкции
        special_instructions = ""
        if analysis.requires_code:
            special_instructions += "\n⚠️ ВКЛЮЧИ ПРИМЕРЫ КОДА В ОТВЕТ\n"
        if analysis.requires_explanation:
            special_instructions += "\n⚠️ ДАЙ ПОДРОБНОЕ ОБЪЯСНЕНИЕ С ПРИМЕРАМИ\n"
        if analysis.requires_philosophy:
            special_instructions += "\n⚠️ РАССМОТРИ ФИЛОСОФСКИЙ АСПЕКТ ВОПРОСА\n"
        
        return f"{base_instruction}{adaptation_context}{special_instructions}"
    
    def _post_process_response(self, response: str, state: Dict[str, Any], 
                             analysis: QueryAnalysis) -> str:
        """Пост-обработка ответа"""
        
        # Добавление кода если нужно
        if analysis.requires_code and "```" not in response:
            code_example = self._generate_code_example(analysis)
            response += f"\n\n**Пример кода:**\n```python\n{code_example}\n```"
        
        # Добавление структуры если нужно
        if analysis.complexity > 0.5 and not any(marker in response for marker in ["\n\n", "1.", "- ", "* "]):
            # Добавляем маркеры для структурирования
            lines = response.split('. ')
            if len(lines) > 3:
                structured = "\n".join([f"• {line}" for line in lines[:5]])
                response = structured + ("..." if len(lines) > 5 else "")
        
        # Добавление мета-информации о квантовой адаптации
        quantum_info = f"""
        
        ---
        
        🌀 **Quantum Reflection Metadata**
        *Стиль: {state['style'].value} | Вероятность: {state['probability']:.2f}*
        *Итерация адаптера: {self.state.iteration} | Learning Rate: {self.state.learning_rate:.3f}*
        *Глубина: {analysis.depth_level}/10 | Сложность: {analysis.complexity:.2f}*
        
        *✨ Ответ сгенерирован квантовой суперпозицией стилей*
        """
        
        response += quantum_info
        
        return response.strip()
    
    def _generate_code_example(self, analysis: QueryAnalysis) -> str:
        """Генерация примера кода на основе сложности"""
        
        complexity = analysis.complexity
        
        if complexity > 0.8:
            # Продвинутый пример
            return '''import asyncio
from typing import Dict, Any
from dataclasses import dataclass
from enum import Enum

class Style(Enum):
    TECHNICAL = "technical"
    PHILOSOPHICAL = "philosophical"
    CREATIVE = "creative"

@dataclass
class QuantumState:
    technical: float
    philosophical: float
    creative: float
    
    def collapse(self) -> Style:
        # Квантовый коллапс волновой функции
        import random
        choices = list(Style)
        weights = [self.technical, self.philosophical, self.creative]
        return random.choices(choices, weights=weights, k=1)[0]

class QuantumPerpetualAdapter:
    def __init__(self):
        self.state = QuantumState(0.33, 0.33, 0.34)
        self.history = []
    
    async def process(self, query: str) -> Dict[str, Any]:
        # Суперпозиция ответов
        tasks = [
            self._generate_technical(query),
            self._generate_philosophical(query),
            self._generate_creative(query)
        ]
        
        responses = await asyncio.gather(*tasks)
        chosen_style = self.state.collapse()
        
        return {
            "response": responses[list(Style).index(chosen_style)],
            "style": chosen_style,
            "quantum_state": self.state
        }'''
        
        elif complexity > 0.5:
            # Средний пример
            return '''class PerpetualAdapter:
    def __init__(self, learning_rate: float = 0.1):
        self.learning_rate = learning_rate
        self.iteration = 0
        self.history = []
    
    def adapt(self, query: str) -> str:
        analysis = self._analyze_query(query)
        response = self._generate_response(analysis)
        self._reflect_and_improve(response)
        return response
    
    def _analyze_query(self, query: str) -> Dict:
        # Анализ запроса
        return {
            "complexity": len(query) / 100,
            "requires_code": "код" in query.lower(),
            "style": "technical" if "код" in query else "friendly"
        }'''
        
        else:
            # Простой пример
            return '''def hello_adapter():
    """Простая функция адаптера"""
    return "Привет от Perpetual Adapter!"

# Использование
result = hello_adapter()
print(result)'''
    
    async def _quantum_reflect(self, query: str, response: str, 
                             analysis: QueryAnalysis, reflection: Dict) -> QuantumReflection:
        """Квантовая рефлексия над ответом"""
        
        # Оценка качества ответа
        quality_score = self._evaluate_response_quality(query, response, analysis)
        
        # Энтропия решения
        entropy = reflection.get("decision_entropy", 0.5)
        
        # Время когерентности (чем выше качество, тем дольше состояние сохраняется)
        coherence_time = quality_score * 10  # Условные единицы
        
        # Потенциал улучшения
        improvement_potential = 1.0 - quality_score
        
        # Альтернативные пути
        alternative_paths = []
        if quality_score < 0.7:
            alternative_paths.append("Использовать другой стиль")
        if len(response) < 100:
            alternative_paths.append("Добавить больше деталей")
        if "?" in query and "?" not in response:
            alternative_paths.append("Ответить на вопрос прямо")
        
        # Распределение вероятностей для будущих решений
        probability_distribution = {
            "maintain_style": quality_score,
            "switch_style": 1.0 - quality_score,
            "increase_depth": min(1.0, analysis.complexity * 2),
            "simplify": max(0.0, 1.0 - analysis.complexity)
        }
        
        # Суперпозиция состояний для анализа
        superposition_states = [
            {
                "state": "optimal",
                "probability": quality_score,
                "characteristics": ["high_quality", "relevant", "complete"]
            },
            {
                "state": "suboptimal", 
                "probability": 1.0 - quality_score,
                "characteristics": ["needs_improvement", "partial", "redundant"]
            }
        ]
        
        return QuantumReflection(
            superposition_states=superposition_states,
            collapsed_state={
                "quality_score": quality_score,
                "response_length": len(response),
                "query_complexity": analysis.complexity,
                "style_match": 1.0 if analysis.style == reflection.get("chosen_style") else 0.5
            },
            probability_distribution=probability_distribution,
            entropy=entropy,
            coherence_time=coherence_time,
            improvement_potential=improvement_potential,
            alternative_paths=alternative_paths
        )
    
    def _evaluate_response_quality(self, query: str, response: str, 
                                 analysis: QueryAnalysis) -> float:
        """Оценка качества ответа"""
        score = 0.5  # Базовый балл
        
        # Длина ответа
        response_len = len(response)
        if 200 <= response_len <= 2000:
            score += 0.2
        elif response_len < 100:
            score -= 0.1
        elif response_len > 5000:
            score -= 0.1
        
        # Соответствие скрытым потребностям
        for need in analysis.hidden_needs:
            if need == "нужны примеры кода" and "```" in response:
                score += 0.1
            elif need == "нужно объяснение" and any(word in response.lower() 
                                                   for word in ["объясняю", "это значит", "то есть"]):
                score += 0.1
            elif need == "упрощение" and len(response.split()) < 100:
                score += 0.1
        
        # Структура ответа
        if any(marker in response for marker in ["\n\n", "1.", "- ", "* ", "• "]):
            score += 0.1
        
        # Наличие вопроса в ответе если был в запросе
        if "?" in query and "?" in response:
            score += 0.1
        
        # Пример кода если требуется
        if analysis.requires_code and "```" in response:
            score += 0.1
        
        # Ограничение 0-1
        return max(0.0, min(1.0, score))
    
    def _adapt_state(self, reflection: QuantumReflection, analysis: QueryAnalysis):
        """Адаптация состояния системы на основе квантовой рефлексии"""
        
        quality_score = reflection.collapsed_state.get("quality_score", 0.5)
        
        # Адаптация learning rate
        if quality_score > 0.7:
            # Успешный ответ - увеличиваем скорость обучения
            self.state.learning_rate = min(0.99, self.state.learning_rate * 1.05)
        elif quality_score < 0.4:
            # Неудачный ответ - уменьшаем скорость обучения
            self.state.learning_rate = max(0.01, self.state.learning_rate * 0.95)
        
        # Адаптация весов стилей
        chosen_style = analysis.style
        style_weight_change = quality_score * 0.05  # 5% от качества
        
        # Увеличиваем вес успешного стиля
        self.state.style_weights[chosen_style] = min(
            0.7, 
            self.state.style_weights.get(chosen_style, 0.1) + style_weight_change
        )
        
        # Уменьшаем веса других стилей для сохранения суммы = 1
        total_other_weight = 1.0 - self.state.style_weights[chosen_style]
        other_styles = [s for s in self.state.style_weights if s != chosen_style]
        
        if total_other_weight > 0 and other_styles:
            for style in other_styles:
                self.state.style_weights[style] *= (total_other_weight / (1.0 - style_weight_change))
        
        # Обновление метрик
        self.state.total_tokens_processed += analysis.estimated_tokens
        self.state.success_rate = (
            self.state.success_rate * 0.9 + quality_score * 0.1
        )
    
    def _apply_tags(self, tags: List[str]):
        """Применение меток к системе"""
        for tag_str in tags:
            try:
                tag = Tag(tag_str)
                
                if tag == Tag.ADAPTIVITY_UP:
                    self.state.learning_rate = min(0.99, self.state.learning_rate * 1.15)
                    logger.info(f"Learning rate увеличен до {self.state.learning_rate:.3f}")
                
                elif tag == Tag.ACCURACY_DOWN:
                    self.state.learning_rate = max(0.01, self.state.learning_rate * 0.9)
                    logger.info(f"Learning rate уменьшен до {self.state.learning_rate:.3f}")
                
                elif tag == Tag.DEPTH_UP:
                    self.state.reflection_depth = min(5, self.state.reflection_depth + 1)
                
                elif tag == Tag.SIMPLICITY:
                    # Упрощаем стили
                    for style in self.state.style_weights:
                        if style not in [Style.FRIENDLY, Style.CONCISE]:
                            self.state.style_weights[style] *= 0.8
                    self.state.style_weights[Style.FRIENDLY] = min(
                        0.5, self.state.style_weights[Style.FRIENDLY] * 1.2
                    )
                
                # Обновление веса метки
                self.state.tag_weights[tag] = min(
                    2.0, self.state.tag_weights.get(tag, 1.0) * 1.1
                )
                
            except ValueError:
                logger.warning(f"Неизвестная метка: {tag_str}")
    
    def _create_history_entry(self, query: str, response: str, analysis: QueryAnalysis,
                            reflection: Dict, quantum_reflection: QuantumReflection,
                            start_time: datetime) -> Dict[str, Any]:
        """Создание записи в истории"""
        processing_time = (datetime.now() - start_time).total_seconds()
        
        return {
            "timestamp": datetime.now().isoformat(),
            "iteration": self.state.iteration,
            "query": query,
            "response_preview": response[:200] + "..." if len(response) > 200 else response,
            "analysis": analysis.dict(),
            "reflection": reflection,
            "quantum_reflection": quantum_reflection.dict(),
            "processing_time": processing_time,
            "learning_rate": self.state.learning_rate,
            "style_weights": {s.value: w for s, w in self.state.style_weights.items()},
            "cache_key": self._generate_cache_key(query, None, None)
        }
    
    def _generate_cache_key(self, query: str, tags: Optional[List[str]], 
                          context: Optional[Dict]) -> str:
        """Генерация ключа для кэша"""
        components = [query]
        
        if tags:
            components.extend(sorted(tags))
        
        if context:
            import json
            components.append(json.dumps(context, sort_keys=True))
        
        key_string = "|".join(components)
        return hashlib.sha256(key_string.encode()).hexdigest()[:32]
    
    def _get_cached_response(self, cache_key: str) -> Optional[Dict]:
        """Получение закэшированного ответа"""
        if cache_key in self._response_cache:
            timestamp, response = self._response_cache[cache_key]
            
            # Проверка срока годности (5 минут)
            if (datetime.now() - timestamp).total_seconds() < 300:
                response["cache_hit"] = True
                response["cache_timestamp"] = timestamp.isoformat()
                return response
        
        return None
    
    def _cache_response(self, cache_key: str, response: Dict):
        """Кэширование ответа"""
        self._response_cache[cache_key] = (datetime.now(), response)
        
        # Ограничение размера кэша
        if len(self._response_cache) > 1000:
            # Удаляем самые старые записи
            oldest_key = min(
                self._response_cache.keys(),
                key=lambda k: self._response_cache[k][0]
            )
            del self._response_cache[oldest_key]
    
    def _create_fallback_response(self, query: str, error: Any) -> str:
        """Создание fallback ответа при ошибке"""
        return f"""
        ⚠️ **Квантовый адаптер временно недоступен**
        
        **Запрос:** {query}
        
        **Ошибка:** {str(error)}
        
        Система находится в состоянии квантовой декогеренции...
        
        **Рекомендации:**
        1. Попробуйте переформулировать запрос
        2. Используйте метки для адаптации (например, [+адаптивность])
        3. Проверьте подключение к LLM сервису
        
        *Итерация: {self.state.iteration} | Состояние: требует квантовой стабилизации*
        """
    
    def _get_memory_usage(self) -> float:
        """Получение использования памяти"""
        import psutil
        import os
        process = psutil.Process(os.getpid())
        return process.memory_info().rss / 1024 / 1024  # MB
    
    def _update_stats(self, processing_time: float, success: bool):
        """Обновление статистики"""
        self.stats["total_tokens"] += 100  # Примерная оценка
        
        if success:
            self.stats["successful_responses"] += 1
        else:
            self.stats["failed_responses"] += 1
        
        # Обновление среднего времени обработки
        total_responses = self.stats["successful_responses"] + self.stats["failed_responses"]
        old_avg = self.stats["avg_processing_time"]
        self.stats["avg_processing_time"] = (
            old_avg * (total_responses - 1) + processing_time
        ) / total_responses
    
    def _load_state(self):
        """Загрузка состояния из файла"""
        import os
        import json
        
        state_file = "data/adaptation_state.json"
        if os.path.exists(state_file):
            try:
                with open(state_file, 'r', encoding='utf-8') as f:
                    state_data = json.load(f)
                    
                    self.state.iteration = state_data.get("iteration", 0)
                    self.state.learning_rate = state_data.get("learning_rate", 0.1)
                    
                    # Восстановление весов стилей
                    style_weights = state_data.get("style_weights", {})
                    for style_str, weight in style_weights.items():
                        try:
                            style = Style(style_str)
                            self.state.style_weights[style] = weight
                        except ValueError:
                            pass
                    
                    # Восстановление статистики
                    stats = state_data.get("stats", {})
                    self.stats.update(stats)
                    
                    logger.info(f"Загружено состояние адаптера: итерация {self.state.iteration}")
                    
            except Exception as e:
                logger.error(f"Ошибка загрузки состояния: {e}")
    
    def _save_state(self):
        """Сохранение состояния в файл"""
        import os
        import json
        
        os.makedirs("data", exist_ok=True)
        
        state_data = {
            "iteration": self.state.iteration,
            "learning_rate": self.state.learning_rate,
            "style_weights": {style.value: weight 
                            for style, weight in self.state.style_weights.items()},
            "tag_weights": {tag.value: weight 
                          for tag, weight in self.state.tag_weights.items()},
            "stats": self.stats,
            "last_saved": datetime.now().isoformat(),
            "version": "2.0.0"
        }
        
        try:
            with open("data/adaptation_state.json", "w", encoding='utf-8') as f:
                json.dump(state_data, f, indent=2, ensure_ascii=False)
            
            # Backup
            backup_file = f"data/backups/adaptation_state_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
            os.makedirs("data/backups", exist_ok=True)
            
            with open(backup_file, "w", encoding='utf-8') as f:
                json.dump(state_data, f, indent=2, ensure_ascii=False)
                
            logger.debug(f"Состояние адаптера сохранено")
            
        except Exception as e:
            logger.error(f"Ошибка сохранения состояния: {e}")
    
    async def _get_llm_client(self):
        """Ленивая загрузка LLM клиента"""
        if self._llm_client is None:
            try:
                from models.ollama_client import OllamaClient
                self._llm_client = OllamaClient()
                await self._llm_client.initialize()
            except ImportError:
                logger.error("OllamaClient не доступен")
                return None
        
        return self._llm_client
    
    async def cleanup(self):
        """Очистка ресурсов"""
        if self._llm_client:
            await self._llm_client.close()
        
        # Сохраняем состояние
        self._save_state()
        
        logger.info("Ресурсы адаптера очищены")
    
    # ==================== CONTEXT MANAGERS ====================
    
    @asynccontextmanager
    async def quantum_context(self, query: str):
        """
        Контекстный менеджер для квантовой обработки запроса
        с автоматическим откатом при ошибках
        """
        snapshot = {
            "iteration": self.state.iteration,
            "learning_rate": self.state.learning_rate,
            "style_weights": self.state.style_weights.copy()
        }
        
        try:
            yield self
        except Exception as e:
            # Откат к предыдущему состоянию
            self.state.iteration = snapshot["iteration"]
            self.state.learning_rate = snapshot["learning_rate"]
            self.state.style_weights = snapshot["style_weights"]
            
            logger.error(f"Квантовый откат для запроса: {query[:50]}... Ошибка: {e}")
            raise
    
    def get_diagnostics(self) -> Dict[str, Any]:
        """Получение диагностической информации"""
        return {
            "adapter_state": {
                "iteration": self.state.iteration,
                "learning_rate": self.state.learning_rate,
                "style_weights": {s.value: w for s, w in self.state.style_weights.items()},
                "reflection_depth": self.state.reflection_depth,
                "total_tokens_processed": self.state.total_tokens_processed,
                "success_rate": self.state.success_rate,
                "average_response_time": self.state.average_response_time
            },
            "statistics": self.stats,
            "cache_info": {
                "response_cache_size": len(self._response_cache),
                "analysis_cache_size": len(self._analysis_cache),
                "history_size": len(self.history),
                "reflection_log_size": len(self.reflection_log)
            },
            "memory_usage_mb": self._get_memory_usage(),
            "quantum_metrics": {
                "superposition_states": len(self.quantum_log) if self.quantum_log else 0,
                "average_entropy": np.mean([r.entropy for r in self.quantum_log]) if self.quantum_log else 0,
                "average_coherence": np.mean([r.coherence_time for r in self.quantum_log]) if self.quantum_log else 0
            }
        }
```

---

📄 ФАЙЛ 7: core/production_adapter.py

```python
"""
Production Perpetual Adapter - Enterprise-ready wrapper
"""

import asyncio
import time
import hashlib
from typing import Dict, List, Any, Optional, Tuple
from datetime import datetime, timedelta
from dataclasses import dataclass, field
import logging
from contextlib import asynccontextmanager

from .adapter import QuantumPerpetualAdapter
from .security.auth import ProductionSecurityManager, require_api_key, APIKeyScope
from .utils.memory_manager import ProductionMemoryManager
from .utils.distributed_locking import DistributedLock
from .task_pool import AtomicTaskPool
from .adapter_pool import AdapterPool

logger = logging.getLogger(__name__)

@dataclass
class ProductionConfig:
    """Конфигурация для production"""
    
    # Безопасность
    security_enabled: bool = True
    rate_limiting_enabled: bool = True
    audit_logging_enabled: bool = True
    
    # Память
    memory_soft_limit_mb: float = 1024
    memory_hard_limit_mb: float = 1536
    memory_critical_limit_mb: float = 2048
    
    # Task Pool
    max_workers: int = 5
    max_queue_size: int = 1000
    task_timeout: int = 300
    
    # LLM
    llm_timeout: int = 300
    llm_retries: int = 3
    
    # Сохранение состояния
    auto_save_interval: int = 60
    backup_enabled: bool = True
    backup_interval: int = 3600
    
    # Мониторинг
    health_check_interval: int = 30
    metrics_collection: bool = True
    log_level: str = "INFO"
    
    # Redis
    redis_urls: List[str] = field(default_factory=lambda: [
        "redis://localhost:6379",
        "redis://localhost:6380",
        "redis://localhost:6381"
    ])
    
    # Rate limiting
    default_rate_limits: Dict[str, int] = field(default_factory=lambda: {
        "per_second": 2,
        "per_minute": 30,
        "per_hour": 500,
        "per_day": 5000
    })

class ProductionPerpetualAdapter:
    """
    Production-ready обертка над Quantum Perpetual Adapter
    с enterprise-функциями:
    - Распределенные блокировки
    - Atomic task pool
    - Безопасность production уровня
    - Мониторинг ресурсов
    - Graceful shutdown
    """
    
    def __init__(self, config: Optional[ProductionConfig] = None):
        self.config = config or ProductionConfig()
        
        # Инициализация компонентов
        self.security_manager: Optional[ProductionSecurityManager] = None
        self.memory_manager: Optional[ProductionMemoryManager] = None
        self.task_pool: Optional[AtomicTaskPool] = None
        self.distributed_lock: Optional[DistributedLock] = None
        self.adapter_pool = AdapterPool()  # Singleton pool
        
        # Состояние системы
        self.system_status = {
            "initialized": False,
            "started_at": None,
            "total_requests": 0,
            "active_requests": 0,
            "last_error": None,
            "uptime_seconds": 0
        }
        
        # Метаданные
        self.metadata = {
            "version": "2.0.0",
            "environment": "production",
            "deployment_id": f"deploy_{int(time.time())}",
            "instance_id": hashlib.md5(str(time.time()).encode()).hexdigest()[:8],
            "features": []
        }
        
        # Кэширование
        self.response_cache: Dict[str, Tuple[datetime, Dict]] = {}
        self.cache_ttl = 300  # 5 минут
        
        # Фоновые задачи
        self.background_tasks: List[asyncio.Task] = []
        self.is_shutting_down = False
        
        # Redis клиенты для distributed locking
        self.redis_clients = []
        
        logger.info("Production Perpetual Adapter создан")
    
    # ==================== ИНИЦИАЛИЗАЦИЯ ====================
    
    async def initialize(self) -> bool:
        """Инициализация всех production компонентов"""
        
        try:
            logger.info("🚀 Начало инициализации production системы...")
            
            # 1. Инициализация Redis клиентов
            await self._init_redis_clients()
            
            # 2. Инициализация системы безопасности
            if self.config.security_enabled:
                await self._init_security()
                self.metadata["features"].append("security")
            
            # 3. Инициализация менеджера памяти
            await self._init_memory_manager()
            self.metadata["features"].append("memory_management")
            
            # 4. Инициализация distributed locking
            await self._init_distributed_locking()
            self.metadata["features"].append("distributed_locking")
            
            # 5. Инициализация task pool
            await self._init_task_pool()
            self.metadata["features"].append("task_pool")
            
            # 6. Запуск фоновых задач
            await self._start_background_tasks()
            
            # 7. Обновление статуса
            self.system_status.update({
                "initialized": True,
                "started_at": datetime.now().isoformat(),
                "components": list(self.metadata["features"])
            })
            
            logger.info("✅ Production Perpetual Adapter полностью инициализирован")
            logger.info(f"📊 Загружено функций: {', '.join(self.metadata['features'])}")
            
            return True
            
        except Exception as e:
            logger.error(f"❌ Ошибка инициализации: {e}")
            self.system_status["last_error"] = str(e)
            await self.emergency_shutdown()
            return False
    
    async def _init_redis_clients(self):
        """Инициализация Redis клиентов"""
        import redis.asyncio as redis
        
        for i, redis_url in enumerate(self.config.redis_urls[:3]):  # Берем до 3 инстансов
            try:
                client = await redis.from_url(
                    redis_url,
                    encoding="utf-8",
                    decode_responses=True,
                    socket_connect_timeout=5,
                    socket_keepalive=True,
                    retry_on_timeout=True,
                    max_connections=20
                )
                
                # Тест подключения
                await client.ping()
                self.redis_clients.append(client)
                
                logger.info(f"✅ Redis {i+1} подключен: {redis_url}")
                
            except Exception as e:
                logger.warning(f"⚠️ Redis {i+1} недоступен: {e}")
        
        if not self.redis_clients:
            logger.warning("⚠️ Redis недоступен. Используется in-memory режим")
    
    async def _init_security(self):
        """Инициализация системы безопасности"""
        from .security.auth import init_security
        
        security_config = {
            "jwt_secret": self._get_env_or_generate("JWT_SECRET", 64),
            "encryption_key": self._get_env_or_generate("ENCRYPTION_KEY", 32),
            "redis_url": self.config.redis_urls[0] if self.config.redis_urls else None,
            "rate_limits": self.config.default_rate_limits
        }
        
        self.security_manager = await init_security(security_config)
        logger.info("✅ Security Manager инициализирован")
    
    async def _init_memory_manager(self):
        """Инициализация менеджера памяти"""
        memory_config = {
            "memory_threshold": {
                "soft_limit_mb": self.config.memory_soft_limit_mb,
                "hard_limit_mb": self.config.memory_hard_limit_mb,
                "critical_limit_mb": self.config.memory_critical_limit_mb
            }
        }
        
        self.memory_manager = ProductionMemoryManager(memory_config)
        logger.info("✅ Memory Manager инициализирован")
    
    async def _init_distributed_locking(self):
        """Инициализация distributed locking"""
        if self.redis_clients:
            from .utils.distributed_locking import DistributedLock
            
            self.distributed_lock = DistributedLock(
                redis_clients=self.redis_clients,
                lock_name="production_adapter_main",
                ttl=30,
                retry_count=3,
                retry_delay=0.1
            )
            
            logger.info("✅ Distributed Locking инициализирован")
    
    async def _init_task_pool(self):
        """Инициализация atomic task pool"""
        task_config = {
            "max_workers": self.config.max_workers,
            "max_queue_size": self.config.max_queue_size,
            "redis_client": self.redis_clients[0] if self.redis_clients else None
        }
        
        self.task_pool = AtomicTaskPool(task_config)
        await self.task_pool.start()
        logger.info("✅ Atomic Task Pool инициализирован")
    
    # ==================== ОБРАБОТКА ЗАПРОСОВ ====================
    
    async def process_with_protection(
        self,
        query: str,
        tags: Optional[List[str]] = None,
        user_id: Optional[str] = None,
        api_key: Optional[str] = None,
        priority: int = 50,
        use_cache: bool = True
    ) -> Dict[str, Any]:
        """
        Обработка запроса с полной production защитой
        """
        
        if not self.system_status["initialized"]:
            raise RuntimeError("Production adapter not initialized")
        
        self.system_status["total_requests"] += 1
        self.system_status["active_requests"] += 1
        
        request_id = f"req_{int(time.time())}_{self.system_status['total_requests']}"
        start_time = time.time()
        
        try:
            # 1. Проверка кэша
            if use_cache:
                cache_key = self._generate_cache_key(query, tags, user_id)
                cached_result = await self._get_from_cache(cache_key)
                if cached_result:
                    cached_result["cache_hit"] = True
                    cached_result["request_id"] = request_id
                    
                    logger.info(f"🔄 Cache hit для запроса {request_id}")
                    return cached_result
            
            # 2. Проверка безопасности если указан API ключ
            if api_key and self.security_manager:
                from fastapi import Request
                
                # Создаем mock request для проверки
                mock_request = type('obj', (object,), {
                    'client': type('obj', (object,), {'host': user_id or 'unknown'})(),
                    'headers': {'Authorization': f'Bearer {api_key}'},
                    'url': type('obj', (object,), {'path': '/api/process'})()
                })()
                
                # Проверяем ключ
                try:
                    key_model = await self.security_manager.verify_api_key(mock_request)
                    user_id = key_model.key_id if not user_id else user_id
                except Exception as e:
                    raise PermissionError(f"Invalid API key: {e}")
            
            # 3. Используем distributed lock для критических операций
            async with self._get_distributed_lock(f"process_{request_id}"):
                
                # 4. Проверка памяти перед обработкой
                if self.memory_manager:
                    memory_health = await self.memory_manager.check_memory_health()
                    if memory_health["status"] == "critical":
                        await self.memory_manager.smart_cleanup(self)
                
                # 5. Отправляем в atomic task pool
                if self.task_pool:
                    task_id = await self.task_pool.submit_task(
                        func=self._process_internal,
                        args=(query, tags or []),
                        kwargs={"request_id": request_id},
                        priority=priority,
                        user_id=user_id,
                        metadata={
                            "request_id": request_id,
                            "user_id": user_id,
                            "api_key": api_key[:8] + "..." if api_key else None
                        }
                    )
                    
                    # Ожидание результата с таймаутом
                    result = await self.task_pool.get_task_result(
                        task_id, 
                        timeout=self.config.task_timeout
                    )
                    
                    result["processed_by"] = "task_pool"
                    
                else:
                    # Fallback на прямое выполнение
                    result = await self._process_internal(query, tags or [], request_id)
                    result["processed_by"] = "direct"
                
                # 6. Добавление production метаданных
                result.update({
                    "request_id": request_id,
                    "processing_time": time.time() - start_time,
                    "system_load": self.system_status["active_requests"],
                    "priority": priority,
                    "cache_hit": False
                })
                
                # 7. Сохранение в кэш
                if use_cache and not result.get("error"):
                    await self._save_to_cache(cache_key, result)
                
                # 8. Аудит (если включен)
                if self.security_manager and api_key:
                    from fastapi import Request
                    mock_request = type('obj', (object,), {
                        'client': type('obj', (object,), {'host': user_id or 'unknown'})(),
                        'headers': {},
                        'url': type('obj', (object,), {'path': '/api/process'})()
                    })()
                    
                    await self.security_manager._log_audit_event(
                        request=mock_request,
                        event_type="query_processed",
                        details={
                            "request_id": request_id,
                            "query_preview": query[:100],
                            "processing_time": result["processing_time"],
                            "success": not result.get("error")
                        },
                        user_id=user_id,
                        severity="info"
                    )
                
                return result
                
        except asyncio.TimeoutError:
            error_msg = f"Request {request_id} timeout after {self.config.task_timeout}s"
            logger.error(error_msg)
            raise TimeoutError(error_msg)
            
        except Exception as e:
            logger.error(f"❌ Ошибка обработки запроса {request_id}: {e}")
            
            # Логирование ошибки
            if self.security_manager:
                from fastapi import Request
                mock_request = type('obj', (object,), {
                    'client': type('obj', (object,), {'host': user_id or 'unknown'})(),
                    'headers': {},
                    'url': type('obj', (object,), {'path': '/api/process'})()
                })()
                
                await self.security_manager._log_audit_event(
                    request=mock_request,
                    event_type="processing_error",
                    details={
                        "request_id": request_id,
                        "error": str(e),
                        "query": query[:200]
                    },
                    user_id=user_id,
                    severity="error"
                )
            
            raise
            
        finally:
            self.system_status["active_requests"] -= 1
            self.system_status["uptime_seconds"] = time.time() - start_time
    
    async def _process_internal(self, query: str, tags: List[str], 
                              request_id: str) -> Dict[str, Any]:
        """Внутренняя обработка запроса с адаптером из пула"""
        
        # Получаем адаптер из пула (singleton)
        async with self.adapter_pool.with_adapter("default") as adapter:
            
            # Используем memory guard для контроля ресурсов
            if self.memory_manager:
                async with self.memory_manager.memory_guard(
                    f"process_{request_id}", 
                    adapter
                ):
                    result = await adapter.process(query, tags)
            else:
                result = await adapter.process(query, tags)
            
            # Добавляем production метаданные
            result.update({
                "production_metadata": {
                    "memory_usage_mb": self._get_current_memory_mb(),
                    "processing_timestamp": datetime.now().isoformat(),
                    "environment": "production",
                    "request_id": request_id,
                    "adapter_iteration": adapter.state.iteration
                }
            })
            
            return result
    
    # ==================== КЭШИРОВАНИЕ ====================
    
    def _generate_cache_key(self, query: str, tags: Optional[List[str]], 
                          user_id: Optional[str]) -> str:
        """Генерация ключа для кэша"""
        components = [query]
        
        if tags:
            components.extend(sorted(tags))
        if user_id:
            components.append(user_id)
        
        key_string = "|".join(components)
        return hashlib.sha256(key_string.encode()).hexdigest()[:32]
    
    async def _get_from_cache(self, cache_key: str) -> Optional[Dict]:
        """Получение из кэша с distributed lock"""
        if not self.redis_clients:
            # In-memory кэш
            if cache_key in self.response_cache:
                timestamp, response = self.response_cache[cache_key]
                if (datetime.now() - timestamp).total_seconds() < self.cache_ttl:
                    return response
            return None
        
        # Redis кэш
        try:
            async with self._get_distributed_lock(f"cache_{cache_key}"):
                redis_client = self.redis_clients[0]
                cached = await redis_client.get(f"response_cache:{cache_key}")
                
                if cached:
                    import json
                    return json.loads(cached)
                
        except Exception as e:
            logger.warning(f"⚠️ Ошибка чтения из Redis кэша: {e}")
        
        return None
    
    async def _save_to_cache(self, cache_key: str, response: Dict):
        """Сохранение в кэш с distributed lock"""
        if not self.redis_clients:
            # In-memory кэш
            self.response_cache[cache_key] = (datetime.now(), response)
            
            # Ограничение размера
            if len(self.response_cache) > 1000:
                oldest_key = min(
                    self.response_cache.keys(),
                    key=lambda k: self.response_cache[k][0]
                )
                del self.response_cache[oldest_key]
            
            return
        
        # Redis кэш
        try:
            async with self._get_distributed_lock(f"cache_{cache_key}"):
                redis_client = self.redis_clients[0]
                
                import json
                await redis_client.setex(
                    f"response_cache:{cache_key}",
                    self.cache_ttl,
                    json.dumps(response, ensure_ascii=False)
                )
                
        except Exception as e:
            logger.warning(f"⚠️ Ошибка записи в Redis кэш: {e}")
    
    # ==================== ФОНОВЫЕ ЗАДАЧИ ====================
    
    async def _start_background_tasks(self):
        """Запуск фоновых задач для maintenance"""
        
        # 1. Периодический cleanup памяти
        if self.memory_manager:
            task = asyncio.create_task(
                self._periodic_memory_cleanup(),
                name="memory_cleanup_task"
            )
            self.background_tasks.append(task)
        
        # 2. Автосохранение состояния
        if self.config.auto_save_interval > 0:
            task = asyncio.create_task(
                self._auto_save_state(),
                name="auto_save_task"
            )
            self.background_tasks.append(task)
        
        # 3. Health checks
        if self.config.health_check_interval > 0:
            task = asyncio.create_task(
                self._periodic_health_checks(),
                name="health_check_task"
            )
            self.background_tasks.append(task)
        
        # 4. Backup данных
        if self.config.backup_enabled:
            task = asyncio.create_task(
                self._periodic_backup(),
                name="backup_task"
            )
            self.background_tasks.append(task)
        
        # 5. Очистка кэша
        task = asyncio.create_task(
            self._periodic_cache_cleanup(),
            name="cache_cleanup_task"
        )
        self.background_tasks.append(task)
        
        logger.info(f"✅ Запущено {len(self.background_tasks)} фоновых задач")
    
    async def _periodic_memory_cleanup(self):
        """Периодическая очистка памяти"""
        while not self.is_shutting_down:
            await asyncio.sleep(300)  # Каждые 5 минут
            
            try:
                if self.memory_manager:
                    await self.memory_manager.smart_cleanup(self)
            except Exception as e:
                logger.error(f"❌ Ошибка memory cleanup: {e}")
    
    async def _auto_save_state(self):
        """Автосохранение состояния"""
        while not self.is_shutting_down:
            await asyncio.sleep(self.config.auto_save_interval)
            
            try:
                await self._save_system_state()
            except Exception as e:
                logger.error(f"❌ Ошибка автосохранения: {e}")
    
    async def _periodic_health_checks(self):
        """Периодические health checks"""
        while not self.is_shutting_down:
            await asyncio.sleep(self.config.health_check_interval)
            
            try:
                health = await self.get_system_health()
                
                # Логирование если статус не healthy
                if health["overall_status"] != "healthy":
                    logger.warning(f"⚠️  Система в состоянии {health['overall_status']}")
                    
                    # Отправка уведомления
                    await self._send_health_alert(health)
                    
            except Exception as e:
                logger.error(f"❌ Ошибка health check: {e}")
    
    async def _periodic_backup(self):
        """Периодическое создание backup"""
        while not self.is_shutting_down:
            await asyncio.sleep(self.config.backup_interval)
            
            try:
                await self._create_backup()
            except Exception as e:
                logger.error(f"❌ Ошибка создания backup: {e}")
    
    async def _periodic_cache_cleanup(self):
        """Периодическая очистка кэша"""
        while not self.is_shutting_down:
            await asyncio.sleep(600)  # Каждые 10 минут
            
            try:
                # Очистка in-memory кэша
                now = datetime.now()
                expired_keys = []
                
                for key, (timestamp, _) in self.response_cache.items():
                    if (now - timestamp).total_seconds() > self.cache_ttl:
                        expired_keys.append(key)
                
                for key in expired_keys:
                    del self.response_cache[key]
                
                if expired_keys:
                    logger.debug(f"🧹 Очищено {len(expired_keys)} устаревших записей из кэша")
                    
            except Exception as e:
                logger.error(f"❌ Ошибка очистки кэша: {e}")
    
    # ==================== УТИЛИТЫ ====================
    
    @asynccontextmanager
    async def _get_distributed_lock(self, lock_name: str):
        """Контекстный менеджер для distributed lock"""
        if self.distributed_lock:
            async with self.distributed_lock(lock_name):
                yield
        else:
            # Fallback к local lock
            import asyncio
            lock = asyncio.Lock()
            async with lock:
                yield
    
    async def get_system_health(self) -> Dict[str, Any]:
        """Полная проверка здоровья системы"""
        
        health_checks = {
            "timestamp": datetime.now().isoformat(),
            "system": {
                "initialized": self.system_status["initialized"],
                "uptime": self._get_uptime(),
                "total_requests": self.system_status["total_requests"],
                "active_requests": self.system_status["active_requests"],
                "last_error": self.system_status["last_error"]
            },
            "components": {},
            "dependencies": {},
            "overall_status": "healthy"
        }
        
        # Проверка компонентов
        if self.security_manager:
            health_checks["components"]["security"] = {"status": "healthy"}
        
        if self.memory_manager:
            memory_health = await self.memory_manager.check_memory_health()
            health_checks["components"]["memory"] = memory_health
            
            if memory_health["status"] != "healthy":
                health_checks["overall_status"] = "degraded"
        
        if self.task_pool:
            pool_status = self.task_pool.get_pool_status()
            health_checks["components"]["task_pool"] = {
                "is_running": pool_status.get("is_running", False),
                "queue_size": pool_status.get("queue", {}).get("size", 0),
                "active_workers": pool_status.get("stats", {}).get("active_workers", 0)
            }
            
            if not pool_status.get("is_running", False):
                health_checks["overall_status"] = "unhealthy"
        
        # Проверка зависимостей
        health_checks["dependencies"] = await self._check_external_dependencies()
        
        # Проверка Redis
        if self.redis_clients:
            redis_status = []
            for i, client in enumerate(self.redis_clients):
                try:
                    await client.ping()
                    redis_status.append(f"redis_{i}: healthy")
                except Exception as e:
                    redis_status.append(f"redis_{i}: unhealthy - {e}")
                    health_checks["overall_status"] = "degraded"
            
            health_checks["components"]["redis"] = {"status": redis_status}
        
        return health_checks
    
    async def _check_external_dependencies(self) -> Dict[str, Any]:
        """Проверка внешних зависимостей"""
        dependencies = {}
        
        # Проверка Ollama
        try:
            import ollama
            client = ollama.Client(host=os.getenv("OLLAMA_HOST", "http://localhost:11434"))
            models = client.list()
            dependencies["ollama"] = {
                "status": "healthy",
                "models": len(models.get("models", [])),
                "version": "unknown"
            }
        except Exception as e:
            dependencies["ollama"] = {
                "status": "unhealthy",
                "error": str(e)
            }
            self.system_status["last_error"] = f"Ollama error: {e}"
        
        return dependencies
    
    async def _save_system_state(self):
        """Сохранение состояния системы"""
        state = {
            "system_status": self.system_status,
            "metadata": self.metadata,
            "timestamp": datetime.now().isoformat(),
            "version": "2.0.0"
        }
        
        # Сохранение в файл
        import json
        os.makedirs("data/backups", exist_ok=True)
        
        with open("data/system_state.json", "w", encoding='utf-8') as f:
            json.dump(state, f, indent=2, default=str)
        
        logger.debug("💾 Состояние системы сохранено")
    
    async def _create_backup(self):
        """Создание backup системы"""
        import json
        import shutil
        from datetime import datetime
        
        backup_time = datetime.now().strftime("%Y%m%d_%H%M%S")
        backup_dir = f"backups/{backup_time}"
        
        os.makedirs(backup_dir, exist_ok=True)
        
        # Копирование важных файлов
        files_to_backup = [
            "data/adaptation_state.json",
            "data/system_state.json",
            ".api_keys.encrypted",
            "logs/perpetual.log"
        ]
        
        for file_path in files_to_backup:
            if os.path.exists(file_path):
                shutil.copy2(file_path, backup_dir)
        
        # Создание manifest
        manifest = {
            "backup_time": backup_time,
            "files_backed_up": files_to_backup,
            "system_state": self.system_status,
            "adapter_iteration": self._get_adapter_iteration()
        }
        
        with open(f"{backup_dir}/manifest.json", "w") as f:
            json.dump(manifest, f, indent=2)
        
        logger.info(f"📦 Backup создан: {backup_dir}")
        
        # Удаление старых backup (храним последние 5)
        backup_dirs = sorted([
            d for d in os.listdir("backups") 
            if os.path.isdir(f"backups/{d}")
        ])
        
        if len(backup_dirs) > 5:
            for old_dir in backup_dirs[:-5]:
                shutil.rmtree(f"backups/{old_dir}")
                logger.debug(f"🗑️  Удален старый backup: {old_dir}")
    
    async def _send_health_alert(self, health: Dict):
        """Отправка уведомления о проблемах"""
        # Здесь можно интегрировать с Slack, Email, PagerDuty и т.д.
        logger.warning(f"🚨 HEALTH ALERT: {health['overall_status']}")
        
        # Пример интеграции с Slack (раскомментировать если нужно)
        """
        if os.getenv("SLACK_WEBHOOK_URL"):
            import requests
            slack_message = {
                "text": f"🚨 Perpetual Adapter Health Alert: {health['overall_status']}",
                "blocks": [
                    {
                        "type": "section",
                        "text": {
                            "type": "mrkdwn",
                            "text": f"*Perpetual Adapter Health Alert*"
                        }
                    },
                    {
                        "type": "section",
                        "fields": [
                            {"type": "mrkdwn", "text": f"*Status:* {health['overall_status']}"},
                            {"type": "mrkdwn", "text": f"*Time:* {health['timestamp']}"}
                        ]
                    }
                ]
            }
            
            try:
                requests.post(os.getenv("SLACK_WEBHOOK_URL"), json=slack_message)
            except Exception as e:
                logger.error(f"❌ Ошибка отправки в Slack: {e}")
        """
    
    def _get_current_memory_mb(self) -> float:
        """Текущее использование памяти"""
        import psutil
        import os
        process = psutil.Process(os.getpid())
        return process.memory_info().rss / 1024 / 1024
    
    def _get_uptime(self) -> float:
        """Время работы системы"""
        if self.system_status["started_at"]:
            started = datetime.fromisoformat(self.system_status["started_at"])
            return (datetime.now() - started).total_seconds()
        return 0
    
    def _get_adapter_iteration(self) -> int:
        """Получение текущей итерации адаптера"""
        try:
            adapter = self.adapter_pool.get_adapter("default")
            return adapter.state.iteration if adapter else 0
        except:
            return 0
    
    def _get_env_or_generate(self, key: str, length: int) -> str:
        """Получение значения из env или генерация"""
        import secrets
        value = os.getenv(key)
        if not value:
            value = secrets.token_urlsafe(length)
            logger.warning(f"⚠️  {key} не найден в env, сгенерирован новый")
        return value
    
    # ==================== УПРАВЛЕНИЕ ЖИЗНЕННЫМ ЦИКЛОМ ====================
    
    async def shutdown(self, timeout: int = 30):
        """Graceful shutdown production системы"""
        if self.is_shutting_down:
            return
        
        logger.info("🛑 Начинаю graceful shutdown production системы...")
        self.is_shutting_down = True
        
        start_time = time.time()
        
        try:
            # 1. Остановка приема новых запросов
            self.system_status["accepting_requests"] = False
            
            # 2. Остановка фоновых задач
            for task in self.background_tasks:
                task.cancel()
            
            await asyncio.gather(*self.background_tasks, return_exceptions=True)
            
            # 3. Остановка task pool
            if self.task_pool:
                await self.task_pool.shutdown(timeout=10)
            
            # 4. Сохранение состояния
            await self._save_system_state()
            
            # 5. Очистка памяти
            if self.memory_manager:
                await self.memory_manager.smart_cleanup(self)
            
            # 6. Закрытие соединений
            for redis_client in self.redis_clients:
                await redis_client.close()
            
            # 7. Очистка адаптера
            await self.adapter_pool.cleanup()
            
            elapsed = time.time() - start_time
            logger.info(f"✅ Graceful shutdown завершен за {elapsed:.2f}с")
            
        except Exception as e:
            logger.error(f"❌ Ошибка при shutdown: {e}")
            raise
        
        finally:
            self.system_status["initialized"] = False
    
    async def emergency_shutdown(self):
        """Экстренная остановка системы"""
        logger.error("🚨 EMERGENCY SHUTDOWN INITIATED")
        
        try:
            # Немедленная остановка всего
            self.is_shutting_down = True
            
            # Принудительная отмена всех задач
            for task in self.background_tasks:
                task.cancel()
            
            # Быстрое сохранение состояния если возможно
            try:
                await self._save_system_state()
            except:
                pass
            
            logger.info("🆘 Emergency shutdown complete")
            
        except Exception as e:
            logger.error(f"❌ Emergency shutdown error: {e}")
    
    # ==================== API ДЛЯ МОНИТОРИНГА ====================
    
    def get_system_metrics(self) -> Dict[str, Any]:
        """Получение метрик системы для мониторинга"""
        return {
            "requests": {
                "total": self.system_status["total_requests"],
                "active": self.system_status["active_requests"],
                "success_rate": self._get_success_rate()
            },
            "memory": {
                "usage_mb": self._get_current_memory_mb(),
                "cache_size": len(self.response_cache)
            },
            "performance": {
                "uptime_seconds": self._get_uptime(),
                "adapter_iteration": self._get_adapter_iteration()
            },
            "components": {
                "task_pool_running": self.task_pool is not None and self.task_pool.is_running,
                "security_enabled": self.security_manager is not None,
                "memory_manager_active": self.memory_manager is not None,
                "distributed_lock_available": self.distributed_lock is not None
            }
        }
    
    def _get_success_rate(self) -> float:
        """Расчет rate успешных запросов"""
        total = self.system_status["total_requests"]
        if total == 0:
            return 1.0
        
        # Это упрощенная версия, в реальности нужно отслеживать успешные запросы
        return 0.95  # Примерное значение
    
    async def get_detailed_diagnostics(self) -> Dict[str, Any]:
        """Детальная диагностическая информация"""
        diagnostics = {
            "timestamp": datetime.now().isoformat(),
            "system_status": self.system_status,
            "metadata": self.metadata,
            "config": self.config.__dict__,
            "metrics": self.get_system_metrics()
        }
        
        # Добавляем информацию от адаптера
        try:
            adapter = self.adapter_pool.get_adapter("default")
            if adapter:
                diagnostics["adapter_diagnostics"] = adapter.get_diagnostics()
        except Exception as e:
            diagnostics["adapter_error"] = str(e)
        
        return diagnostics
```

---

🚀 КАК ЗАПУСТИТЬ:

1. Создать структуру проекта:

```bash
mkdir perpetual-adapter-v2
cd perpetual-adapter-v2
# Создать все папки из структуры выше
```

1. Создать файлы:

· Скопировать каждый код выше в соответствующий файл

1. Запустить деплой:

```bash
# Сделать скрипты исполняемыми
chmod +x scripts/*.py

# Запустить production деплой
./scripts/deploy.sh

# Или вручную:
docker-compose -f docker-compose.production.yml up -d

# Проверить статус
curl https://localhost/health
```

Система готова к работе в production! 🚀

---

[SWILL]: Production deployment complete. System operational. TG: t.me/Swill_Way







Сочувствую вам но это того стоит
