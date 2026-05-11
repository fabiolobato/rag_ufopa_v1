# Assistente de IA Universitário (RAG Local)

Este é um sistema de Inteligência Artificial baseado em **RAG (Retrieval-Augmented Generation)** desenvolvido para tirar dúvidas de alunos com base em documentos PDF oficiais da universidade. Todo o processamento é feito **totalmente local**, garantindo privacidade absoluta e custo zero com APIs externas.

---

## Tecnologias Utilizadas
- **Ollama**: Motor para rodar modelos de IA no Linux.
- **Gemma 3 (12b)**: Modelo de linguagem (LLM) para geração de respostas.
- **Nomic Embed Text**: Modelo especializado para criação de embeddings (vetores).
- **BAAI/bge-reranker-v2-m3**: Modelo de cross-encoder para re-rankeamento (baixado via HuggingFace).
- **LangChain**: Integração entre documentos e modelo.
- **Chainlit**: Interface web interativa.
- **ChromaDB**: Banco de dados vetorial de alta performance.

---

## Configuração do Ambiente (Linux)

### 1. Instalar o Ollama
No Linux, você pode instalar o Ollama rapidamente com o comando oficial:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```
Após a instalação, certifique-se de que o serviço está rodando:
```bash
sudo systemctl status ollama
```

### 2. Baixar os Modelos
Você precisará do modelo de chat e do modelo de embeddings:
```bash
# Modelo de Chat
ollama pull gemma3:12b

# Modelo de Embeddings
ollama pull nomic-embed-text-v2-moe
```

---

## Instalação do Projeto
Siga os passos abaixo no seu terminal Linux:


### 1. Criar e Ativar Ambiente Virtual (VENV)
```bash
python3 -m venv venv_rag
source venv_rag/bin/activate
```

### 2. Instalar Dependências
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Fluxo de Uso

### 1. Ingestão de Documentos
Coloque seus PDFs na pasta `data/` e processe-os:
```bash
python3 ingest.py
```
*Sempre que mudar os arquivos da pasta data/, execute este comando para sincronizar a base.*

### 2. Executar a Aplicação
Importante verificar qual porta não está sendo usada na máquina para rodar a aplicação. Nesse exemplo usarei a 8088.

#### 2.1 Executar a Aplicação LocalHost
Inicie a interface:
```bash
chainlit run app.py --port 8088
```
A aplicação ficará disponível em `http://localhost:8088`.

#### 2.2 Executar a Aplicação em Rede Local
```bash
chainlit run app.py --host 0.0.0.0 --port 8088
```
A aplicação ficará disponível em `http://<IP_DO_SEU_SERVIDOR>:8088/` (substitua pelo IP real da máquina na sua rede).

### 3. Parar o Serviço
Feche o navegador, se for localhost
```bash
Ctrl + C # Parar o chainlit
fuser -k 8088/tcp  # Para matar o processo na porta 8088
ollama ps  # Para listar os modelos que estão rodando
ollama stop gemma4:31b  # Para parar o modelo de chat (nem sempre necessário, as vezes ele para sozinho)
ollama stop nomic-embed-text-v2-moe  # Para parar o modelo de embeddings (nem sempre necessário, as vezes ele para sozinho)
ollama ps # Verificar se parou os modelos
```
