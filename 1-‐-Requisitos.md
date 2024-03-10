# Gestão de Transferências (UC1)

## UC 1

![UC 1](https://github.com/gmk99/SportsX/blob/main/images/uc1.png)

**UC 1.1** | "Adicionar à Lista de Empréstimos"

* Este caso de uso envolve o processo de adicionar um jogador à lista de empréstimos disponíveis para outras equipas. O Gestor de Transferências utiliza o sistema para selecionar um jogador, fornecer detalhes sobre a duração do empréstimo, condições salariais e quaisquer cláusulas específicas, integrando eficientemente o jogador à lista de empréstimos.

**UC 1.2** | "Remover da Lista de Empréstimos"

* Este caso de uso abrange a remoção de um jogador da lista de empréstimos. O Gestor de Transferências, usando o sistema, seleciona um jogador previamente listado para empréstimo e executa a ação de remoção, retirando-o da lista de jogadores disponíveis para empréstimos.

**UC 1.3** | "Adicionar à Lista de Transferências"

* Neste caso de uso, o Gestor de Transferências utiliza o sistema para adicionar um jogador à lista de transferências. Isso significa que o jogador está disponível para transferência permanente entre clubes. O gestor fornece detalhes sobre as condições e cláusulas associadas à transferência.

**UC 1.4** | "Remover da Lista de Transferências"

* Este caso de uso diz respeito à ação de remover um jogador da lista de transferências. O Gestor de Transferências, usando o sistema, seleciona um jogador anteriormente listado para transferência e executa a ação de remoção, retirando-o da lista de jogadores disponíveis para transferências permanentes.

**UC 1.5** | "Ver Jogadores Listados"

* Descrição: Este caso de uso envolve a visualização da lista de jogadores atualmente disponíveis para empréstimos ou transferências. O sistema fornece ao Gestor de Transferências uma visão abrangente dos jogadores disponíveis, incluindo detalhes relevantes sobre cada jogador.

**UC 1.6** | "Dispensar Jogador"

* Descrição: Neste caso de uso, o Gestor de Transferências utiliza o sistema para dispensar um jogador da equipa. Isso implica uma ação de rescisão contratual ou libertação do jogador do seu compromisso com o clube. O gestor fornece detalhes sobre os motivos da dispensa e, se aplicável, as condições associadas.


***


## UC 2

## UC 2.1

![UC2.1](https://github.com/gmk99/SportsX/blob/main/images/uc2_1.png)

**UC2.1.1** | "Comunica Lesão"

* Nesta etapa, o Diretor da Equipe identifica uma lesão durante a sessão de tratamento ou avaliação do paciente. Utilizando o sistema de boletim clínico, o diretor regista detalhes relevantes sobre a lesão, como sua natureza, localização e gravidade. Ao selecionar a opção "Comunica Lesão", o sistema automaticamente notifica o Fisioterapeuta sobre a ocorrência. Essa comunicação tem como objetivo informar prontamente o Fisioterapeuta sobre a situação, desencadeando uma resposta coordenada.

**UC 2.1.2** | "Avalia inicialmente lesão"

* Nesta fase, o Fisioterapeuta recebe a notificação da lesão e acessa o sistema para revisar os detalhes registados pelo Diretor da Equipe. O Fisioterapeuta realiza uma avaliação inicial da lesão, considerando a gravidade e as informações disponíveis. Com base nessa análise, são tomadas medidas apropriadas, que podem incluir o agendamento de reuniões adicionais para discutir o caso, a emissão de orientações específicas ao Diretor da Equipe ou a execução de ações imediatas para garantir uma resposta eficaz às necessidades do paciente. Essa etapa visa assegurar uma gestão eficiente das lesões, otimizando o cuidado prestado pela equipe médica.


## UC 2.2

![UC2.2](https://github.com/gmk99/SportsX/blob/main/images/uc2_2.png)

**UC2.2.1** | "Determina Exames"

* Nesta etapa, o Fisioterapeuta, como ator principal, utiliza o sistema de boletim clínico para determinar os exames necessários à avaliação da lesão previamente identificada. Ao acessar a opção "Determina Exames", o fisioterapeuta regista e justifica a escolha dos exames específicos, contribuindo para uma avaliação mais completa. Essa etapa visa orientar a equipe médica na realização de exames relevantes, fornecendo dados cruciais para um diagnóstico preciso e um plano de tratamento eficiente. O diagrama destaca as interações entre o fisioterapeuta e o sistema durante esse processo.


## UC 2.3

![UC2.3](https://github.com/gmk99/SportsX/blob/main/images/uc2_3.png)

**UC 2.3.1** | "Verifica Seguro"

* Nesta etapa, o Coordenador, desempenhando o papel de ator, utiliza o sistema para realizar a verificação do seguro do paciente. Acessando a opção "Verifica Seguro", o Coordenador analisa a situação do seguro de saúde do paciente, identificando a cobertura disponível para os procedimentos necessários. Essa verificação é crucial para garantir que o paciente possa receber os cuidados adequados e para informar a equipe médica sobre as possíveis limitações ou requisitos do seguro.

**UC 2.3.2** | "Ativa Seguro"

* Associado ao "Verifica Seguro" por meio de <<extend>>, o Coordenador, se necessário, ativa o seguro do paciente utilizando a opção "Ativa Seguro". Isso ocorre caso a verificação do seguro inicial revele necessidades específicas ou limitações que possam ser resolvidas por meio da ativação de coberturas adicionais. Essa extensão permite ao Coordenador tomar medidas pro-ativas para garantir que o paciente receba a assistência necessária sem contratempos relacionados ao seguro.

* Estabelecendo uma relação de <<extend>> entre "Verifica Seguro" e "Ativa Seguro", esse caso de uso busca garantir uma abordagem abrangente na gestão do seguro, promovendo uma assistência médica eficaz e financeiramente viável. O diagrama apresenta visualmente as interações e extensões entre as etapas deste caso de uso.


## UC 2.4

![UC 2.1](https://github.com/gmk99/SportsX/blob/main/images/uc2_4.png)

**UC 2.4.1** | "Determina Duração"

* Este caso de uso envolve o processo de determinar a duração de um contrato de empréstimo ou transferência de um jogador. O Gestor de Transferências, utilizando o sistema, interage com a interface para especificar a quantidade de tempo durante o qual o jogador estará emprestado ou transferido para outra equipa. Isso pode incluir a escolha de períodos como meses ou temporadas.

**UC 2.4.2** | "Prescreve Tratamentos"

* Neste caso de uso, o Gestor de Transferências ou um membro da equipa médica utiliza o sistema para prescrever tratamentos específicos para um jogador. Isso pode envolver a criação de planos de reabilitação, administração de medicamentos, ou qualquer outra ação relacionada ao cuidado da saúde do jogador. A interface permite a entrada detalhada de tratamentos, garantindo um acompanhamento eficaz da saúde do jogador durante o período de empréstimo ou transferência.


***

## UC 3

## UC 3.1

![UC 3.1](https://github.com/gmk99/SportsX/blob/main/images/uc3_1.png?raw=true)

**UC3.1.1** | "Verificar Local de Jogo"

* Neste cenário, o Diretor de Equipe e o Coordenador atuam como atores principais. O Diretor de Equipe, por meio do sistema, realiza a verificação do local de jogo, assegurando-se de que atenda aos requisitos necessários para a realização de um evento esportivo. Ele avalia a adequação do local em termos de dimensões, condições e acessibilidade. Caso surjam problemas, o Diretor de Equipe toma as medidas iniciais para resolvê-los ou comunica ao Coordenador para ações posteriores.

**UC3.1.2** | "Verificar Disponibilidade de Estruturas"

* A etapa "Verificar Local de Jogo" está vinculada à "Verificar Disponibilidade de Estruturas" por meio de <<extend>>. O Coordenador, após receber informações do Diretor de Equipe, avalia a disponibilidade e condições das estruturas necessárias para o evento desportivo. Isso inclui áreas de apoio, vestiários, instalações médicas, entre outras. O Coordenador toma decisões sobre alocar recursos ou realizar ajustes conforme necessário para garantir que as estruturas estejam prontas para o evento.

**UC3.1.3** | "Verificar Materiais"

* Paralelamente, o Diretor de Equipe verifica os materiais necessários para o evento desportivo. Ele analisa a disponibilidade de equipamentos desportivos, materiais de primeiros socorros e qualquer outro item necessário para garantir a segurança e a realização adequada do evento. Se necessário, o Diretor de Equipe pode solicitar a intervenção do Coordenador para adquirir ou preparar os materiais necessários.

## UC 3.2

![UC3](https://github.com/gmk99/SportsX/blob/main/images/uc3_2.png?raw=true)

**UC 3.2.1** | "Define hora de Concentração"

* Este caso de uso envolve a definição da hora de concentração para a equipa antes de um jogo. Geralmente, o treinador ou o responsável pela logística utiliza o sistema para especificar a hora exata em que os jogadores devem se concentrar para o evento. Essa informação é crucial para garantir que a equipa esteja preparada e organizada antes do jogo.

**UC 3.2.2** | "Define Material Individual"

* Neste caso de uso, o responsável pela logística ou o treinador utiliza o sistema para definir o material individual necessário para cada jogador antes de um jogo. Isso pode incluir uniformes, equipamentos específicos, documentos ou qualquer item personalizado necessário para o desempenho individual dos jogadores durante a partida.

**UC 3.2.3** | "Escreve informação necessária"

* Este caso de uso envolve a entrada de informações cruciais no sistema antes de um jogo. Isso pode incluir dados sobre a táctica a ser utilizada, informações sobre jogadores lesionados ou qualquer outra informação relevante para a equipa. Geralmente, o treinador ou membros da equipa técnica são responsáveis por essa tarefa.

**UC 3.2.4** | "Envio de informação"

* Neste caso de uso, a informação previamente inserida é enviada para as partes relevantes. Pode envolver a transmissão das tácticas para os jogadores, o envio de alertas sobre informações críticas ou a comunicação de atualizações de última hora. Esse processo garante que todos os envolvidos estejam cientes das informações necessárias para o sucesso durante o jogo.