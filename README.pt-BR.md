# 🚀 CyDrive

<div align="center">

![CyDrive Banner](./assets/banner.jpg)

### **Transforme o Telegram em um HD na Nuvem Ilimitado e Drive Virtual Nativo no Windows/Linux**
*Criado originalmente por **[Cynet Security Team](https://cynetx.ir)** • Fork mantido por **[@marlonvaughan](https://github.com/marlonvaughan/CyDrive)***

[![Version](https://img.shields.io/badge/CyDrive-v2.0%20Pure%20Cloud-00f3ff?style=for-the-badge&logo=telegram&logoColor=white)](https://github.com/marlonvaughan/CyDrive)
[![Python Version](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white&style=for-the-badge)](https://python.org)
[![Telegram MTProto](https://img.shields.io/badge/Telegram-MTProto%20Engine-26A5E4?logo=telegram&logoColor=white&style=for-the-badge)](https://telegram.org)
[![Protocol WebDAV](https://img.shields.io/badge/Protocol-Native%20WebDAV-FFA500?style=for-the-badge)](https://en.wikipedia.org/wiki/WebDAV)
[![Web Dashboard](https://img.shields.io/badge/Dashboard-Cyberpunk%20UI%20(8088)-00f3ff?style=for-the-badge)](http://127.0.0.1:8088)
[![License: MIT](https://img.shields.io/badge/License-MIT-00ff88.svg?style=for-the-badge)](LICENSE)

[🇺🇸 Read in English](README.md) • [Por que usar o CyDrive?](#-por-que-usar-o-cydrive) • [Recursos Principais](#-recursos-e-funcionalidades) • [Guia de Instalação](#-guia-passo-a-passo-de-instalação) • [Painel Web](#-painel-web-cyberpunk) • [Comandos CLI](#-comandos-de-terminal-cli) • [Perguntas Frequentes](#-perguntas-frequentes-e-solução-de-problemas-faq)

</div>

---

## 💡 Por que usar o CyDrive?

Sejamos realistas: **assinaturas de armazenamento em nuvem são caras e os planos gratuitos têm espaço muito limitado.**  
O Google Drive oferece apenas 15 GB (compartilhados com o Gmail), o Dropbox oferece 2 GB e planos de vários terabytes exigem mensalidades altas.

Por outro lado, **os servidores do Telegram oferecem armazenamento em nuvem praticamente ilimitado, rápido, gratuito e estável.**  
Porém, usar o Telegram manualmente como disco na nuvem sempre foi pouco prático:
- Jogar arquivos em "Mensagens Salvas" transforma o chat em um depósito desorganizado e difícil de pesquisar.
- Não existe estrutura hierárquica de pastas e subpastas.
- Para abrir ou visualizar arquivos, era preciso abrir o app do Telegram, baixar tudo manualmente e ocupar espaço no disco local.

**O CyDrive resolve esse problema de uma vez por todas.** Ele transforma o chat do seu bot do Telegram diretamente em uma **unidade de disco de rede real no Windows (como a letra `Y:`) e no Linux (`~/CyDrive`)**!

Basta arrastar uma pasta pesada com o mouse e soltá-la dentro do drive `Y:` no Windows Explorer; o CyDrive indexa a árvore de pastas em um banco SQLite leve e envia os arquivos em segundo plano pelo protocolo MTProto de alta velocidade. Se você estiver fora de casa e enviar uma foto pelo celular para o seu bot, ao chegar no computador ela já estará pronta dentro do drive `Y:` — **tudo isso sem ocupar sequer 1 byte do seu HD físico!**

---

## ⚡ Comparativo: Por que o CyDrive se destaca

| Recurso | 📁 CyDrive (v2.0) | 📦 Google Drive / Dropbox | 💬 Telegram Comum (Mensagens Salvas) |
|---|---|---|---|
| **Capacidade de Armazenamento** | **Ilimitada e Gratuita** | 2 GB a 15 GB (Gratuito) | Ilimitada e Gratuita |
| **Integração no "Este Computador" (Windows)** | **Unidade dedicada independente (`Y:`)** | Exige clientes pesados de sincronização | ❌ Não possui (apenas no chat) |
| **Streaming na Nuvem sem encher o HD** | ✅ Streaming sob demanda (Zero-Disk) | ⚠️ Exige planos pagos (Smart Sync) | ❌ Precisa baixar o arquivo inteiro |
| **Tamanho Máximo por Arquivo** | **2 GB (ou Ilimitado com Chunking)** | 15 GB (Gratuito) / 5 TB | 2 GB (4 GB no Premium) |
| **Pastas e Subpastas Aninhadas** | ✅ Banco hierárquico SQLite VFS | ✅ Sim | ❌ Não possui (chat linear) |
| **Dependência de Drivers de Kernel** | ❌ **Nenhuma (WebDAV nativo do SO)** | ⚠️ Sim (drivers virtuais de sistema de arquivos) | ❌ Nenhuma |
| **Painel Web com Player de Mídia** | ✅ Dashboard Cyberpunk moderno (`:8088`) | ✅ Painel web padrão | ⚠️ Apenas player interno do app |
| **Criptografia Ponta a Ponta (Zero-Knowledge)** | ✅ Opcional com AES-256-GCM | ❌ Criptografia proprietária no servidor | ⚠️ Criptografia MTProto do servidor |

---

## ✨ Recursos e Funcionalidades

- 🔄 **Sincronização Bidirecional em Tempo Real:**  
  Copie um arquivo ou pasta para o drive `Y:` no Windows e ele é enviado automaticamente para o Telegram em segundo plano. Envie um arquivo para o bot pelo Telegram e ele aparece na hora no drive `Y:` e no painel web.
- 📁 **Drive Virtual Nativo do Windows (`Y:`):**  
  Aparece ao lado de `C:` e `D:` em **Este Computador** no Windows Explorer. Conecta (Mount) automaticamente ao iniciar e desconecta (Unmount) de forma limpa ao fechar.
- 🌐 **Painel Web Cyberpunk (`http://127.0.0.1:8088`):**  
  Interface moderna em tema escuro com efeito glassmorphism, medidor de armazenamento, estatísticas em tempo real, área de arrastar e soltar e **player de mídia online**: assista a vídeos MP4/MKV, ouça músicas FLAC/MP3 e visualize imagens direto no navegador sem baixar o arquivo completo!
- 🗄️ **Motor de Metadados SQLite WAL de Alta Velocidade:**  
  Registra a estrutura hierárquica de pastas, hashes SHA-256 e IDs das mensagens no Telegram. Busca e filtragem entre centenas de milhares de arquivos em frações de milissegundo.
- 👁️ **Monitoramento por Eventos de Sistema de Arquivos (`watchdog`):**  
  Uso de CPU próximo de zero (sem loops pesados de `os.walk`). Conta com verificação de estabilidade do arquivo (`is_file_ready`) para evitar uploads incompletos durante a cópia.
- 🧩 **Divisão Automática de Arquivos Grandes (Chunking > 2 GB):**  
  Permite enviar e armazenar arquivos gigantes (5 GB, 20 GB ou 50 GB+) dividindo-os em partes padrão e remontando-os de forma transparente no download.
- 🤖 **Bot Inteligente para Controle Remoto no Telegram:**  
  - `/stats` — exibe o volume total na nuvem e a quantidade de arquivos armazenados.
  - `/search <nome_arquivo>` — busca rápida no banco de dados do drive.
  - `/get <nome_arquivo>` — baixa qualquer arquivo diretamente para o seu celular.
- 🔐 **Criptografia no Lado do Cliente (Opcional):**  
  Criptografia ponta a ponta AES-256-GCM: os arquivos são criptografados localmente antes de sair do computador, garantindo que nem mesmo o Telegram tenha acesso ao conteúdo.

---

## 🏗️ Arquitetura e Funcionamento Interno

```mermaid
flowchart TD
    subgraph Windows Environment
        EXP["📁 Windows File Explorer<br/>(Network Drive Y:)"]
        WEB["🌐 Cyberpunk Web Dashboard<br/>(http://127.0.0.1:8088)"]
    end

    subgraph CyDrive Core Engine
        WEBDAV["⚡ WebDAV Engine (WsgiDAV + Cheroot)<br/>127.0.0.1:8080"]
        VFS["🗄️ SQLite VFS Meta Engine<br/>(cydrive_meta.db)"]
        CACHE["💾 Smart LRU Cache Manager<br/>(Zero-Disk on-demand streaming)"]
        CHUNK["🧩 File Chunker & AES Crypto"]
    end

    subgraph Telegram Cloud Infrastructure
        CLIENT["🚀 Telethon MTProto Engine<br/>(Parallel Multi-Part Async)"]
        BOT["🤖 Telegram Bot Remote Controller<br/>(/stats, /search, /get)"]
        CLOUD["☁️ Telegram Cloud Storage<br/>(Encrypted Datacenters)"]
    end

    EXP <-->|Native WebDAV Protocol| WEBDAV
    WEB <-->|REST API + Streaming| VFS
    WEBDAV <--> VFS
    VFS <--> CACHE
    WEBDAV -->|Upload Stream| CHUNK
    CHUNK --> CLIENT
    CLIENT <--> BOT
    CLIENT <-->|Fast MTProto| CLOUD
```

---

## 🚀 Guia Passo a Passo de Instalação

Configurar o CyDrive leva menos de 5 minutos. Siga as etapas abaixo em ordem:

### Passo 1: Criar um Bot e obter o Token no Telegram (menos de 1 minuto)
1. Abra o Telegram e inicie uma conversa com o bot oficial **[@BotFather](https://t.me/BotFather)**.
2. Clique em **Start** e envie o comando `/newbot`.
3. Digite um **nome de exibição** para o bot (ex.: `Meu Drive Pessoal`).
4. Escolha um **nome de usuário único** terminado em `bot` (ex.: `MinhaNuvem_Fast_bot`).
5. O BotFather enviará um token no formato abaixo:

```text
7123456789:ABCdefGhIJKlmNoPQRstuVWXyz_123456
```

Copie e guarde esse token em local seguro.

### Passo 2: Obter seu Chat ID
1. No Telegram, abra o bot **[@userinfobot](https://t.me/userinfobot)** e clique em **Start**.
2. Ele responderá com o ID numérico da sua conta (ex.: `123456789`). Esse número é o seu **Chat ID**.
3. Por fim, abra o chat do bot que você criou no Passo 1 e clique em **Start** para autorizá-lo a enviar mensagens para você.

### Passo 3: Baixar o Projeto e Instalar as Dependências

**🪟 No Windows (PowerShell / CMD):**

```bash
git clone https://github.com/marlonvaughan/CyDrive.git
cd CyDrive
pip install -r requirements.txt
python main.py
```

**🐧 Em Servidores Linux (Ubuntu 22+/24+, Debian 12+, CentOS VPS):**

```bash
# Instalar pré-requisitos
sudo apt update && sudo apt install -y python3 python3-pip python3-venv git

# Clonar e acessar a pasta
git clone https://github.com/marlonvaughan/CyDrive.git
cd CyDrive

# Opção 1 (Recomendada, evita conflitos com pacotes do sistema):
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 main.py

# Opção 2 (Instalação global sem ambiente virtual):
pip install -r requirements.txt --break-system-packages --ignore-installed
python3 main.py
```

### Passo 4: Assistente de Configuração Inicial

* **O que acontece na primeira execução?**
  1. O banner do CyDrive é exibido no terminal.
  2. O assistente solicita seu **Bot Token** e depois o **Chat ID**.
  3. No Windows, pergunta a letra da unidade (padrão `Y:`); no Linux, pergunta se o painel web deve ficar acessível externamente na VPS.
  4. As configurações são salvas automaticamente, o drive na nuvem é montado e todos os serviços são iniciados!

---

## 🐧 3 Formas de Usar o CyDrive em Servidores Linux (VPS / Ubuntu / Debian / CentOS)

No Linux, diferente do Windows, não existe conceito de "letra de unidade" (`Y:`). Em vez disso, o CyDrive oferece 3 formas práticas de uso:

### 1. Acesso pelo Painel Web Cyberpunk (mais simples para VPS):
Abra o navegador em qualquer dispositivo (PC ou celular) e acesse:  
👉 **`http://IP_DO_SEU_SERVIDOR:8088`**
* **Upload Fácil:** Arraste e solte arquivos direto no navegador para salvar no Telegram.
* **Player de Mídia Online:** Assista a vídeos (MP4/MKV) e ouça músicas (MP3/FLAC) direto do Telegram sem precisar baixar tudo.
* **Busca em Tempo Real:** Encontre qualquer arquivo pelo nome em milissegundos e baixe com um clique.

### 2. Montagem como Pasta Local na Nuvem (`~/CyDrive`):
Com o pacote `davfs2`, uma pasta conectada à nuvem é montada em `~/CyDrive`:

```bash
# Instalar montador WebDAV no Linux
sudo apt install -y davfs2

# Executar o CyDrive (monta ~/CyDrive automaticamente)
python3 main.py
```

Agora comandos comuns do Linux atuam diretamente na nuvem do Telegram:

```bash
# Copier um backup grande para a nuvem do Telegram
cp /var/backups/database.tar.gz ~/CyDrive/

# Listar arquivos armazenados na nuvem
ls -la ~/CyDrive/
```

### 3. Integração com Rclone e Backups Automatizados:
O servidor WebDAV padrão roda na porta `8080`. Você pode configurá-lo como um destino remoto ilimitado no **Rclone**:

```bash
# Configurar o rclone
rclone config
# Tipo: webdav | URL: http://127.0.0.1:8080 | vendor: other

# Sincronizar automaticamente a pasta de um site ou banco de dados para o Telegram:
rclone sync /var/www/html/ cydrive:/MeuBackupSite/ -P
```

---

## 🌐 Painel Web Cyberpunk

Com o programa em execução, abra o navegador e acesse:  
👉 **`http://127.0.0.1:8088`** (ou `http://IP_DO_SEU_SERVIDOR:8088` em uma VPS)

<div align="center">

![CyDrive Cyberpunk Web Dashboard](./assets/web_dashboard.png)

</div>

---

## 💻 Comandos de Terminal (CLI)

<div align="center">

![CyDrive Terminal CLI Preview](./assets/cli_preview.png)

</div>

O CyDrive conta com uma ferramenta completa de linha de comando:

| Comando | Descrição |
|---|---|
| `python main.py run` | Inicia todos os serviços (WebDAV, Telegram, Painel Web e montagem automática) |
| `python main.py mount` | Conecta e monta a unidade de rede do Windows (ex.: `Y:`) |
| `python main.py unmount` | Desconecta e remove a unidade de rede com segurança do Explorer |
| `python main.py fix-reg` | Otimiza o Registro do Windows para remover o limite de 50 MB do WebDAV (libera até 4 GB) |
| `python main.py stats` | Exibe no terminal estatísticas da nuvem, total de arquivos e status do banco |
| `python main.py setup` | Executa novamente o assistente interativo de configuração de token e preferências |

---

## 🔍 Explicação Técnica Transparente: Por que o Windows Mostra o Espaço do Meu HD Local?

Muitos usuários perguntam ao montar a unidade de rede no Windows Explorer:  
> *"Por que a unidade `Y:` mostra a capacidade do meu HD principal (ex.: `Tamanho total: 952 GB, Livre: 263 GB`)? Isso está ocupando meu disco?"*

### 💡 Resposta Técnica (Garantia de 0 Byte em Disco):

1. **Motivo do comportamento do Windows Explorer:**  
   Unidades de rede em loopback local (`127.0.0.1`) no Windows são gerenciadas pelo serviço nativo `WebClient`. Por padrão, o Windows renderiza a barra visual de capacidade dessas unidades usando os valores da unidade principal do sistema (`C:`).
2. **Onde os arquivos ficam realmente armazenados?**  
   **100% nos servidores em nuvem do Telegram.** No seu computador, o arquivo passa apenas por um buffer temporário durante os segundos de transferência e é **apagado automaticamente do disco assim que o envio termina.**
3. **Teste prático para comprovar:**
   - Anote o espaço livre da unidade `C:` (ex.: `263,1 GB`).
   - Copie um arquivo grande (ex.: um vídeo de 500 MB ou 1 GB) para a unidade `Y:`.
   - Após ver a mensagem `✅ [CLOUD UPLOAD] Successfully uploaded`, verifique o espaço de `C:` novamente.
   - Você verá que o **espaço livre em `C:` continua exatamente `263,1 GB`** e a pasta do projeto ocupa **0 bytes** de arquivos!

---

## 🧪 Testes Automatizados

O CyDrive inclui uma suíte de testes automatizados para validar todos os módulos:

```bash
# Executar todos os testes unitários e de integração
python -m unittest discover tests
```

---

## ❓ Perguntas Frequentes e Solução de Problemas (FAQ)

<details>
<summary><strong>P: Ao cópiar arquivos acima de 50 MB no Windows, recebo o erro "File size exceeds the limit allowed". Como resolver?</strong></summary>

O cliente WebDAV padrão do Windows limita transferências individuais a 50 MB de fábrica.  
Para remover esse limite, execute apenas uma vez no terminal:

```bash
python main.py fix-reg
```

*(Ou abra o PowerShell como Administrador, execute `Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\WebClient\Parameters" -Name "FileSizeLimitInBytes" -Value 4294967295 -Type DWord` e reinicie o serviço `WebClient`.)*
</details>

<details>
<summary><strong>P: O programa enche o HD/SSD do meu computador (unidade C:)?</strong></summary>

**Não, de forma alguma!** A arquitetura do CyDrive é baseada em **Zero-Disk Cloud Streaming**. Todos os seus arquivos ficam exclusivamente nos servidores do Telegram; o banco SQLite local armazena apenas metadados e IDs (0 byte de armazenamento de arquivos). Ao abrir ou reproduzir um arquivo, os dados são transmitidos em streaming sob demanda, e os buffers de upload são limpos imediatamente.
</details>

<details>
<summary><strong>P: Minha conta do Telegram pode ser banida por usar esta ferramenta?</strong></summary>

**Não.** O projeto utiliza o token oficial de bot do Telegram e a biblioteca padrão MTProto (Telethon), respeitando rigorosamente os limites de taxa da API (`FloodWait`).
</details>

<details>
<summary><strong>P: O que acontece se a internet cair durante um upload?</strong></summary>

O motor SQLite registra o estado de cada arquivo. Assim que a conexão for restabelecida, o processamento dos arquivos pendentes é retomado normalmente.
</details>

---

## 📁 Estrutura de Arquivos do Projeto

```text
CyDrive/
├── assets/                     # Banners, logotipos e capturas de tela
│   ├── banner.jpg
│   ├── logo.jpg
│   ├── web_dashboard.png
│   └── cli_preview.png
├── cydrive/
│   ├── __init__.py             # Metadados do pacote e versão
│   ├── cli.py                  # Interface de linha de comando colorida e tabela de status
│   ├── config.py               # Gerenciador de configuração, validação e assistente
│   ├── database.py             # Motor VFS hierárquico SQLite em modo WAL
│   ├── crypto.py               # Criptografia ponta a ponta AES-256-GCM
│   ├── chunker.py              # Divisão em partes para arquivos > 2 GB
│   ├── telegram_client.py      # Cliente assíncrono Telethon MTProto e controlador do bot
│   ├── watcher.py              # Monitoramento de eventos em tempo real e verificação de trava
│   ├── cache_manager.py        # Cache LRU inteligente sob demanda
│   ├── webdav_server.py        # Servidor WebDAV de unidade virtual
│   ├── web_ui/                 # Painel web cyberpunk
│   │   ├── app.py              # Servidor REST leve em aiohttp
│   │   ├── static/             # Estilos CSS e JavaScript interativo
│   │   └── templates/index.html# Template HTML responsivo do painel
│   └── platform/
│       ├── windows.py          # Ajuste de Registro e montador de unidade no Windows
│       └── linux_mac.py        # Montador nativo para Linux e macOS
├── tests/                      # Suíte de testes automatizados
│   ├── test_all_features.py
│   └── test_web_ui.py
├── main.py                     # Ponto de entrada principal da aplicação
├── tgdrive.py                  # Ponto de entrada compatível com versões anteriores
├── requirements.txt            # Dependências Python
├── config.example.json         # Arquivo de configuração de exemplo
├── .gitignore                  # Regras de arquivos ignorados pelo Git
├── LICENSE                     # Licença Open-Source MIT
├── README.md                   # Documentação em inglês
└── README.pt-BR.md             # Documentação em português do Brasil
```

---

## 🤝 Contribuições

Contribuições, relatos de bugs e sugestões de novos recursos são muito bem-vindos!
1. Faça um Fork do repositório.
2. Crie sua branch de funcionalidade (`git checkout -b feature/NovoRecurso`).
3. Faça o commit das alterações (`git commit -m 'feat: Add NovoRecurso'`).
4. Envie para a sua branch (`git push origin feature/NovoRecurso`).
5. Abra um Pull Request.

---

## 🛡️ Licença

Este projeto é distribuído sob a licença **MIT License**. Consulte o arquivo [`LICENSE`](LICENSE) para mais detalhes.

---

## 🌐 Créditos e Links

- **Autores Originais:** [Cynet Security Team](https://cynetx.ir) ([@thecynetx](https://github.com/thecynetx/CyDrive))
- **Repositório do Fork:** [https://github.com/marlonvaughan/CyDrive](https://github.com/marlonvaughan/CyDrive)
