1. **Resposta:** B) Somente a afirmação I está correta.

2. **Resposta:** As afirmações corretas são:
   - O princípio fundamental da SOA é que as funcionalidades são implementadas pelas aplicações e disponibilizadas na forma de serviços.
   - Os serviços são acessados através de web services, utilizando-se interfaces bem definidas.
   - Um serviço na arquitetura SOA é uma função de um sistema computacional disponibilizado para outro sistema.
   - Um ponto importante da arquitetura SOA é a descoberta de serviços. Para isso, todo serviço disponibilizado deve ser registrado em um mecanismo do tipo diretório para poder ser encontrado.

3. **Resposta:** Complete a sentença sobre a definição da tecnologia REST:
"A tecnologia REST (Representational State Transfer) é uma alternativa bem mais simples para implementações de **arquiteturas distribuídas**. Nesta tecnologia, a localização dos recursos se dá através das **URLs**. A interação com **serviços web** é feita através do protocolo HTTP padrão, tipo cliente/servidor e cacheável. Os recursos são manipulados utilizando-se os **métodos** padrão do HTTP: PUT, GET, POST e DELETE. Uma característica desta tecnologia é que as interações REST são **stateless**, no sentido que uma mensagem não depende do **estado** da conversa em andamento."

4. **Resposta:** Associação das definições de composição de serviços:
   - **Mestre-Escravo**: neste modelo de composição existe a figura de um processo central, tipo mestre, que controla e coordena os demais processos.
   - **Orquestração**: neste tipo de composição, cada processo participante não tem conhecimento de que faz parte de uma composição de processos, exceto o mestre.
   - **Coreografia**: neste modelo de composição cada processo envolvido tem o conhecimento de que faz parte de uma composição de processos.
   - **Transacional**: neste modelo de composição a interação entre os processos é feita de maneira ordenada, com o objetivo de que a composição resultante tenha sucesso.
   - **BPEL**: uma das linguagens utilizadas para sua implementação/modelagem é a BPEL, juntamente com a BPMN.
   - **WSCI**: uma das poucas linguagens utilizadas para sua implementação/modelagem é a WSCI, que é uma linguagem de definição de interfaces.

5. **Resposta:** Frase: **Cloud Computing** pode ser vista como uma evolução dos modelos de **computação distribuída** com clusters, grid e também de **Computação Utilitária**. Entretanto, é de se observar que os serviços de **Web 2.0 services** são bem mais sofisticados do que aqueles da **Computação Orientada a Serviços**.

6. **Resposta:** Frase: Em um sistema onde as partes formam um único bloco, uma **arquitetura monolítica**, o desenvolvimento, testes e implantação normalmente ocorrem de forma mais fácil. Quando há um **aumento de complexidade**, a implementação pode se tornar de difícil entendimento e manutenção. Pode dificultar mesmo a adoção de **arquitetura orientada a serviços**, e o sistema pode se tornar indisponível durante uma implantação. Para o desenvolvimento de serviços, um paradigma muito empregado é o de **divisão-e-conquista**. Quando estes serviços são **pequenos e autônomos**, e trabalham de forma conjunta a fim de atender uma demanda específica, temos os **microserviços**.

7. **Resposta:** Um Estilo Arquitetônico define padrões para a organização estrutural de sistemas distribuídos. Um exemplo de componente seria um servidor de aplicativos Java EE. Um exemplo de conector seria um protocolo de comunicação como HTTP.

8. **Resposta:** Alternativa correta: b) “coesão”; “princípio de responsabilidade única”.

9. **Resposta:** O Estilo Arquitetônico baseado em objetos é mais adequado para sistemas complexos, onde as responsabilidades podem ser divididas entre diferentes objetos, promovendo baixo acoplamento e alta coesão. Por outro lado, o Estilo baseado em camadas é mais simples e direto, facilitando a manutenção e a escalabilidade. No entanto, pode levar a uma mistura de responsabilidades entre as camadas e dificultar a reutilização de componentes.

10. **Resposta:** Um sistema distribuído com uma Arquitetura Centralizada pode ser implementado utilizando um Estilo Arquitetônico em Camadas, onde as camadas são organizadas hierarquicamente e a comunicação é centralizada em uma camada intermediária, como uma camada de aplicação ou de negócios.

11. **Resposta:** Um sistema distribuído com estilo arquitetônico em camadas não pode ser considerado como tendo uma arquitetura descentralizada porque, mesmo que a lógica de processamento possa estar distribuída entre as camadas, a decisão de como essa lógica é distribuída e como os recursos são acessados ainda é centralizada em uma ou mais camadas.

12. **Resposta:** Em uma arquitetura descentralizada, a aplicação pode ser organizada de forma que os clientes e servidores estejam distribuídos de maneira equilibrada entre os diferentes nós da rede. Isso permite uma maior escalabilidade e tolerância a falhas, pois não há um único ponto de falha ou gargalo de desempenho.

13. **Resposta:** Em redes P2P, uma rede de sobreposição estruturada utiliza uma topologia pré-definida, onde cada nó tem conhecimento de sua posição na rede e dos nós vizinhos. Já em uma rede de sobreposição não estruturada, não há uma topologia pré-definida, e os nós se conectam de forma dinâmica, muitas vezes baseados em consultas de busca.

14. **Resposta:** Um socket é uma interface de comunicação bidirecional entre processos, permitindo a troca de dados através de uma conexão de rede. Um processo pode abrir um socket para escutar por conexões de entrada ou para iniciar uma conexão com outro processo. A comunicação utilizando sockets envolve a troca de mensagens, geralmente formatadas de acordo com um protocolo específico.

15. **Resposta:** O RPC (Chamada de Procedimento Remoto) permite que um processo chame um procedimento em outro processo remoto como se fosse um procedimento local. Para isso, é necessário serializar os parâmetros do procedimento em uma mensagem que possa ser enviada pela rede, e desserializar a mensagem no lado do receptor para recuperar os parâmetros. No caso de falhas, o RPC pode utilizar técnicas como timeouts e retransmissões para lidar com problemas de conectividade ou de disponibilidade dos processos remotos.

16. **Resposta:** As principais diferenças entre chamadas de procedimento locais e remotas são:
   - No caso de chamadas locais, o procedimento é chamado dentro do mesmo processo, enquanto que nas chamadas remotas o procedimento é chamado em um processo diferente, possivelmente em outra máquina.
   - No caso de falhas em chamadas remotas, é necessário lidar com questões como a disponibilidade da rede e do processo remoto, enquanto que em chamadas locais as falhas geralmente são mais simples de serem tratadas.
   - Para contornar problemas de falhas em chamadas remotas, podem ser utilizadas técnicas como timeouts, retransmissões e mecanismos de recuperação de falhas.

17. **Resposta:** Principais pontos que distinguem os webservices do RPC:
   - Webservices utilizam protocolos de comunicação baseados em padrões abertos, como HTTP e XML, enquanto que o RPC pode utilizar protocolos proprietários ou customizados.
   - Webservices são acessíveis via internet e podem ser consumidos por diferentes plataformas e linguagens de programação, enquanto que o RPC muitas vezes é mais restrito a ambientes internos de uma mesma organização.
   - Webservices geralmente possuem descrições formais de seus serviços, como arquivos WSDL, facilitando a integração e a descoberta de serviços, enquanto que o RPC pode ser mais ad hoc e menos documentado.

18. **Resposta:** SOAP (Simple Object Access Protocol) e REST (Representational State Transfer) são dois estilos de arquitetura para comunicação entre sistemas distribuídos. A diferença fundamental entre eles é que SOAP é um protocolo baseado em XML, que define uma estrutura rígida para mensagens e operações, enquanto REST é um estilo arquitetural mais flexível e baseado em recursos, utilizando os métodos HTTP padrão (GET, POST, PUT, DELETE) para operações CRUD. REST ganhou popularidade devido à sua simplicidade, flexibilidade e ao fato de utilizar padrões da web existentes, facilitando a integração com outras tecnologias.

19. **Resposta:** Exemplos de projetos do Lab com métodos HTTP e operações CRUD em uma arquitetura REST:
   - **Projeto 1**: Utiliza o método GET para obter informações de um recurso, POST para criar um novo recurso, PUT para atualizar um recurso existente e DELETE para excluir um recurso.
   - **Projeto 2**: Implementa um serviço de gerenciamento de usuários, onde GET é utilizado para listar todos os usuários, POST para adicionar um novo usuário, PUT para atualizar informações de um usuário e DELETE para remover um usuário.

20. **Resposta:** Uma arquitetura RESTful é aquela que segue os princípios e práticas do estilo arquitetural REST. Suas principais características incluem:
   - Uso de recursos identificados por URLs únicas.
   - Utilização dos métodos HTTP padrão para operações CRUD (Create, Read, Update, Delete).
   - Stateless: Cada requisição do cliente contém todas as informações necessárias para ser processada pelo servidor, sem depender de nenhum estado mantido pelo servidor.
   - Interface uniforme: Utilização de padrões de representação (como JSON ou XML) para troca de dados entre cliente e servidor.
   - Sistema cliente-servidor: Separação clara entre as responsabilidades do cliente e do servidor.

21. **Resposta:** A função MPI_Bcast é uma função coletiva que permite transmitir dados de um único processo (normalmente o processo raiz) para todos os outros processos em um comunicador MPI. É uma comunicação coletiva e todos os processos do comunicador devem chamar essa função.

22. **Resposta:** A função MPI_Scatter é utilizada para dividir um array em partes menores e distribuí-las entre os processos participantes de um comunicador MPI. É comumente usada quando um processo possui dados que precisam ser distribuídos para os outros processos para processamento paralelo.

23. **Resposta:** Exemplo de código para enviar um vetor de dados para cada processo participante do Communicator em MPI:
```c
int data[MAXSIZE];
// Inicializar vetor data
if (rank == root) {
    // Se for o processo raiz, enviar dados para todos os outros processos
    MPI_Scatter(data, MAXSIZE/num_procs, MPI_INT, MPI_IN_PLACE, MAXSIZE/num_procs, MPI_INT, root, MPI_COMM_WORLD);
} else {
    // Se não for o processo raiz, receber os dados do processo raiz
    MPI_Scatter(NULL, MAXSIZE/num_procs, MPI_INT, data, MAXSIZE/num_procs, MPI_INT, root, MPI_COMM_WORLD);
}
