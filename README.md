# 📚 RAG com LangChain + Chroma (Busca Semântica em PDFs)

## 📌 Visão Geral

Este projeto implementa um sistema de **Retrieval-Augmented Generation (RAG)** para consulta inteligente em documentos PDF.

O pipeline segue a arquitetura clássica:

$$
RAG = Retriever(D, q) \rightarrow Contexto \rightarrow LLM(Contexto, q)
$$

Onde:

* (D): conjunto de documentos
* (q): query do usuário
* Retriever: busca semântica via embeddings
* LLM: modelo generativo condicionado ao contexto

---

## 🏗️ Arquitetura do Sistema

```
PDFs → Chunking → Embeddings → Vector DB (Chroma)
                                      ↓
                                 Similarity Search
                                      ↓
                                   Prompt
                                      ↓
                                     LLM
                                      ↓
                                  Resposta
```

---

## ⚙️ Tecnologias Utilizadas

* **LangChain** → Orquestração de LLMs
* **ChromaDB** → Banco vetorial
* **OpenAI Embeddings** → Representação semântica
* **ChatOpenAI** → Modelo generativo
* **Python 3.10+**

---

## 📂 Estrutura do Projeto

```
.
├── criar_db.py        # Pipeline de ingestão e vetorização
├── main.py            # Interface de consulta (CLI)
├── requeriments.txt   # Dependências
├── base/              # PDFs de entrada
└── data_base/         # Banco vetorial persistido
```

---

## 🚀 Pipeline de Ingestão

Arquivo: `criar_db.py`

### Etapas:

1. **Carregamento de documentos**

   * Loader: PyPDFDirectoryLoader

2. **Chunking**

   * Método: RecursiveCharacterTextSplitter
   * Parâmetros:

     * chunk_size = 2000
     * overlap = 500

3. **Vetorização**

   * Embeddings: OpenAI

4. **Persistência**

   * Banco: ChromaDB

Trecho relevante:


### Modelo formal:

$$
E = f_{embed}(chunk_i)
$$

$$
DB = {(chunk_i, E_i)}
$$

---

## 🔍 Pipeline de Consulta

Arquivo: `main.py`

### Fluxo:

1. Entrada do usuário
2. Geração de embedding da query
3. Busca por similaridade:
   $$
   sim(q, d_i) = cosine(E_q, E_i)
   $$
4. Filtragem por threshold:
   $$
   score \geq 0.7
   $$
5. Construção do contexto
6. Geração da resposta via LLM

Trecho relevante:


---

## 📊 Critério de Relevância

O sistema utiliza:

```python
k = 5
threshold = 0.7
```

### Interpretação:

* (k): número de documentos retornados
* threshold: corte de similaridade

Trade-off:

$$
Precisão \uparrow \Rightarrow Recall \downarrow
$$

---

## 🧪 Como Executar

### 1. Instalar dependências

```bash
pip install -r requeriments.txt
```

Arquivo:


---

### 2. Configurar variáveis de ambiente

Crie um `.env`:

```env
OPENAI_API_KEY=your_key_here
```

---

### 3. Adicionar PDFs

Coloque os arquivos em:

```
/base
```

---

### 4. Criar banco vetorial

```bash
python criar_db.py
```

---

### 5. Executar sistema

```bash
python main.py
```

---

## 🧠 Engenharia de Prompt

Template utilizado:

```
Responda a pergunta do usuário com base nas informações fornecidas.
Se não souber, diga explicitamente que não sabe.
```

### Observação crítica:

Este design reduz:

* hallucinations
* respostas fora de contexto

---

## ⚠️ Limitações Técnicas

1. Dependência de API externa (OpenAI)

2. Não há:

   * re-ranking avançado
   * compressão de contexto
   * multi-query retrieval

3. Sensível a:

$$
Qualidade_{resposta} \propto Qualidade_{chunking}
$$

---

## 🔒 Segurança

Riscos principais em RAG:

* Prompt Injection
* Data Leakage

Mitigações recomendadas:

* Sanitização de input
* Limitação de contexto
* Logging de queries

---

## 📈 Melhorias Futuras

### 🔬 Nível acadêmico / produção

* Hybrid Search (BM25 + embeddings)
* Re-ranking com Cross-Encoder
* Chunking semântico (SentenceTransformers)
* Metadata filtering
* Cache de embeddings

### ⚙️ Nível engenharia

* CLI estruturada (argparse / typer)
* Testes automatizados
* Pipeline incremental (evitar rebuild completo)
* Observabilidade (LangSmith / OpenTelemetry)

---

## 📚 Referências

* Lewis et al., 2020 — Retrieval-Augmented Generation for Knowledge-Intensive NLP
* OpenAI Embeddings API
* LangChain Documentation
* ChromaDB Documentation


