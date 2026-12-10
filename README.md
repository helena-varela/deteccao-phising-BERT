# Detecção de Phishing Direcionado a Idosos via Embeddings Contextuais com BERT

Repositório do experimento computacional desenvolvido no âmbito da pesquisa realizada no **Instituto Metrópole Digital (IMD/UFRN)** por Aiza Louana Dantas de Oliveira, Davi Wagner de Lima Hoffmann, Luccas Melo de Andrade e Maria Helena Varela K. Guanaes.

Este projeto implementa e avalia modelos de Processamento de Linguagem Natural (PLN) baseados na arquitetura **BERT** (`neuralmind/bert-base-portuguese-cased`) para a classificação de mensagens reais de phishing em português extraídas do **Catálogo de Fraudes do CAIS/RNP**.

---

## 📁 Estrutura do Repositório

```text
detececao-phising-BERT/
├── experimento_phishing_idosos_bert_cais_executado.ipynb   # Notebook principal com código e saídas executadas
├── dados/
│   ├── cais_bruto.jsonl                                    # Registros brutos coletados do CAIS/RNP
│   └── revisao_anotacao.csv                                # Amostra estratificada para revisão humana
└── resultados/
    ├── figuras/                                            # Gráficos gerados (PNG 300 dpi e PDF)
    ├── tabelas/                                            # Métricas e relatórios (CSV e LaTeX)
    ├── atribuicoes_tokens.html                             # Visualização de interpretabilidade (importância dos tokens)
    └── resumo_experimento.json                             # Consolidação estruturada das métricas e configurações
```

---

## 📋 Visão Geral e Recorte Experimental

O desenho completo da pesquisa prevê a integração de três fontes de dados, sendo que nesta etapa experimental utiliza-se exclusivamente a base pública do CAIS/RNP:

| Fonte prevista no artigo | Situação nesta execução |
| :--- | :--- |
| **Catálogo de Fraudes do CAIS/RNP** | ✅ Coletado automaticamente via scraping controlado (`dados/cais_bruto.jsonl`). |
| **Comunicações legítimas** (bancos, INSS, varejo) | ❌ Ainda não coletadas (ausência de classe legítima nesta etapa). |
| **Mensagens doadas por voluntários idosos** | ❌ Indisponíveis (teste externo substituído por divisão temporal dos dados). |

### Redefinição da Tarefa de Classificação
Em uma coleta preliminar de 2.769 fraudes, apenas 3 registros mencionavam explicitamente termos relacionados ao público idoso (INSS, aposentadoria, pensão ou empréstimo consignado). Devido à escassez de exemplos para treinar uma classificação binária ("idosos × genérico"), a arquitetura multi-cabeça (multi-task) proposta no artigo foi adaptada da seguinte forma:
1. **Cabeça de Tema (Multiclasse):** Classifica o tema principal do golpe a partir de 7 categorias consolidadas (*Fraude bancária*, *Falso alerta de segurança*, *Cobrança indevida*, *Prêmio ou sorteio*, *Recadastramento e benefícios*, *Entrega de encomenda* e *Outros*)
2. **Cabeça de Gatilhos Persuasivos (Multirrótulo):** Detecta os cinco princípios de persuasão unificados por Ferreira et al. (2015): *Autoridade*, *Prova social*, *Afinidade/similaridade/engano*, *Compromisso/reciprocidade/consistência* e *Distração*.
3. **Indicador de Público Idoso:** Medido de forma exploratória (sem treino) para quantificar a incidência de termos previdenciários no catálogo.

> ⚠️ **Nota sobre os rótulos:** Os rótulos presentes nesta versão são preliminares (gerados automaticamente a partir dos metadados dos analistas do CAIS para temas e de léxico em português para gatilhos). O arquivo `dados/revisao_anotacao.csv` contém a amostra estratificada exportada para validação manual e cálculo de concordância ($\kappa$ de Cohen).

---

## ⚙️ Pipeline do Experimento

O notebook `experimento_phishing_idosos_bert_cais_executado.ipynb` executa sequencialmente as seguintes etapas:

1. **Configuração e Reprodutibilidade:** Centralização de hiperparâmetros na dataclass `Config` (`seed=42`) com suporte a GPU (T4 no Google Colab).
2. **Coleta Automatizada (CAIS/RNP):** Extração de mensagens transcritas de `catalogodefraudes.rnp.br` com cache local e controle de intervalo entre requisições.
3. **Limpeza de Artefatos:** Remoção do cabeçalho padrão de aviso do CAIS (`!!! ATENCAO !!!`) e conversão de placeholders originais para evitar vazamento de características da fonte.
4. **Pré-anotação e Amostragem:** Atribuição automática de temas/gatilhos e geração da amostra estratificada (`dados/revisao_anotacao.csv`).
5. **Pseudonimização (LGPD):** Substituição de dados sensíveis (CPF, CNPJ, e-mails, URLs, telefones, contas bancárias, valores e nomes próprios após saudações) via **HMAC-SHA256** com chave secreta (`PSEUDONYM_KEY`), convertidos em marcadores genéricos (`[URL]`, `[CPF]`, `[VALOR]`, etc.) na entrada do modelo.
6. **Deduplicação Exata e Aproximada:** Ordenação cronológica e agrupamento de campanhas semelhantes via TF-IDF de n-gramas de caracteres (3 a 5) e similaridade do cosseno ($\ge 0.90$), preservando apenas a ocorrência mais antiga de cada campanha para evitar *data leakage* na avaliação temporal.
7. **Modelagem, Avaliação e Interpretabilidade:** Treinamento e comparação de baselines (Regras, TF-IDF + SVM, Embeddings congelados, DistilBERT e BERT Base multi-cabeça) com divisão temporal, análise de latência, testes de robustez e exportação de atribuições de tokens (`resultados/atribuicoes_tokens.html`) e métricas (`resultados/resumo_experimento.json`).

---

## 🛠️ Requisitos e Execução

### Instalação das Dependências
```bash
pip install "transformers>=4.40" scikit-learn seaborn beautifulsoup4 tqdm torch pandas matplotlib scipy requests
```

### Como Reproduzir
1. Abra `experimento_phishing_idosos_bert_cais_executado.ipynb` no **Google Colab** (recomendado ativar aceleração por hardware: *Ambiente de execução → Alterar o tipo → T4 GPU*) ou em ambiente Jupyter local.
2. *(Opcional)* Defina a variável de ambiente `PSEUDONYM_KEY` caso deseje utilizar uma chave criptográfica própria para a pseudonimização LGPD.
3. *(Opcional)* Caso execute no Colab e deseje salvar os artefatos diretamente no Google Drive, altere `use_drive: bool = True` na classe `Config`.
4. Execute as células sequencialmente para regenerar os artefatos em `dados/` e `resultados/`.

---

## 📄 Nota sobre Uso de Dados

Para reproduções em larga escala utilizando a integralidade histórica do Catálogo de Fraudes em vez de amostragem via web, recomenda-se solicitar a base diretamente à equipe do **CAIS/RNP** (`cais@cais.rnp.br`).
