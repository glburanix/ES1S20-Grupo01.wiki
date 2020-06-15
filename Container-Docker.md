# Entendendo o conceito de Container Docker.

##  1. O que é um container Docker?
> * Container é um ambiente isolado, enquanto o Docker é uma plataforma open source feita na linguagem de programação Go, de alto desempenho que é desenvolvida diretamente no Google. 
> *  Podendo assim, o Docker agrupar partes de softwares de um sistema com todos seus recursos necessários para sua execução (uma plataforma de containers), possibilitando que tudo que possa ser instalado no servidor fique armazenado nos containers, fazendo assim com que os mesmos softwares com suas versões possam funcionar sem conflitos. 
> *  O Docker na prática destaca recursos e usa bibliotecas de kernel em comum, assim os itens empacotados ou até mesmo um ambiente inteiro são dispostos no container e se tornam portáveis, o que torna o trabalho muito mais eficiente. 
> *  Resumindo em poucas palavras o Docker é uma implementação de virtualização de containers, por ser open source, possibilita a execução de deploys e o escalonamento de aplicações com mais facilidade.

## 2. Como é um Sistema virtualizado com o Docker:
> * Por ser desenvolvido na linguagem Go, os programadores conseguem criar e administrar diferentes ambientes isolados, diferente do tradicional sistema de virtualização, isso é devido ao fato de utilizar um LXC como backend, sendo assim não oferecendo uma VM mas sim um ambiente similar ao chroot, permitindo definir limites de recursos por container.
> * Na prática, o SO convidado e o hypervisor são eliminados e o host entra em contato direto com as bibliotecas, tornando os itens portáteis para qualquer outro host, o que reduz o tempo de deploy de uma aplicação.
> * O ambiente só precisa ser ajustado uma única vez, e a partir disso basta apenas replica-lo.

## 3. Vantagens da utilização de um Docker:
> * Tudo depende do contexto do projeto que se pretende realizar, a principal diferença entre um Docker e uma sistema de VM é relativa ao consumo de recursos e espeço utilizado, que gera algumas vantagens na utilização do Docker: 
> * Velocidade;
> * Rapidez no Boot;
> * Economia de Recursos;
> * Entendimento dos processos do container como sendo realizados dentro do sistema host;
> * Possibilidade de fazer o upload de vários containers simultaneamente, o que consome menos recursos do hardware virtual ou físico.
> * Padronização e Replicação;

## 4. Como o Docker funciona?
> * O container veio para resolver problemas como aplicações que utilizam ERPs e CRMs, projetos que iniciam como algo simples e se tornam ineficientes com o tempo devido ao fato de um código-fonte monolítico. O container resolve isso em duas etapas, primeiro desagregando o aplicativo em componentes menores conhecidos como microsserviços, o que já aumenta a eficiência operacional da arquitetura, e depois ele encapsula os componentes em um pacote único e leve, isso permiti executar os app com consistência independente do ambiente.
> * Já o Docker faz a comunicação entre o cliente e o servidor por meio de um API, ele utiliza de alguns recursos para administrar os containers e também os limitar.

![](https://cdnstatic8.com/guilhermeteles.com.br/wp-content/uploads/2019/02/cont1.png)

## 5. Por que o Docker vem se tornando uma tendência?
> * Diferente das VM, que exigem o hypervisor, que é substituído pelo Docker engine,  e um SO hospedeiro que exige espaço e custo de manutenção, faz com que o Docker seja mais atraente devido a sua estrutura mais portátil e leve, devido ao fato de seus containers compartilharem o mesmo SO da hospedagem, fazendo com que apenas os processos sejam executados isoladamente resultando num baixo custo de manutenção e espaço.

## 6. Qual a utilidade do Docker nesse projeto?
> * Como se trata de um aplicativo para web e o docker como explicado acima é um recurso para virtualização não há porque utiliza-lo levando em conta que um app web não necessita de grandes recursos para poder executalo. O Docker é algo mais recomendado e visado para grandes projetos e mais complexos devido ao fato de se tratar de um recurso de virtualização.
