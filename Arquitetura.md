
# Estrutura de pastas do projeto

<p>Visão macro</p>

![Pastas visão macro](https://github.com/4SOAT-G48/TechChallengeDocs/blob/main/imgs/Diagrams/Architecture/ProjectFolderStructure.png)

<p>Pastas com as descrições do conteúdo de cada pasta</p>

![Pastas visão detalhada](https://github.com/4SOAT-G48/TechChallengeDocs/blob/main/imgs/Diagrams/Architecture/ProjectFolderStructureDescription.png)


# Diagrama de classes

<p>Este diagrama é apenas para mostrar como as classes se relacionam entre si.</p>

![Diagrama de classe genérico](https://github.com/4SOAT-G48/TechChallengeDocs/blob/main/imgs/Diagrams/Architecture/ProjectGenericClass.png)

# Clean architeture

<p>O projeto foi inicialmente criado visando a arquitetura Port and Adapters, neste momento foi evoluída a arquitetura do projeto para seguir também a estrutura da Clean Architecture.</p>

![Diagrama de classe focado na clean architecture](https://github.com/4SOAT-G48/TechChallengeDocs/blob/main/imgs/Diagrams/Architecture/ApplicationArchitectureAfterCleanArchitecture.png)

# Kubernetes Infrastructure

<p>A infraestrutura do projeto foi dividida em dois arquivos de deployment Kubernetes onde definimos 3 replicas para a API principal e 1 replica para o banco de dados em Postgres.</p>

![Diagrama das pastas e arquivos yaml para o Kubernetes](https://github.com/4SOAT-G48/TechChallengeDocs/blob/main/imgs/Diagrams/Architecture/KubernetesInfrastructure.png)