# Problemas que o projeto visa resolver

* Aplicação manual das entidades na tabela;
* Má otimização do tempo com o registro manual via planilhas;
* Maior chance de erros com preenchimento de dados;
* Dificuldade com filtragem de dados;
* Baixo nível de organização;
* Baixo controle do fluxo de informações de alunos;
* Poluição de dados aparentes;
* Em suma, a manipulação de dados de todos os períodos numa única planilha compartilhada.

# Pessoas que o projeto visa ajudar

O projeto tem como objetivo atender um único grupo de pessoas:

1. Servidores da REC: Serão de fato os atores deste sistema, realizam todo o acompanhamento e controle de cada uma das entidades no contexto.

# Benefícios do projeto

Desenvolvendo um sistema voltado às problemáticas levantadas pelos servidores do setor, os benefícios esperados são:

* Dados organizados e com centralização por entidade;
* Fácil filtragem de dados;
* Redução de processos manuais e minimização de erros.
* Atendimentos mais eficazes nos chamados de estágio realizados por alunos;

# Produtos Semelhantes

* Sistemas de gestão acadêmica como Moodle, com claras limitações no processo de estágio;
* A própria adoção de planilhas, com as limitações citadas.

# Personas

* Marta, relacionamento entre setores: Precisa acompanhar os alunos e empresas envolvidas no processo de estágio visando a geração de relatórios de desempenho. Percebe que demanda tempo a busca por informações específicas, relata a baixa personalização de filtros existentes no esquema atual;
* Jorge, coordenador do setor de estágios: Uma das pessoas responsáveis por gerenciar o montante de dados. Diz respeito a "mudanças fantasmas" nos dados da planilha compartilhada, com informações sumindo, ou com modificações repentinas que não representam o contexto real.

# Soluções Encontradas

* Desenvolvimento de uma API modular com integração a sistemas existentes;
* Modelagem de entidades que refletem as interações entre alunos, orientadores, empresas e estágios;
* Implementação de camadas de controle para automação de processos e redução de erros.

# Diferencial do Projeto

O diferencial do projeto ocorre com a construção de um sistema personalizada para as necessidades da REC, capaz de gerenciar alunos, empresas, estágios e orientadores em um sistema colaborativo com maior controle e menor margem para erros.

# Backlog do Projeto

| ID  | História do Usuário                                                                                     | MoSCoW             | Importância | RoadMap   |
|:----:|:-----------------------------------------------------------------------------:|:----------------:|:-------------:|:---------:|
| 1   | Controlar informações de alunos para organizar os processos de estágio                     | Must have          | Alta        | Sprint 1  |
| 2   | Controlar informações de orientadores para organizar os processos de estágio               | Must have          | Alta        | Sprint 1  |
| 3   | Controlar informações de empresas para organizar os processos de estágio                   | Must have          | Alta        | Sprint 1  |
| 4   | Controlar informações de estágio para garantir o ingresso de alunos no mercado de trabalho | Must have          | Alta        | Sprint 1  |
| 5   | Filtrar os dados dos estágios por meio de informações como: por aluno, orientador, empresa, ou status   | Should have        | Média       | Sprint 2  |
| 6   | Fácil usabilidade e controle dos dados dispostos                                                       | Could have         | Média       | Sprint 3  |
| 7   | Garantir que os dados estejam centralizados, evitando inconsistências que surgem com o uso de planilhas manuais | Could have         | Média       | Sprint 3  |
| 8   | Validar os dados inseridos, impedindo inconsistências como um mesmo aluno exercer múltiplos processos de estágio em paralelo | Won’t Have for Now | Baixa       | -         |
