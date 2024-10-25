
# Arquitetura REST  
**Emely Pickler Fernandes e Joshua Ferreira Faraco**  
Arquitetura de Software  
24 de outubro de 2024  

## Introdução  

A arquitetura REST é um estilo de arquitetura dedicada em estabelecer padrões para as conexões entre computadores por meio de sistemas Web, REST significa Representational State Transfer ou para o português Transferência de Estado Representacional fora criada pelo Cientista da Computação Roy Fielding em sua tese de doutorado nos anos 2000, sendo baseada em protocolo HTTP, por meio desses padrões ela permite uma melhor integração e flexibilidade entre os sistemas, sendo este um dos principais motivos de sua utilização, somente conhecemos o desenvolvimento de aplicações Web da maneira que é hoje por conta das práticas estabelecidas pelo REST.

Dessa forma, preparamos este artigo para auxiliar no ensinamento deste modelo, por meio de seus conceitos e características principais desse modelo tão utilizado na atualidade. 

## Fundamentação Teórica  

### Conceitos e Principais Fundamentos da Arquitetura REST  

A arquitetura REST define um conjunto de restrições para a criação de serviços web. As principais restrições que a compõem são:  
- **Cliente/Servidor**: A função cliente/servidor separa o responsável por fazer requisições, no caso o cliente e o que processa essas requisições, sendo o mesmo o servidor, o que permite a evolução de forma autônoma.  
- **Stateless (sem estado)**: Cada requisição feita pelo cliente para o servidor deve conter todas as informações para o processamento,ou seja, o servidor não mantém o estado da sessão entre as requisições.  
- **Cacheabilidade**: Contribui para a eficiência, tendo um melhor desempenho com menor latência. Para isso, as respostas das requisições podem ser armazenadas em cache e evitar transferência de dados desnecessários.  
- **Interface uniforme**: proporciona interações consistentes, sendo baseada em verbos HTTP (GET, POST, PUT, DELETE), dessa forma, simplifica a compreensão das API 's.  
- **Sistema em camadas**: Organiza os componentes de forma hierárquica, cada uma com uma responsabilidade específica, assim tendo como resultado uma arquitetura fácil de manter.  

Segundo Fielding (2000), a escolha das restrições REST proporciona sistemas mais robustos, uma vez que “a modularidade obtida ao separar cliente e servidor permite a reutilização e substituição de componentes sem deficiência no funcionamento global”. Esse recurso é especialmente útil em aplicações de grande escala.

### Vantagens da Arquitetura REST  

A arquitetura REST se destaca no desenvolvimento de API 's por sua simplicidade e eficiência. A utilização dos métodos HTTP facilita a integração com sistemas diversos. Segundo Tanenbaum e Wetherall (2011), a arquitetura REST permite a criação de sistemas com maior escalabilidade ​​e de fácil manutenção, já que ela proporciona a modularidade, devido a separação do cliente com o servidor. Dessa forma a independência entre as camadas facilita a atualização e o reaproveitamento de componentes.

Outro fato importante é a forma eficiente de lidar com dados em diferentes formatos, como XML e JSON. Dessa forma essa arquitetura conseguiu um maior destaque em muitos serviços modernos. Segundo Richardson e Ruby (2007), a utilização de REST em API ‘s “representa uma maneira prática e eficaz de disponibilizar dados e funcionalidades para o mundo exterior, promovendo a comunicação aberta e integrada entre aplicações”.

### Casos de Uso da Arquitetura REST  

API ‘s REST são muito usadas em e-commerce e plataformas de mídias sociais. Seu uso em serviços como Spotify e “X”(Twitter) oferecem API ‘s para o uso de desenvolvedores externos, dessa forma, podendo obter seus dados de forma segura e padrão. Além disso, as plataformas de pagamento fazem o uso dessa arquitetura para realizar integrações confiáveis de forma rápida.  

## Conclusão  

A REST é considerada uma das principais aplicações para a criação de API ‘s devido a sua simplicidade e eficiência. A independência entre cliente e servidor, junto ao uso dos padrões HTTP, transforma a arquitetura REST como uma melhor opção em projetos que exigem padronização e escalabilidade. Embora possua a existência de outras arquiteturas, REST se mantém relevante pela facilidade de implementação e suporte contínuo.

O conhecimento e uso dessa arquitetura são essenciais para desenvolvedores que procuram soluções seguras e escaláveis, principalmente em sistemas distribuídos e aplicações em nuvem. Dessa forma, o REST permanece sendo uma ferramenta fundamental no desenvolvimento de software moderno.  

## Referências Bibliográficas  

FIELDING, Roy Thomas. Estilos arquitetônicos e o design de arquiteturas de software baseadas em rede . 2000. Tese (Doutorado) – University of California, Irvine.  

TANENBAUM, Andrew S.; WETHERALL, David J. Redes de computadores. 5. ed. São Paulo: Pearson Prentice Hall, 2011.  

RICHARDSON, Leonard; RUBY, Sam. Serviços Web RESTful . Pequim: O'Reilly Media, 2007.  
