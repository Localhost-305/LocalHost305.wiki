## Teste de Integração

**Objetivo:** Este documento tem como objetivo detalhar o planejamento, execução e responsabilidades dos testes de integração da aplicação. O principal objetivo do teste é identificar possíveis problemas que podem ocorrer quando partes separadas do projeto se juntam. Esse teste ajuda o sistema permanecer consistente e sem falhas, além de prevenir problemas que podem ocorrer no ambiente de produção.​

**Desenvolvimento:** Será apresentado como deve ser feito a configuração das ferramentas escolhidas, para que o Arquiteto de Software possa de maneira fácil e eficaz, configurar e implementar seus testes de integração e para que o testador execute. Os testes de integração são agendados para ocorrer quando o desenvolvedor solicita um pull request para a ramificação main.

***

**Organização das Pastas**
**Estrutura para testes com JUnit:**

back/ test/ java/ integrationtests/ test.java

**Estrutura para testes com JMeter:**

back/ jmeter/ test/ test.jmx

**Estrutura para testes com Jest:**

front/ __test__/ test.jsx

***

**Configuração:** 
* Back-end: Para o back-end utilizamos o JUnit, um framework de testes para a linguagem Java. Este é amplamente utilizado devido à sua simplicidade e versatilidade. Embora tenha sido projetado originalmente para testes unitários, o JUnit também é eficaz na execução de testes de integração. 
1. Certifique-se de conter as dependências do JUnit no pom.xml.
2. Execute utilizando o comando: **mvn test**.

* Front-end: Para o front-end utilizamos o Jest, um framework projetado para aplicações baseadas em React, conhecido também por sua simplicidade na configuração e integração com ferramentas relacionadas. Embora inicialmente criado para teste unitário, também é eficaz na integração.
1. Instale o Jest no projeto com o comando: **npm install --save-dev jest @testing-library/react**.
2. Certifique-se de conter o script do jest no package.json.  
3. Execute utilizando o comando: **npm test**.

* Banco de Dados: Para o banco de dados, utilizamos o JMeter que é uma ferramenta desenvolvida originalmente para testar o desempenho das aplicações web, e aqui é útil para avaliar como o banco se comporta sob diferentes níveis de uso simultâneo, identificando gargalos e validando o desempenho.
1. Instale o Apache JMeter em sua máquina.
2. Crie um plano de teste no JMeter e salve-o na pasta jmeter/test/ com a extensão .jmx.
3. Execute utilizando o comando: **jmeter -n -t test.jmx -l results.jtl.**

**Erro:** Em caso de erro na pipeline dos testes de integração, é função do Testador observar e reportar o problema. Em seguida, ele deve comunicar os envolvidos que realizaram a última atualização do sistema que possui a funcionalidade com o defeito. E assim então o(s) desenvolvedor(es) devem identificar a causa raiz e corrigir o problema. Após a correção da funcionalidade, o(s) desenvolvedor(es) devem realizar a alteração no sistema. Assim, os testes de integração são executados novamente. Caso o teste volte a falhar, é necessário executar todo o processo de depuração e correção do código novamente. 



