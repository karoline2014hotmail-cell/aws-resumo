# aws-resumo
projeto dio

projeto dio

O aws(Amazon Web services) Gerenciamento e armazenamento de projetos


Amazon Web Services (AWS) é a plataforma de computação em nuvem da Amazon. Ela oferece uma ampla gama de serviços como armazenamento, bancos de dados, redes, inteligência artificial, segurança e muito mais. É usada por empresas de todos os tamanhos para hospedar aplicações, armazenar dados, criar soluções escaláveis e reduzir custos com infraestrutura física.

🖥️ O que são instâncias EC2?
Amazon EC2 (Elastic Compute Cloud) é um dos serviços mais populares da AWS. Ele permite que você crie e gerencie servidores virtuais na nuvem, chamados de instâncias EC2. Essas instâncias funcionam como computadores remotos que você pode configurar com o sistema operacional, memória, CPU e armazenamento que quiser.

Principais características:

Flexibilidade: Você escolhe o tipo de instância conforme sua necessidade (mais memória, mais CPU, etc.).
Escalabilidade: Pode aumentar ou reduzir recursos conforme a demanda.
Controle total: Você gerencia o ambiente como se fosse um servidor físico.
Pagamento sob demanda: Paga apenas pelo tempo de uso.

🔍 TIPOS DE INSTANCIAS EC2
A AWS oferece vários tipos de instâncias, agrupadas por famílias, cada uma otimizada para diferentes tipos de carga de trabalho3:

USo geral                     Equilíbrio entre CPU, memória e rede	      Sites, servidores de aplicação
Otimizada para computação	  Alta performance de CPU	                 Processamento em lote, simulações
Otimizada para memória	      Aplicações que exigem muita RAM	         Bancos de dados, análises em tempo real
Otimizada para armazenamento  Operações de I/O intensas	             Big data, armazenamento em cache

GERENCIAMENTO DE INSTANCIAS EC2

Gerenciar instâncias EC2 envolve controlar o ciclo de vida, desempenho, segurança e automação dos servidores virtuais na nuvem. Abaixo estão os principais aspectos:

1. Ciclo de Vida da Instância

Criar: Escolher tipo de instância, sistema operacional (AMI), armazenamento (EBS), e configurações de rede.
Iniciar/Parar/Reiniciar: Controlar o estado da instância conforme a necessidade.
Encerrar: Finalizar a instância e liberar recursos.

2. Monitoramento e Métricas
Amazon CloudWatch: Monitora CPU, memória, disco, rede e permite configurar alarmes para eventos críticos.
AWS Systems Manager: Executa comandos remotos, aplica patches e coleta inventário de software.

Armazenamento na Nuvem com EBS e S3
1) Amazon EBS (Elastic Block Store)
O EBS é um armazenamento em bloco usado principalmente com instâncias EC2. Ele funciona como um disco rígido virtual que você pode anexar a um servidor na nuvem.

Características:

Persistente: Os dados permanecem mesmo após desligar a instância EC2.
Alta performance: Ideal para bancos de dados, sistemas de arquivos e aplicações que exigem leitura/escrita rápida.
Tipos de volume: gp3 (uso geral), io2 (alta performance), st1/sc1 (otimizados para throughput).
Backup: Pode criar snapshots (cópias de segurança) facilmente.

Casos de uso:

Hospedagem de sistemas operacionais.
Bancos de dados relacionais (MySQL, PostgreSQL).
Aplicações empresariais que exigem alta IOPS.

2) Amazon S3 (Simple Storage Service)
O S3 é um serviço de armazenamento de objetos. Ele é ideal para armazenar arquivos como imagens, vídeos, documentos, backups e dados estáticos.

Características:

Altamente escalável: Armazena desde poucos arquivos até petabytes de dados.
Durabilidade de 99.999999999% (11 noves).
Classes de armazenamento: Standard, Intelligent-Tiering, Glacier (arquivamento), entre outras.
Controle de acesso: Permissões granulares com políticas IAM e ACLs.
Integração fácil: Com outros serviços da AWS como Lambda, CloudFront, Athena.

Casos de uso:

Armazenamento de arquivos estáticos para sites.
Backups e logs.
Data lakes e análise de dados.
Compartilhamento de arquivos entre sistemas.

Com todas essas funcionalidades a aws nos ajuda a otimizar o nosso trabalho e assim nos auxiliar nos nossos trabalhos.
