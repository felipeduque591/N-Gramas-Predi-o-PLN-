# N-Gramas-Predição

Trabalho prático de Processamento de Linguagem Natural da UFES sobre previsão da próxima palavra em português com trigramas e extração de entidades em decisões judiciais com modelos de linguagem.

# Processamento de Linguagem Natural em português

**Universidade Federal do Espírito Santo (UFES) · Tópicos Especiais em Informática II · Trabalho Prático 2**

Ao digitar `Eu gosto`, o modelo sugere `de | muito | do`. Ao acrescentar `de`, as sugestões passam a ser `comprar | fazer | ver`. Essa interação é o objetivo da primeira etapa do trabalho, que adapta o modelo de n-gramas desenvolvido em aula para prever a próxima palavra em português.

A segunda etapa do trabalho propõe usar modelos de linguagem *instruct* e exemplos no prompt (*few-shot*) para extrair o número do processo, o nome do réu e a duração da pena em decisões judiciais. As instruções e os resultados abaixo correspondem à **Etapa 1**.

## Executar no Google Colab

1. No [Google Colab](https://colab.research.google.com/), selecione **Arquivo → Abrir notebook → GitHub**, cole o endereço deste repositório e abra `PLN_Etapa_1_N_Gramas.ipynb`.
2. Execute as células em ordem. O notebook baixa as três fontes do Hugging Face, gera o arquivo `Corpus_Preparado.txt` e conta os n-gramas. Na execução registrada, o carregamento dos corpus levou cerca de **13 minutos**.
3. Na última célula, digite o início de uma frase. A cada rodada, acrescente a palavra ou o trecho que desejar e pressione Enter para receber três novas sugestões. Para encerrar, digite `#` sozinho.

## De onde vêm os textos?

Usamos três coleções para reunir avaliações de consumidores, frases do cotidiano e notícias. A tabela mostra o número de **ocorrências de palavras após o pré-processamento**. Cada repetição de uma palavra entra na contagem.

| Corpus | Origem e conteúdo usado | Palavras | Fonte |
| --- | --- | ---: | --- |
| **B2W-Reviews01** | Avaliações de produtos publicadas por clientes da Americanas.com entre janeiro e maio de 2018. Usamos o comentário do consumidor, no campo `review_text`. | 2.919.982 | [B2W Digital](https://github.com/americanas-tech/b2w-reviews01) · [Hugging Face](https://huggingface.co/datasets/ruanchaves/b2w-reviews01) |
| **SemFence PT-BR Sentences** | Coletânea de frases para leitura em voz alta, organizada pela SemFence (Gustavo Toledo). Inclui contribuições do Mozilla Common Voice, frases geradas por modelo de linguagem e frases montadas a partir de padrões. Usamos o campo `text`. | 115.186 | [Hugging Face](https://huggingface.co/datasets/semfence/ptbr-sentences) |
| **XL-Sum** | Coleção multilíngue de notícias e resumos da BBC. Selecionamos a coleção em português e usamos o corpo das notícias, no campo `text`. | 41.461.529 | [Hugging Face](https://huggingface.co/datasets/csebuetnlp/xlsum) · [Artigo do XL-Sum](https://aclanthology.org/2021.findings-acl.413/) |
| **Total** | **Três fontes completas em português** | **44.496.697** | |

Mantivemos o volume original de cada fonte. Com isso, o **XL-Sum representa 93,2%** das palavras usadas no treino. Essa proporção ajuda a interpretar as sugestões, pois expressões frequentes no jornalismo podem ter mais peso mesmo quando a frase começa em tom de conversa.

## Como a previsão funciona

O NLTK divide os textos em sentenças e palavras. O notebook converte as palavras para minúsculas, preserva os acentos e marca o início e o fim de cada sentença com `<s>` e `</s>`. Como no código de aula, palavras que ocorrem uma única vez recebem a marca `<DES>`.

O modelo conta **unigramas, bigramas e trigramas**. Para prever o que vem depois de `Eu gosto de`, por exemplo, ele procura sequências que começam com `gosto de` e calcula as probabilidades das continuações com **suavização de Laplace**. Quando falta uma continuação observada para esse par, consulta os bigramas que começam com `de`. Se também faltar uma continuação nesse contexto, a interface informa que não há sugestões.

## Exemplo de uma execução

| Frase digitada até o momento | Sugestões exibidas |
| --- | --- |
| Eu | não \| acho \| estava |
| Eu gosto | de \| muito \| do |
| Eu gosto de | comprar \| fazer \| ver |
| Eu gosto de comprar | e \| o \| uma |
| Eu gosto de comprar uma | casa \| arma \| passagem |
| Eu gosto de comprar uma arma | de \| nuclear \| e |

Na última rodada, `nuclear` é uma continuação plausível para `uma arma`, embora soe menos natural quando se lê a frase inteira. O trigrama considera apenas as duas palavras anteriores para fazer a previsão.
