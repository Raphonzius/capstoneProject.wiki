# O Curso
AWS Academy Cloud Architecting (Arquitetura de Nuvem do AWS Academy) cobre os fundamentos na construção da infraestrutura de TI na Amazon Web Services, ou AWS. O curso é formatado para ensinar arquitetos de soluções em como otimizar o uso da Nuvem AWS através do conhecimento dos serviços AWS e como esses serviços se encaixam em soluções baseadas em nuvem.

Devido ao fato de que arquiteturas de soluções podem divergir dependendo da indústria, tipo de aplicações e, tamanho do negócio, este curso enfatizou as melhores práticas para a Nuvem AWS e, recomendou vários _designs patterns_ para me ajudar a pensar através do processo de arquitetura de soluções de TI otimizadas na AWS.

# Capstone: Visão geral do projeto de conclusão de curso
Este projeto ofereceu a mim uma oportunidade para demonstrar as habilidades de design de soluções as quais desenvolvi ao longo do curso; onde foi meu objetivo projetar e implantar uma solução para o caso (próxima seção abaixo), onde fui capaz de aplicar os princípios de projeto arquitetônico (nos moldes da AWS) para:
* Implantar uma aplicação PHP executada em uma instância do Amazon Elastic Compute Cloud (Amazon EC2)
* Criar uma instância de banco de dados que a aplicação PHP possa consultar
* Criar um banco de dados MySQL a partir de um arquivo de despejo de linguagem de consulta estruturada (SQL)
* Atualizar parâmetros da aplicação em um AWS Systems Manager Parameter Store
* Proteger a aplicação para evitar o acesso público a sistemas de back-end

## Capstone: Caso
### Tarefa
Concluir a implementação, certificar-se de que o site está seguro e confirmar se o site retorna dados da página de consulta.

### Diagrama do ambiente atual
![capstonestart](https://user-images.githubusercontent.com/125366761/227105960-6fa9b5ec-eb7d-4b35-8243-6863b787d9b1.png)

### Requisitos da solução
* Oferecer hospedagem segura do banco de dados MySQL
* Conceder acesso seguro a um usuário administrativo
* Conceder acesso anônimo a usuários da Web
* Executar o site em uma instância t2.micro do EC2 e conceder acesso SSH (Secure Shell) aos administradores
* Fornecer alta disponibilidade ao site por meio de um balanceador de carga
* Armazenar informações de conexão do banco de dados no AWS Systems Manager Parameter Store
* Oferecer escalabilidade automática que usa um modelo de execução

### Os seguintes parâmetros são usados pela aplicação PHP para se conectar ao BD:
* /example/endpoint
* /example/username
* /example/password
* /example/database