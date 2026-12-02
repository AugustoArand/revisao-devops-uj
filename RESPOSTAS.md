# Respostas da aula guiada

Equipe

Integrantes:
- João Henrique de Oliveira Andrade
- Caio Bispo Reis Silva
- Kayque Tavares Gomes
- Luiz Gustavo Freitas Roza
- Augusto Arandiba dos Santos Junior

Repositório

Endereço publicado

Responda Q01 a Q22 em equipe. Cada integrante deve registrar suas respostas próprias a Q23 e Q24. Registre previsões antes de executar e use a linha Observação após o resultado.

## Etapa 01 Preparação do projeto e das contas

### Q01

Se queremos automatizar os testes e disponibilizar o site por um endereço, qual responsabilidade cabe ao GitHub Actions e qual cabe ao GitHub Pages?

Resposta -> O GitHub Actions é responsável por automatizar os processos de desenvolvimento, executando testes e verificando se o código está funcionando corretamente. Já o GitHub Pages é responsável por hospedar e publicar o site, disponibilizando um endereço para que as pessoas possam acessá-lo pela internet.

Observação após a execução

### Q02

Que problema operacional pode ocorrer se cada integrante publicar uma cópia diferente do código sem registrar a versão utilizada?

Resposta -> Pode ocorrer falta de organização e divergência entre as versões do projeto, causando erros, conflitos e dificuldades para identificar qual código está atualizado. Sem registrar as versões, também fica mais difícil corrigir problemas e acompanhar as alterações realizadas por cada integrante.

Observação após a execução

Evidência

Anote no arquivo de respostas o link do repositório e o nome da branch.

## Etapa 02 Código inicial e primeiro commit

### Q03

Que informação o commit registra para que outra pessoa consiga localizar esta entrega depois?

Resposta -> O commit registra um identificador único (o hash SHA, com a versão curta de 7 caracteres), a mensagem, o autor, a data e hora, a branch e exatamente quais arquivos e linhas mudaram. Com o hash e a mensagem, qualquer pessoa encontra essa entrega no histórico.

Observação após a execução

### Q04

O que pode acontecer com nosso pipeline se site/index.html ficar dentro de projeto_inicial/site/index.html no repositório?

Resposta -> Os caminhos ficariam errados. O workflow publica ./site e os testes importam ../site/pontuacao.js. Com o arquivo em projeto_inicial/site/, os testes falhariam porque não acham o módulo, e o upload do Pages acharia a pasta vazia ou inexistente. O pipeline quebraria ou publicaria um site sem conteúdo.

Observação após a execução

Evidência

Copie a mensagem e o identificador curto do commit. Para consultar, use o histórico de commits da aba Code ou History em um arquivo.

## Etapa 03 Mudança identificável e histórico

### Q05

Se uma execução futura apresentar um erro, por que devemos anotar o identificador do commit associado a ela?

Resposta -> O identificador mostra exatamente qual versão do código foi executada. Com ele dá para abrir o diff daquele commit, achar a alteração que causou o erro, reproduzir o problema e saber para qual versão voltar.

Observação após a execução

### Q06

A mudança do título já iniciou algum teste automático neste momento? O que ainda precisamos configurar?

Resposta -> Não. Ainda não existe nenhum arquivo de workflow em .github/workflows/, então o GitHub Actions não tem instruções para executar. Falta criar os testes, configurar o npm test no package.json e criar o YAML do workflow.
Evidência: Personaliza titulo do quiz – [hash]. A única diferença entre as versões é o texto do <h1>.

Observação após a execução

Evidência

Registre o identificador do novo commit e descreva em uma frase a diferença entre as duas versões.

## Etapa 04 Regra de negócio que será protegida

### Q07

Por que executar testes sobre a mesma função utilizada pela interface ajuda a verificar a versão que vamos publicar?

Resposta -> Os testes importam o mesmo arquivo pontuacao.js que o app.js usa na página. Se o teste passa, a regra que vai para o ar é a mesma que foi verificada. Uma cópia da função poderia passar no teste enquanto a versão real tem defeito.

Observação após a execução

### Q08

Defina o resultado esperado para três acertos e para nenhuma resposta marcada. Qual regra sustenta sua previsão?

Resposta -> Três acertos ([0,1,2] contra [0,1,2]) → 3 pontos.
Nenhuma resposta marcada ([null,null,null]) → 0 pontos.

A regra é que cada posição igual ao gabarito soma 1, e respostas null ou undefined são ignoradas.

Observação após a execução

Evidência

Escreva no arquivo de respostas os dois resultados previstos e o caminho da função.

## Etapa 05 Testes automatizados e comando do projeto

### Q09

Qual é a sequência entre npm test, package.json e os arquivos de teste?

Resposta -> O npm test lê o package.json e executa o script "test": "node --test". O runner nativo do Node procura os arquivos de teste, como tests/pontuacao.test.js. Esse arquivo importa calcularPontuacao e roda os assert. A sequência é: npm test → package.json (scripts.test) → node --test → arquivos *.test.js → resultado.

Observação após a execução

### Q10

Se o runner executar zero testes e terminar sem erro, isso é evidência suficiente para liberar a versão? O que você conferiria?

Resposta -> Não. Zero testes executados com sucesso não prova nada, porque nenhuma regra foi verificada. Eu conferiria no log o número de testes (tests 5), os aprovados (pass 5), as falhas (fail 0) e os nomes dos casos. Também conferiria se o caminho do arquivo de teste está correto.

Observação após a execução

Evidência

Registre os caminhos do arquivo de teste e do package.json e o comando definido para os testes.

## Etapa 06 Primeiro workflow de integração contínua

### Q11

Preveja se o commit que cria esse YAML na main inicia o pipeline. Qual evento e qual filtro do arquivo justificam sua resposta?

Resposta ->  Sim. O commit que cria o arquivo YAML na branch main inicia o pipeline automaticamente, pois o workflow está configurado para executar no evento push, com o filtro branches: [main]. Isso significa que sempre que uma alteração for enviada para a branch main, o GitHub Actions iniciará a execução.

Observação após a execução

### Q12

Qual é a vantagem de registrar o workflow no mesmo histórico do código da aplicação?

Resposta -> A vantagem é manter o histórico das alterações do código e da automação no mesmo lugar. Assim, conseguimos identificar quem modificou o workflow, quando a mudança aconteceu e qual versão das configurações estava sendo utilizada em cada execução.

Observação após a execução

Evidência

Registre o caminho do YAML e o identificador do commit que o criou.

## Etapa 07 Execução no Actions e leitura dos logs

### Q13

Por que configuramos a versão do Node.js no runner? No trecho, o que significam v7 e 24?

Resposta -> Configuramos a versão do Node.js para garantir que os testes sejam executados em um ambiente padronizado, evitando diferenças entre versões que possam causar erros. O v7 representa a versão principal da Action actions/setup-node, enquanto o 24 representa a versão do Node.js utilizada para executar os testes.


Observação após a execução

### Q14

Que dados do log você registraria para comprovar que esta revisão foi verificada? Indique também a diferença entre uses e run.

Resposta -> Eu registraria o nome da branch, o identificador do commit, o evento que iniciou a execução, a versão do Node.js e o resultado dos testes, incluindo quantidade de testes executados, aprovados e reprovados. A diferença é que uses chama uma Action pronta do GitHub, enquanto run executa um comando diretamente no terminal do runner.

Observação após a execução

Evidência

Cole os links da execução automática e da manual e o resumo real dos testes. Identifique o evento observado em cada uma.

## Etapa 08 Falha controlada e correção

### Q15

Antes de executar, quais dos cinco casos você prevê que falharão ao dobrar o ponto por acerto? Justifique.

Resposta -> Prevejo que os testes que possuem pontuação maior que zero irão falhar, pois a alteração de pontos += 1 para pontos += 2 dobra a quantidade de pontos por acerto. O teste de nenhuma resposta correta deve continuar passando, pois o resultado esperado e o recebido continuam sendo zero.

Observação após a execução

### Q16

Por que reexecutar a execução defeituosa não substitui fazer o commit da correção? Use os identificadores das execuções na explicação.

Resposta -> Reexecutar a execução defeituosa apenas testa novamente o mesmo commit, sem modificar o código que causou o problema. Para corrigir, é necessário restaurar a regra original e criar um novo commit. Assim, a execução com erro continua registrada no histórico, enquanto uma nova execução verifica a versão corrigida.

Observação após a execução

Evidência

Registre links das execuções com erro e corrigida. Copie esperado e recebido de pelo menos um teste reprovado.

## Etapa 09 Publicação condicionada e configuração do Pages

### Q17

O que needs: testes exige antes de permitir o job publicar neste workflow? Por que o nome usado é testes?

Resposta -> O needs: testes exige que o job de testes seja concluído com sucesso antes de permitir a publicação do site. O nome testes é utilizado porque corresponde ao identificador do job definido anteriormente no workflow. Dessa forma, se algum teste falhar, o job publicar será ignorado.

Observação após a execução

### Q18

Como a publicação automática deste exercício caracteriza implantação contínua? Como seria uma liberação com decisão humana após os testes?

Resposta -> Caracteriza implantação contínua porque, após a aprovação dos testes, o próprio GitHub Actions realiza a publicação automaticamente, sem precisar de uma intervenção humana. Se existisse uma decisão humana, seria necessário adicionar uma etapa de aprovação manual após os testes e antes da publicação.

Observação após a execução

Evidência

Registre o commit que alterou o workflow e copie a linha que conecta os jobs.

## Etapa 10 Artefato publicado e mudança visível

### Q19

O que o path ./site seleciona para o artefato de publicação? Por que precisamos conferir esse caminho?

Resposta -> O path: ./site seleciona a pasta site localizada na raiz do repositório, que contém os arquivos necessários para o funcionamento da página, como HTML, CSS e JavaScript. Precisamos conferir esse caminho para garantir que o artefato contenha os arquivos corretos e que o site seja publicado com seu conteúdo completo.

Observação após a execução

### Q20

Que evidências ligam a alteração do título à versão que está no endereço publicado?

Resposta ->  As evidências são o commit que alterou o título no arquivo site/index.html, o histórico da alteração mostrando a nova versão do texto, a execução do GitHub Actions relacionada ao commit e a confirmação de que o novo título aparece no endereço publicado. Isso comprova que a alteração passou pelo pipeline e chegou ao site.

Observação após a execução

Evidência

Registre o endereço do site, o commit do novo título e o link da execução que publicou essa mudança.

## Etapa 11 Bloqueio de uma versão com defeito

### Q21

A execução com falha retirou o site do ar? Explique o que você observou no endereço publicado e no job publicar.

Resposta -> Não. A execução com falha não retirou o site do ar, pois o job publicar foi marcado como skipped devido à reprovação dos testes. Dessa forma, a versão anterior continuou disponível no endereço publicado, mantendo a pontuação correta de um ponto por acerto.

Observação após a execução

### Q22

Como a mesma evidência demonstra integração contínua e controle da implantação? Identifique cada parte do processo.

Resposta -> A integração contínua é demonstrada pela execução automática dos testes sempre que uma alteração é enviada ao repositório. Já o controle da implantação é demonstrado pela dependência entre os jobs, pois a publicação só acontece quando os testes são aprovados. Quando houve erro, a publicação foi bloqueada; depois da correção, os testes passaram e o site foi publicado novamente.

Observação após a execução

Evidência

Registre o link da execução com testes reprovados e publicar skipped e o link da recuperação com ambos aprovados.

## Etapa 12 Novo teste e explicação individual do pipeline

### Q23

Integrante

Se alguém remover needs: testes do job publicar, a falha de testes ainda garante o bloqueio? Qual configuração você restauraria e como comprovaria a correção?

Resposta

Observação após a execução

### Q24

Integrante

Escolha um comportamento de uma aplicação que seu grupo poderia construir. Proponha um teste com entrada e resultado esperado e explique em que momento do pipeline ele deve executar.

Resposta

Observação após a execução

Evidência

Registre o link da execução final com seis testes e complete as duas respostas individuais com identificação de cada integrante.
