# 🛒 Instacard — Análise de Recompras e Produtos Esquecidos

## 🎯 Objetivo do Projeto

O projeto **Instacard** tem como objetivo analisar o comportamento de compra dos clientes e identificar padrões de recompra a partir dos dados de pedidos e produtos.  

Além da análise exploratória, foi desenvolvida uma função que simula um sistema de recomendação simples, capaz de lembrar o cliente de produtos frequentemente adquiridos, mas esquecidos nas compras mais recentes.  

Essa proposta demonstra como a análise de dados pode apoiar estratégias de **retenção de clientes**, **personalização da experiência** e **aumento do ticket médio**, mesmo sem o uso de modelos de Machine Learning.

---

## 📊 Contexto e Dados

O conjunto de dados foi inspirado na base pública do **Instacart Market Basket Analysis**, contendo informações sobre:
- pedidos realizados,  
- produtos disponíveis,  
- categorias e departamentos,  
- histórico de compras de cada cliente.  

Esses dados permitiram estudar o comportamento de consumo e identificar tendências de recompra entre os usuários.

---

## 🧮 Etapas Realizadas

1. **Carregamento e inspeção dos dados**  
   - Leitura dos arquivos de pedidos, produtos e categorias.  
   - Verificação de valores ausentes e duplicados.  
   - Ajustes de nomenclatura e tipos de dados.

2. **Limpeza e preparação**  
   - Exclusão de colunas não relevantes.  
   - Combinação das bases de pedidos e produtos em um único conjunto consolidado.  
   - Padronização de nomes de produtos e categorias.

3. **Análise Exploratória (EDA)**  
   - Identificação dos produtos mais vendidos.  
   - Análise dos departamentos e categorias com maior volume de vendas.  
   - Estudo da frequência de recompra por cliente e produto.  
   - Criação de gráficos para visualizar padrões de consumo e concentração de vendas.

4. **Identificação de Produtos Esquecidos**  
   - Desenvolvimento de uma função que analisa o histórico de compras de cada cliente.  
   - A função destaca produtos que o cliente comprava com frequência, mas deixou de adquirir recentemente.  
   - O resultado é uma lista personalizada de itens “lembrados”, que podem ser sugeridos automaticamente.

---

## 📈 Principais Descobertas

- A maior parte dos clientes tende a repetir produtos de compras anteriores.  
- As categorias de **frutas, bebidas, laticínios e produtos de limpeza** concentram os itens mais recorrentes.  
- Muitos clientes seguem um padrão de compra semanal, indicando hábitos bem definidos.  
- A simulação de recomendação reforça o potencial de estratégias baseadas em **recompra automatizada**.

---

## 🧩 Conclusão

O projeto **Instacard** demonstrou como é possível extrair insights valiosos sobre o comportamento de compra dos consumidores por meio de análise exploratória de dados.  

A função criada reforça a importância da **personalização** e do **monitoramento de padrões de consumo**, oferecendo um modelo inicial para sistemas de recomendação simples e eficazes.  

Mesmo sem o uso de Machine Learning, o projeto mostra como a combinação de **Python e análise de dados** pode gerar soluções práticas para negócios digitais e e-commerce.

---

## 📚 Bibliotecas Utilizadas

- **pandas** — manipulação e tratamento de dados  
- **numpy** — operações matemáticas e vetoriais  
- **matplotlib** e **seaborn** — visualizações e gráficos  
- **tqdm** — acompanhamento de progresso  
- **warnings** — controle de alertas  

---

## ⚙️ Estrutura do Projeto

# 🛒 Instacard — Análise de Recompras e Produtos Esquecidos

## 🎯 Objetivo do Projeto

O projeto **Instacard** tem como objetivo analisar o comportamento de compra dos clientes e identificar padrões de recompra a partir dos dados de pedidos e produtos.  

Além da análise exploratória, foi desenvolvida uma função que simula um sistema de recomendação simples, capaz de lembrar o cliente de produtos frequentemente adquiridos, mas esquecidos nas compras mais recentes.  

Essa proposta demonstra como a análise de dados pode apoiar estratégias de **retenção de clientes**, **personalização da experiência** e **aumento do ticket médio**, mesmo sem o uso de modelos de Machine Learning.

---

## 📊 Contexto e Dados

O conjunto de dados foi inspirado na base pública do **Instacart Market Basket Analysis**, contendo informações sobre:
- pedidos realizados,  
- produtos disponíveis,  
- categorias e departamentos,  
- histórico de compras de cada cliente.  

Esses dados permitiram estudar o comportamento de consumo e identificar tendências de recompra entre os usuários.

---

## 🧮 Etapas Realizadas

1. **Carregamento e inspeção dos dados**  
   - Leitura dos arquivos de pedidos, produtos e categorias.  
   - Verificação de valores ausentes e duplicados.  
   - Ajustes de nomenclatura e tipos de dados.

2. **Limpeza e preparação**  
   - Exclusão de colunas não relevantes.  
   - Combinação das bases de pedidos e produtos em um único conjunto consolidado.  
   - Padronização de nomes de produtos e categorias.

3. **Análise Exploratória (EDA)**  
   - Identificação dos produtos mais vendidos.  
   - Análise dos departamentos e categorias com maior volume de vendas.  
   - Estudo da frequência de recompra por cliente e produto.  
   - Criação de gráficos para visualizar padrões de consumo e concentração de vendas.

4. **Identificação de Produtos Esquecidos**  
   - Desenvolvimento de uma função que analisa o histórico de compras de cada cliente.  
   - A função destaca produtos que o cliente comprava com frequência, mas deixou de adquirir recentemente.  
   - O resultado é uma lista personalizada de itens “lembrados”, que podem ser sugeridos automaticamente.

---

## 📈 Principais Descobertas

- A maior parte dos clientes tende a repetir produtos de compras anteriores.  
- As categorias de **frutas, bebidas, laticínios e produtos de limpeza** concentram os itens mais recorrentes.  
- Muitos clientes seguem um padrão de compra semanal, indicando hábitos bem definidos.  
- A simulação de recomendação reforça o potencial de estratégias baseadas em **recompra automatizada**.

---

## 🧩 Conclusão

O projeto **Instacard** demonstrou como é possível extrair insights valiosos sobre o comportamento de compra dos consumidores por meio de análise exploratória de dados.  

A função criada reforça a importância da **personalização** e do **monitoramento de padrões de consumo**, oferecendo um modelo inicial para sistemas de recomendação simples e eficazes.  

Mesmo sem o uso de Machine Learning, o projeto mostra como a combinação de **Python e análise de dados** pode gerar soluções práticas para negócios digitais e e-commerce.

---

## 📚 Bibliotecas Utilizadas

- **pandas** — manipulação e tratamento de dados  
- **numpy** — operações matemáticas e vetoriais  
- **matplotlib** e **seaborn** — visualizações e gráficos  
- **tqdm** — acompanhamento de progresso  
- **warnings** — controle de alertas  

---
## 👨‍💻 Autor

**Carlos Eduardo Rosa**  
📍 Florianópolis - SC  
📚 Cientista de Dados em formação  
🔗 [GitHub: carlosedu7919](https://github.com/carlosedu7919)


