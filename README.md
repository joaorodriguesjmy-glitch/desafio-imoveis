# Análise Exploratória de Dados: Imóveis para Aluguel

## Autor

- João Marcos Rodrigues Coelho

## 1. A Base Escolhida
Utilizámos a base `imoveis_aluguel.csv` (com 328 linhas e 9 colunas na versão original, guardada sem alterações na pasta `dados/`). O ficheiro reúne anúncios de imóveis para aluguel distribuídos por bairros e tipos de imóvel (`Casa`, `Apartamento` e `Kitnet`), contendo informações de localização, tipologia, quantidade de quartos, área em metros quadrados, indicação de imóvel mobiliado, aceitação de animais de estimação, valor do aluguel e valor do condomínio.

Escolhemos esta base porque representa um cenário prático do mercado imobiliário e reúne problemas propositais de qualidade de dados, como linhas duplicadas, variações de escrita em bairros e categorias, valores monetários em formato de texto, valores ausentes e registos fora do padrão. Isso permite exercitar limpeza de dados, estatística descritiva, visualização e teste de hipótese de ponta a ponta.

## 2. As Perguntas Investigadas
1. **Quais bairros apresentam os maiores e menores valores de aluguel e como se distribui a oferta entre eles?**
   Essa pergunta importa para quem busca imóvel ou avalia preços por região, ajudando a distinguir bairros de maior patamar de aluguel de opções mais acessíveis.
2. **Como variam o valor do aluguel, o condomínio e a área média entre os tipos de imóvel (`Casa`, `Apartamento` e `Kitnet`)?**
   Essa pergunta ajuda a comparar o custo mensal e o espaço oferecido por categoria, já que o valor do aluguel isolado nem sempre mostra o custo total com condomínio.
3. **Imóveis mobiliados possuem valor de aluguel diferente de imóveis não mobiliados?**
   Essa pergunta importa para apoiar decisões de precificação e locação, avaliando se ter mobília está associado a um aluguel maior de forma estatisticamente relevante.

## 3. Preparação dos Dados
Na etapa de limpeza em Python, mantivemos a base original intacta na pasta `dados/` e carregámos os dados por caminho relativo (`dados/imoveis_aluguel.csv`). Aplicámos os seguintes tratamentos:
- Remoção de 8 linhas exatamente duplicadas, reduzindo de 328 para 320 registos únicos.
- Padronização de categorias escritas de formas diferentes na coluna `bairro` (`"Ponta da Areia"` para `"Ponta d'Areia"` e `"Renascenca"` para `"Renascença"`) e na coluna `mobiliado` (`"sim"` para `"Sim"` e `"nao"` para `"Não"`).
- Conversão da coluna `aluguel` (armazenada como texto no formato `"R$ 4.570,00"`) para valor numérico decimal (`aluguel_valor`).
- Remoção de 2 registos inconsistentes com `quartos == 10` em imóveis compactos (`id_anuncio` 252 e 318), restando 318 linhas válidas na base limpa.
- Manutenção dos valores ausentes em `area_m2` (12 registos nulos na base limpa) e `condominio` (20 registos nulos na base limpa), evitando descartar informações válidas das demais colunas.

## 4. Análise, Estatística Descritiva e Visualizações
As análises foram desenvolvidas em Python usando `pandas` e `numpy` para limpeza, filtros e agrupamentos, `matplotlib` e `seaborn` para os gráficos, e `scipy.stats` para os testes estatísticos.

- **Por bairro:** **Ponta d'Areia** lidera com aluguel médio de R$ 3.160,42 e mediana de R$ 3.185,00 (48 imóveis, desvio padrão de R$ 1.211,90, variando de R$ 1.270,00 a R$ 6.130,00), seguido de perto por **Calhau** (média de R$ 3.138,75 e mediana de R$ 3.095,00, n = 32) e **Renascença** (média de R$ 2.960,26 e mediana de R$ 2.760,00, n = 38). Na outra ponta, os menores aluguéis médios aparecem em **Cohab** (R$ 1.332,68, n = 41), **Centro** (R$ 1.355,37, n = 41) e **Anil** (R$ 1.379,50, n = 40), com **Cohama** (R$ 1.960,51, n = 39) e **Turu** (R$ 1.580,51, n = 39) em faixas intermediárias.
- **Por tipo de imóvel:** **Casas** (n = 95) apresentam aluguel médio de R$ 2.334,74 (mediana de R$ 1.930,00, desvio padrão de R$ 1.174,87 e área média de 77,66 m²) e condomínio médio de R$ 0,00. **Apartamentos** (n = 168) têm aluguel médio de R$ 2.293,51 (mediana de R$ 2.015,00, desvio padrão de R$ 1.160,75 e área média de 81,38 m²), acrescidos de condomínio médio de R$ 369,55. Já as **Kitnets** (n = 55) têm aluguel médio de R$ 1.109,27 (mediana de R$ 970,00, desvio padrão de R$ 479,38 e área média de 31,15 m²), com condomínio médio de R$ 374,81.
- **Por status de mobília:** Imóveis mobiliados (`Sim`, n = 90) registram aluguel médio de R$ 2.479,67, mediana de R$ 2.145,00, desvio padrão de R$ 1.331,90 e intervalo interquartil (IQR) de R$ 1.717,50. Imóveis não mobiliados (`Não`, n = 228) registram aluguel médio de R$ 1.951,54, mediana de R$ 1.710,00, desvio padrão de R$ 1.063,61 e IQR de R$ 1.232,50.

Os três gráficos sintetizam esses padrões: o gráfico de barras por bairro evidencia o salto de preços nos bairros do topo em relação às demais regiões, o gráfico por tipo de imóvel destaca o menor custo base das kitnets e o contraste entre aluguel e condomínio, e o boxplot por mobília mostra mediana e dispersão mais elevadas nos imóveis mobiliados.

## 5. Teste de Hipótese
Comparamos o valor do aluguel (`aluguel_valor`) entre imóveis mobiliados (`Sim`) e não mobiliados (`Não`):
- **Hipótese nula ($H_0$):** Não há diferença no valor do aluguel entre imóveis mobiliados e não mobiliados.
- **Hipótese alternativa ($H_1$):** Há diferença no valor do aluguel entre imóveis mobiliados e não mobiliados.

Como os valores de aluguel apresentam assimetria nos dois grupos (teste de Shapiro-Wilk com $p < 0,001$ em ambos), calculámos tanto o **teste t de Welch** ($t = 3,3623$, **valor-p = 0,0010**) quanto o **teste de Mann-Whitney U** ($U = 12685,0$, **valor-p = 0,0010**).

Ao nível de significância de $5\%$ ($\alpha = 0,05$), ambos os valores-p são menores que $0,05$. Rejeitamos assim a hipótese nula e concluímos que a diferença encontrada tem baixíssima probabilidade de ser fruto do acaso, indicando que imóveis mobiliados tendem a ter aluguéis maiores.

## 6. Conclusões e Limitações
Os resultados mostram forte diferença de preços entre os bairros e indicam que imóveis mobiliados têm aluguel médio e mediano superiores aos não mobiliados. Mostram também que analisar apenas o valor do aluguel pode subestimar o gasto mensal em apartamentos e kitnets quando comparado a casas sem taxa de condomínio.

Como limitações, a base reúne anúncios sem série temporal longa nem detalhamento da qualidade ou quantidade da mobília, além de possuir dados ausentes em `area_m2` e `condominio`. Além disso, a comparação entre grupos não controla simultaneamente todas as outras variáveis do imóvel (como bairro, área e quantidade de quartos).

## 7. Reflexão
Fazer a limpeza e a análise em Python é muito mais rápido, auditável e reproduzível do que editar manualmente numa planilha, pois todas as regras ficam registradas no código e podem ser repetidas sobre a base original sem risco de perder o histórico.
