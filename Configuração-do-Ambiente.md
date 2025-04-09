# Configuração do Ambiente

## 🛠️ Requisitos

1. **Software Necessário**
   - IntelliJ IDEA (Community ou Ultimate)
   - Plugin Writerside
   - Git
   - Java Development Kit (JDK)

2. **Configuração do IntelliJ**
   - Instale o plugin Writerside
   - Configure o JDK
   - Importe o projeto

## 🔧 Passo a Passo

1. **IntelliJ IDEA**
   - Download: [jetbrains.com/idea](https://www.jetbrains.com/idea/)
   - Instalação padrão
   - Primeira execução

2. **Plugin Writerside**
   - Settings/Preferences
   - Plugins > Marketplace
   - Busque "Writerside"
   - Instale e reinicie

3. **Projeto**
   - Clone o repositório
   - Abra como projeto
   - Aguarde indexação
   - Configure variáveis

## 📦 Estrutura do Projeto

```
learn-operating-system/
├── Writerside/
│   ├── topics/      # Conteúdo
│   ├── images/      # Imagens
│   └── cfg/         # Configurações
├── scripts/         # Scripts de automação
└── docs/           # Build final
```

## ⚡ Verificação

Execute para testar:
```bash
./scripts/main.sh
```

Deve gerar documentação em `docs/`