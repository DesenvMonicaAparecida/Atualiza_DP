# Atualiza_DP

Sistema de atualização automatizada de dados e processamento de documentos.

## 📋 Visão Geral

O **Atualiza_DP** é um sistema Python desenvolvido para automatizar processos de atualização de dados, gerenciamento de documentos e sincronização de informações. O sistema foi projetado com foco em robustez, escalabilidade e facilidade de manutenção.

### 🎯 Funcionalidades Principais

- **Processamento de Arquivos**: Suporte a múltiplos formatos (CSV, Excel, JSON, XML, TXT)
- **Validação de Dados**: Sistema robusto de validação com regras customizáveis
- **Gerenciamento de Documentos**: Atualização automática com controle de versões
- **Base de Dados**: Gerenciamento centralizado com SQLite (expansível para PostgreSQL/MySQL)
- **Logging Avançado**: Sistema completo de auditoria e monitoramento
- **Backup Automático**: Proteção de dados com backup incremental

## 🏗️ Arquitetura

```
Atualiza_DP/
├── src/                    # Código fonte principal
│   ├── core/              # Módulos essenciais
│   │   ├── database_manager.py    # Gerenciamento de BD
│   │   ├── file_processor.py      # Processamento de arquivos
│   │   ├── data_validator.py      # Validação de dados
│   │   └── logger_config.py       # Configuração de logs
│   ├── modules/           # Módulos de negócio
│   │   ├── document_updater.py    # Atualizador de documentos
│   │   ├── data_synchronizer.py   # Sincronizador de dados
│   │   └── report_generator.py    # Gerador de relatórios
│   └── utils/             # Utilitários
├── config/                # Configurações
├── data/                  # Dados e base de dados
├── docs/                  # Documentação
├── logs/                  # Arquivos de log
├── tests/                 # Testes automatizados
└── scripts/              # Scripts de utilidade
```

## 🚀 Instalação e Configuração

### Pré-requisitos

- Python 3.8+
- pip

### Instalação

1. Clone o repositório:

```bash
git clone <url-do-repositorio>
cd Atualiza_DP
```

2. Crie um ambiente virtual:

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Configure as variáveis de ambiente:

```bash
cp .env.example .env
# Edite o arquivo .env conforme necessário
```

5. Execute a configuração inicial:

```bash
python -c "from config.config import current_config; current_config.ensure_directories()"
```

## 📖 Uso Básico

### Exemplo de Processamento de Arquivo

```python
from src.core.file_processor import FileProcessor
from src.core.data_validator import DataValidator

# Processar arquivo CSV
processor = FileProcessor()
result = processor.read_file("data/exemplo.csv")

# Validar dados
validator = DataValidator()
validation = validator.validate_data(result['data'])

if validation['valid']:
    print("Dados válidos!")
else:
    print("Erros encontrados:", validation['errors'])
```

### Exemplo de Atualização de Documento

```python
from src.core.database_manager import DatabaseManager
from src.modules.document_updater import DocumentUpdater
from src.core.file_processor import FileProcessor

# Inicializar componentes
db = DatabaseManager("data/atualiza_dp.db")
processor = FileProcessor()
updater = DocumentUpdater(db, processor)

# Atualizar documento
update_data = {"campo": "novo_valor"}
result = updater.update_document(1, update_data)

if result['success']:
    print("Documento atualizado com sucesso!")
```

## 🔧 Configuração

O sistema utiliza um sistema de configuração hierárquico:

1. **Configurações padrão** em `config/config.py`
2. **Variáveis de ambiente** definidas em `.env`
3. **Configurações específicas por ambiente** (development, production, testing)

### Principais Configurações

```python
# Configurações de Base de Dados
DATABASE_PATH = "data/atualiza_dp.db"
DATABASE_TYPE = "sqlite"

# Configurações de Log
LOG_LEVEL = "INFO"
LOG_MAX_FILE_SIZE = 10485760  # 10MB

# Configurações de Processamento
MAX_FILE_SIZE = 104857600  # 100MB
PROCESSING_CHUNK_SIZE = 1000
```

## 📝 Logging e Monitoramento

O sistema possui três níveis de logging:

- **Sistema**: Logs gerais de funcionamento
- **Performance**: Métricas de performance e tempo de execução
- **Auditoria**: Log de todas as operações de modificação de dados

### Exemplo de Uso de Logs

```python
from src.core.logger_config import setup_logger, performance_logger

# Logger padrão
logger = setup_logger("meu_modulo")
logger.info("Operação iniciada")

# Logger de performance
performance_logger.start_timer("processamento_arquivo")
# ... código ...
performance_logger.end_timer("processamento_arquivo")
```

## 🧪 Testes

```bash
# Executar todos os testes
python -m pytest tests/

# Executar com cobertura
python -m pytest tests/ --cov=src --cov-report=html
```

## 📚 Documentação Adicional

- [Guia de Desenvolvimento](docs/development.md)
- [API Reference](docs/api.md)
- [Configuração Avançada](docs/configuration.md)
- [Troubleshooting](docs/troubleshooting.md)

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🆘 Suporte

Para questões e suporte:

1. Consulte a [documentação](docs/)
2. Verifique os [issues existentes](../../issues)
3. Abra um novo issue se necessário

---

**Atualiza_DP** - Sistema de Atualização de Dados e Processamento © 2025
