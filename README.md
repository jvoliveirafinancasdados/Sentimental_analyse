# Sentimento no atendimento

**Análise de texto · Python · Streamlit**

Como fazer uma primeira triagem de comentários em português e revisar a classificação de cada um? O protótipo aceita texto manual ou um CSV com a coluna `Tweet`.

## Como funciona

1. Traduz o comentário para inglês com deep-translator.
2. Calcula a polaridade com NLTK/VADER. O escore `compound` de 0,05 ou mais indica positivo. O escore de −0,05 ou menos indica negativo. Entre os limiares, a classe é neutra.
3. Para arquivos CSV, exibe uma tabela por comentário e a distribuição dos rótulos do lote. Falhas individuais podem aparecer como `Erro`.

## Evidência e limites

O [código do Streamlit](./sentimental%20analyses/main.py) permite conferir as regras de classificação e a saída por comentário. A tradução pode alterar a interpretação de gírias e ironia. A acurácia em português depende de validação em uma amostra rotulada.

## Rodar localmente

Com Python instalado, execute a partir da raiz do repositório:

```bash
python -m pip install -r "sentimental analyses/requerementes.txt"
python -m streamlit run "sentimental analyses/main.py"
```

A tradução e o download inicial dos recursos do NLTK exigem internet. Para testar, use comentários de exemplo que possam ser enviados ao serviço de tradução.

[Portfólio de João Victor Oliveira](https://github.com/jvoliveirafinancasdados)
