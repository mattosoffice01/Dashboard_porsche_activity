# Dashboard de Vendas — Porsche

Dashboard interativa em HTML (arquivo único) publicada via GitHub Pages para análise comercial da base sanitizada de vendas da Porsche (100 registros).

## 🔗 Acesso ao Projeto
- **Dashboard publicada (GitHub Pages):** https://mattosoffice01.github.io/Dashboard_porsche_activity/
- **Repositório:** https://github.com/mattosoffice01/Dashboard_porsche_activity

## 🎯 Perguntas de Negócio Respondidas pela Dashboard
A partir da estrutura gerada para a análise da base de 100 vendas, a dashboard responde a três frentes principais de negócio:

1. **[Qual o desempenho de vendas e faturamento por modelo Porsche?]**  
   *Por que importa:* Permite identificar os veículos de maior saída e maior peso na receita total.
2. **[Como as vendas e receitas se comportam ao longo dos anos / por localidade?]**  
   *Por que importa:* Ajuda a visualizar tendências temporais ou concentração geográfica da demanda.
3. **[Qual a distribuição das vendas por método de pagamento?]**  
   *Por que importa:* Apoia o entendimento do perfil financeiro e preferência de compra dos clientes.

## 🧹 Tratamento da Base de Dados
- Utilização da planilha base sanitizada da Porsche contendo 100 registros de vendas.
- Uso exclusivo das colunas tratadas/sanitizadas, mantendo os campos numéricos (preço e ano) estruturados para leitura correta nos gráficos e indicadores de topo.

## 🤖 Ferramenta Utilizada e Processo de Construção
- **Abordagem:** Geração direta da dashboard interativa em HTML em arquivo único (sem modificações manuais posteriores na estrutura de negócio sugerida pela IA).
- **Prompt utilizado:**  
  > [# PROMPT — Porsche Sales Intelligence Dashboard

Atue como um desenvolvedor especialista em Business Intelligence, análise de dados, HTML, CSS e JavaScript, com experiência em criação de dashboards executivas e interfaces de alto padrão.

Desenvolva uma dashboard interativa de análise comercial utilizando como fonte de dados a planilha Excel disponibilizada: **Planilha base Porsche (Sanitizada)**.

## 1. Identidade visual e UI/UX

Utilize como referência visual o site oficial da Porsche Brasil:

https://www.porsche.com/brazil/pt/

A interface deve transmitir:
- Elegância e sofisticação.
- Minimalismo e refinamento.
- Identidade visual premium.
- Tipografia moderna e sofisticada.
- Fundo predominantemente escuro.
- Detalhes em vermelho, cinza e tons metálicos.
- Gráficos limpos e de fácil interpretação.

A dashboard deve ter aparência de um produto corporativo profissional, evitando excesso de informações e elementos visuais desnecessários.

## 2. Filtros interativos

Disponibilize os seguintes filtros:

- Porsche Model: seleção dos modelos de veículos.
- Model Year: ano-modelo dos veículos.
- City: cidade da venda.
- Pay Method: forma de pagamento.
- Período: data inicial e data final das vendas.

Todos os filtros devem atualizar simultaneamente os indicadores, gráficos, tabelas e insights.

## 3. Perguntas de negócio

A dashboard deve responder às seguintes perguntas:

**Pergunta 1 — Quais são os principais modelos de carros vendidos por cidade?**

Desenvolva gráficos que permitam identificar os modelos Porsche com maior volume de vendas em cada cidade.

**Pergunta 2 — Qual é o ano-modelo de carro que mais saiu em determinado período?**

Desenvolva uma análise de distribuição de vendas por Model Year, permitindo identificar os anos-modelo de maior recorrência.

**Pergunta 3 — Como estão distribuídas as vendas por State?**

Desenvolva uma análise geográfica que apresente:
- Quantidade de veículos vendidos por estado.
- Faturamento por estado.
- Ranking dos estados com maior volume comercial.
- Identificação do estado líder em vendas.

## 4. Indicadores de desempenho (KPIs)

Apresente os seguintes indicadores na parte superior da dashboard:

- Total de unidades vendidas.
- Faturamento total.
- Ticket médio.
- Modelo Porsche mais vendido.

Os KPIs devem responder dinamicamente aos filtros selecionados.

## 5. Gráficos e visualizações

Desenvolva as seguintes visualizações:

1. Modelos mais vendidos por cidade.
2. Distribuição de vendas por Model Year.
3. Distribuição das formas de pagamento.
4. Ranking de vendas por State.
5. Evolução mensal das vendas ao longo do tempo.

No gráfico de evolução, apresente:
- Quantidade de unidades vendidas por mês.
- Faturamento mensal.
- Linha temporal cronológica.
- Valores detalhados em tooltips.
- Atualização conforme os filtros selecionados.

## 6. Insights de negócio

Crie uma seção de Business Insights que interprete automaticamente os dados filtrados.

Os insights devem identificar:
- Modelo mais vendido.
- Ano-modelo com maior volume.
- Estado com maior quantidade de vendas.
- Forma de pagamento mais utilizada.
- Período abrangido pelos registros válidos.
- Cobertura dos dados utilizados na análise.

Evite informações genéricas. Os insights devem ser calculados a partir dos dados reais da planilha.

## 7. Requisitos técnicos

Desenvolva a solução utilizando:

- HTML5 para estruturação.
- CSS3 para estilização e responsividade.
- JavaScript para regras de negócio e interatividade.
- Chart.js para construção dos gráficos.

Requisitos adicionais:
- Dashboard responsiva.
- Filtros funcionais.
- Gráficos dinâmicos.
- Cálculos automatizados.
- Tratamento de datas inválidas.
- Código organizado e de fácil manutenção.
- Dados da planilha incorporados à aplicação.

## 8. Resultado esperado

Entregue uma dashboard completa, funcional e visualmente refinada, com foco em análise comercial e inteligência de negócios.

O resultado deve permitir que um gestor identifique rapidamente padrões de vendas, modelos de maior saída, diferenças regionais e evolução do desempenho comercial da Porsche.

Priorize a experiência do usuário, a clareza das informações e a qualidade visual da apresentação.].

## 🖼️ Evidências de Funcionamento
![Evidência do funcionamento do dashboard](./Evidência_do_funcionamento_do_dashboard.jpg)
