<!-- Cabeçalho animado (onda) gerado pelo capsule-render -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:238636,100:2ea043&height=190&section=header&text=Renan%20Machado&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Analista%20de%20Dados%20%C2%B7%20Python%20%C2%B7%20SQL%20%C2%B7%20AWS&descAlignY=56&descSize=18&animation=fadeIn" alt="Renan Machado — Analista de Dados, Python, SQL, AWS" width="100%">
</p>

<!-- Texto digitando -->
<p align="center">
  <a href="https://rmachado01.github.io/RMachado01/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=900&color=2EA043&center=true&vCenter=true&width=760&lines=Analista+de+dados+com+Python+e+SQL;Pipelines+de+dados+com+pandas+e+Amazon+S3;Automa%C3%A7%C3%A3o%2C+Power+BI+e+modelos+preditivos;Estudando+para+AWS+Cloud+Practitioner" alt="Analista de dados com Python e SQL">
  </a>
</p>

<p align="center">
  <a href="https://rmachado01.github.io/RMachado01/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-238636?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/renan-machado-rhm"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://komarev.com/ghpvc/?username=RMachado01&style=for-the-badge&color=238636&label=VISITAS" alt="Visitas ao perfil">
</p>

---

### Sobre mim

Sou analista de dados, formado em Análise e Desenvolvimento de Sistemas. No trabalho cuido dos dados de uma central de segurança do setor bancário: automações em Python ligadas a bancos SQL Server e APIs, modelos preditivos e indicadores em Power BI. Um processo que levava 8 horas hoje roda em uns 20 minutos, e são 10 indicadores usados pela coordenação e pela gerência.

Estou estudando para a AWS Certified Cloud Practitioner (CLF-C02) e procurando vaga em dados: análise, engenharia de dados júnior ou BI.

### Projetos

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/RMachado01/detector-fraude-cartao">Detector de fraude em cartão</a></h4>
      Regras com pontuação para flagrar fraude em cartão, sem caixa-preta: cada alerta sai com o motivo escrito. Dados sintéticos gerados por código, 147 alertas com 88% de precisão e 57% das fraudes pegas. Baixar o limite pega mais fraude, mas os alertas à toa pulam de 17 para 280.<br><br>
      <a href="https://github.com/RMachado01/detector-fraude-cartao"><img src="https://raw.githubusercontent.com/RMachado01/detector-fraude-cartao/main/outputs/resultado.png" width="100%" alt="Precisão, recall e distribuição de pontos do detector de fraude"></a><br><br>
      <img src="https://skillicons.dev/icons?i=python" height="32" alt="Python"><br>
      <sub>pandas · regras de negócio · pytest</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/RMachado01/indicadores-bcb-aws">Indicadores do Banco Central no AWS S3</a></h4>
      Baixa Selic, IPCA e dólar da API do Banco Central, guarda o dado bruto e o tratado (em Parquet) num bucket do S3 e gera um relatório de juro real que se atualiza todo mês. Os testes usam um S3 simulado.<br><br>
      <a href="https://github.com/RMachado01/indicadores-bcb-aws"><img src="docs/assets/indicadores.png" width="100%" alt="Gráfico de Selic, IPCA, juro real e dólar gerado pelo pipeline"></a><br><br>
      <img src="https://skillicons.dev/icons?i=python,aws,githubactions" height="32" alt="Python, AWS, GitHub Actions"><br>
      <sub>pandas · boto3 · Parquet · Athena · pytest</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/RMachado01/IA_PREVISAO-DE-SCORE">Previsão de Score de Crédito</a></h4>
      Classifica o score de 12.500 clientes em Good, Standard ou Poor. Separando treino e teste por cliente, a acurácia cai de 81% para 68,1%, e é esse o número que vale para clientes que o modelo nunca viu. O baseline fica em 53,3%.<br><br>
      <a href="https://github.com/RMachado01/IA_PREVISAO-DE-SCORE"><img src="docs/assets/score.png" width="100%" alt="Matriz de confusão do modelo de score"></a><br><br>
      <img src="https://skillicons.dev/icons?i=python" height="32" alt="Python"><br>
      <sub>pandas · scikit-learn · Random Forest · KNN</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/RMachado01/Analise-de-Cancelamentos">Análise de Cancelamentos</a></h4>
      O que leva 880 mil clientes a cancelar e quanto a taxa cai se a empresa mexer no que controla (contrato, atendimento e cobrança): de 56,7% para 18,4%.<br><br>
      <a href="https://github.com/RMachado01/Analise-de-Cancelamentos"><img src="docs/assets/cancelamentos.png" width="100%" alt="Taxa de cancelamento por fator"></a><br><br>
      <img src="https://skillicons.dev/icons?i=python" height="32" alt="Python"><br>
      <sub>pandas · matplotlib · Jupyter</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/RMachado01/analise-sql-voos">Atrasos de voos em SQL</a></h4>
      Dez consultas sobre 336 mil voos: atraso por companhia, melhor horário para voar, efeito do clima e tendência mensal. Usa JOIN, subconsulta, CTE e funções de janela, e roda igual no DuckDB e no SQLite.<br><br>
      <sub>SQL · DuckDB · SQLite · pytest</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Outros</h4>
      <a href="https://github.com/RMachado01/gov-gastos-viagens">Gastos com Viagens do Governo</a>: ETL e dashboard com os arquivos oficiais de viagens a serviço.<br><br>
      <a href="https://github.com/RMachado01/despesas-federais-transparencia">Despesas Federais</a>: ETL da API do Portal da Transparência, DuckDB e dashboard em Streamlit.
    </td>
  </tr>
</table>

### Ferramentas

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logoColor=black" alt="Power BI">
  <br>
  <img src="https://img.shields.io/badge/Excel%20%C2%B7%20Power%20Query-217346?style=for-the-badge" alt="Excel e Power Query">
  <img src="https://img.shields.io/badge/AWS%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="AWS S3">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

<p align="center">
  <sub><b>Dados:</b> SQL · DAX · Power Query · DuckDB · Parquet &nbsp;|&nbsp; <b>Qualidade:</b> pytest · CI no GitHub Actions</sub>
</p>

### Atividade

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=RMachado01&show_icons=true&hide_border=true&bg_color=0d1117&title_color=2ea043&icon_color=2ea043&text_color=c9d1d9&locale=pt-br" height="165" alt="Estatísticas do GitHub">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RMachado01&layout=compact&hide_border=true&bg_color=0d1117&title_color=2ea043&text_color=c9d1d9&locale=pt-br&exclude_repo=athenas,minha-gestao" height="165" alt="Linguagens mais usadas">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=RMachado01&hide_border=true&background=0d1117&ring=2ea043&fire=2ea043&currStreakLabel=2ea043&sideLabels=c9d1d9&dates=8b949e&currStreakNum=c9d1d9&sideNums=c9d1d9&locale=pt_BR" alt="Sequência de contribuições">
</p>

<!-- Cobrinha comendo as contribuições: gerada pelo workflow .github/workflows/snake.yml -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RMachado01/RMachado01/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RMachado01/RMachado01/output/github-snake.svg">
    <img alt="Cobrinha comendo o gráfico de contribuições" src="https://raw.githubusercontent.com/RMachado01/RMachado01/output/github-snake.svg">
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2ea043,50:238636,100:0d1117&height=110&section=footer" alt="" width="100%">
</p>
