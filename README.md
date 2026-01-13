# Sistema de Recomendação por Imagens (Visual Search)

Este projeto implementa um sistema de recomendação baseado em conteúdo (Content-Based Image Retrieval - CBIR). O objetivo é recomendar produtos similares visualmente (mesma cor, formato, textura) a partir de uma imagem de entrada, sem utilizar metadados de texto.

## 🚀 Tecnologias Utilizadas
* **Python**
* **TensorFlow / Keras**
* **ResNet / Big Transfer (BiT)** (Modelo de Deep Learning pré-treinado)
* **Scikit-Learn** (Algoritmo k-Nearest Neighbors para busca de similaridade)
* **Matplotlib** (Visualização dos resultados)

## 🎯 Como Funciona
1.  **Extração de Características:** Utilizamos uma rede neural (BiT) para extrair vetores de características (embeddings) das imagens.
2.  **Cálculo de Distância:** Calculamos a distância Euclidiana entre os vetores das imagens.
3.  **Recomendação:** O sistema retorna as imagens com menor distância (maior similaridade visual) em relação à imagem de busca.

## 📊 Exemplo de Resultado
No teste realizado, o sistema recebeu a imagem de um **Mouse Gamer** e retornou corretamente outros mouses com design similar, ignorando outros objetos (como relógios ou sapatos) presentes no banco de dados.

---
*Projeto desenvolvido como parte do desafio de Machine Learning.*
