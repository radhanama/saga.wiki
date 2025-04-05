# Gerdisc

## Breve Descrição
O **Gerdisc** é um sistema web voltado para a gestão acadêmica de programas de pós-graduação, com ênfase no gerenciamento de estudantes, dissertações, projetos de pesquisa, professores e demais informações correlatas.  
- **Função Principal:** Gerenciamento completo de dados acadêmicos, substituindo processos manuais (como planilhas) por uma solução integrada.  
- **Funções Específicas:**  
  - Operações de CRUD (criar, ler, atualizar, excluir) para usuários, estudantes, professores, dissertações, extensões, projetos, linhas de pesquisa e disciplinas.  
  - Importação de dados via arquivos CSV (estudantes e matérias cursadas).  
  - Geração de relatórios customizados e notificação de datas importantes (ex: defesa e qualificação).  
  - Dashboard com painéis específicos para coordenadores e estudantes, além de telas para consulta e atualização de perfis.  
- **Público-Alvo:**  
  - **Coordenadores:** Responsáveis por gerenciar o cadastro e as informações acadêmicas, elaborar relatórios e acompanhar o desempenho dos alunos.  
  - **Estudantes:** Usuários que acompanham suas informações acadêmicas, prazos e notificações, além de ter acesso a detalhes sobre dissertações e extensões.  
  - **Professores e Orientadores:** Que precisam atualizar e gerenciar seus dados, bem como acompanhar os projetos e dissertações dos alunos.  
- **Natureza do Programa:**  
  - Trata-se de um módulo de sistema em desenvolvimento, com funcionalidades já implementadas e outras em progresso, servindo como prova de conceito e ferramenta utilitária para a gestão acadêmica.  
- **Ressalvas:**  
  - O sistema ainda apresenta limitações conhecidas (como a ausência de algumas telas, validações específicas e testes completos) e pode requerer configurações adicionais (ex.: ajustes no CSV e mensagens de erro mais claras) para uso em ambiente de produção.

---

## Visão de Projeto

Esta seção apresenta cenários que ilustram tanto as intenções do projeto quanto o uso esperado, orientando seu desenvolvimento e evolução.

### Cenário Positivo 1
**Contexto:**  
Um coordenador acessa o sistema Gerdisc para gerenciar os dados dos alunos. Após realizar o login com suas credenciais, ele é direcionado para a tela principal onde encontra painéis distintos para cada funcionalidade (estudantes, professores, dissertações, projetos, etc.).  
**Fluxo:**  
1. O coordenador seleciona o painel de estudantes e visualiza a lista completa de alunos cadastrados.  
2. Clica em “Novo Estudante” e preenche o formulário com as informações necessárias, tais como matrícula, CPF, nome, e-mail, entre outros.  
3. Após confirmar o cadastro, uma mensagem de sucesso é exibida e o novo aluno é automaticamente adicionado à lista.  
4. O coordenador ainda pode importar dados via CSV, gerar relatórios e acessar outras funcionalidades, tudo de forma integrada e intuitiva.  
**Resultado Esperado:**  
O sistema executa todas as operações sem erros, demonstrando uma interface amigável e funcional que atende às necessidades do coordenador.

### Cenário Positivo 2
**Contexto:**  
Um estudante realiza o login no Gerdisc e acessa seu perfil para acompanhar suas informações acadêmicas.  
**Fluxo:**  
1. O estudante entra no sistema e é direcionado para um dashboard personalizado.  
2. Ele navega até o seu perfil, onde encontra detalhes atualizados como dados pessoais, disciplinas cursadas, dissertações associadas e prorrogações registradas.  
3. O estudante utiliza o sistema para consultar notificações sobre datas importantes (defesa e qualificação) e também para realizar pedidos de prorrogação, se necessário.  
4. A interface exibe as informações de forma clara, com as datas formatadas corretamente e os botões intuitivos para editar ou consultar dados adicionais.  
**Resultado Esperado:**  
O estudante consegue interagir de forma eficiente com o sistema, encontrando rapidamente as informações que precisa e realizando suas solicitações sem dificuldades.

### Cenário Negativo 1
**Contexto:**  
Durante o cadastro de um novo aluno, o coordenador tenta importar um arquivo CSV com dados de estudantes.  
**Fluxo:**  
1. O coordenador seleciona a opção de importar dados via CSV, mas o arquivo contém informações com formatação inadequada (por exemplo, campos com CPF duplicado ou data em formato incorreto).  
2. O sistema processa o arquivo e identifica erros de validação, retornando mensagens genéricas que não especificam exatamente qual campo está incorreto.  
3. Sem uma orientação clara sobre como corrigir os erros, o coordenador fica inseguro sobre a integridade dos dados importados e precisa realizar diversas tentativas de correção manualmente.  
**Resultado Esperado (Negativo):**  
O problema evidencia a necessidade de aprimorar as validações, mensagens de erro e a interface de importação CSV para evitar confusões e perda de tempo.

### Cenário Negativo 2
**Contexto:**  
Um professor tenta atualizar seu perfil no sistema, mas enfrenta dificuldades devido a limitações na interface de edição.  
**Fluxo:**  
1. O professor acessa o painel de professores e seleciona a opção para editar suas informações.  
2. Durante a atualização, alguns campos importantes (como CPF e matrícula) não permitem a edição ou não validam corretamente os dados inseridos, o que impede a conclusão da atualização.  
3. O sistema retorna uma mensagem de erro sem indicar claramente o que precisa ser corrigido, deixando o professor sem saber como proceder.  
**Resultado Esperado (Negativo):**  
Este cenário evidencia falhas na interface de edição e na validação dos dados, sugerindo a necessidade de melhorias para garantir uma experiência de usuário mais consistente e informativa.

---

## Documentação Técnica do Projeto

Esta seção reúne as informações técnicas necessárias para quem deseja reutilizar ou evoluir o Gerdisc.

### Especificação de Requisitos Funcionais e Não-Funcionais
- **Funcionais:**
  - Cadastro, atualização e remoção de usuários, estudantes, professores, dissertações, extensões, projetos, linhas de pesquisa e disciplinas.
  - Importação de dados via arquivos CSV (estudantes e matérias cursadas).
  - Geração de relatórios personalizados (alunos, datas de qualificação, defesa, etc.).
  - Notificações de datas relevantes para os estudantes.
- **Não-Funcionais:**
  - Interface responsiva e amigável, com suporte aos principais navegadores modernos.
  - Validação robusta dos dados tanto no front-end quanto no back-end.
  - Segurança no acesso através de autenticação (JSON Web Tokens) e controle de permissões.
  - Escalabilidade e manutenção facilitada, utilizando arquitetura N-tier.

### Modelo de Arquitetura e Dados
- **Arquitetura:**  
  O sistema adota uma arquitetura N-tier, dividida nas seguintes camadas:
  - **Modelo (Models):** Contém entidades, DTOs, enums e mappers que representam as tabelas do banco de dados.
  - **Apresentação (Controllers):** Exposição de endpoints REST para comunicação com o front-end.
  - **Serviços (Services):** Lógica de negócio e orquestração entre os controllers e o acesso aos dados.
  - **Dados (Data):** Repositórios e contexto do banco de dados, utilizando Entity Framework Core com PostgreSQL.
- **Tecnologias Utilizadas:**  
  - **Back-end:** ASP.NET Core, Entity Framework Core, PostgreSQL, Docker.  
  - **Front-end:** React, com estrutura organizada em componentes, páginas e estilos SCSS.
  - **Infraestrutura:** Jobs em segundo plano (Hangfire) para envio de e-mails e execução de tarefas periódicas.

### Modelo Funcional do Software
- **Fluxos Principais:**  
  - **Gestão de Usuários e Entidades:** CRUD para cada entidade (estudantes, professores, dissertações, projetos, etc.).  
  - **Importação e Validação de Dados:** Processamento de arquivos CSV com validações para evitar duplicidades e erros de formatação.  
  - **Interface e Usabilidade:** Painéis de visualização e formulários de cadastro/editoração que priorizam a experiência do usuário, conforme os protótipos e manuais fornecidos.

### Sobre o Código
- **Linguagens e Técnicas:**  
  - **Front-end:** React com componentes reutilizáveis, gerenciamento de estado e rotas.  
  - **Back-end:** ASP.NET Core com Entity Framework, utilizando boas práticas de injeção de dependências, separação de responsabilidades e testes (unitários e de integração).  
- **Comentários e Diretrizes:**  
  - Código comentado conforme as boas práticas para facilitar a manutenção e a evolução.
  - Diretivas e configurações específicas (ex.: Dockerfiles, scripts de migração) documentados para facilitar o setup do ambiente de desenvolvimento.

---

## Manual de Utilização para Usuários Contemplados

Esta seção oferece um guia detalhado para cada tipo de usuário (coordenadores, estudantes e professores), demonstrando como utilizar as principais funções do sistema.

### Guia de Instruções – Coordenador

**Tarefa A: Gerenciar Estudantes**  
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
1. **Login no Sistema:**  
   - Acesse a URL: `https://spica.eic.cefet-rj.br/gerdisc/`  
   - Insira suas credenciais e clique em "Login".  
2. **Acessar o Painel de Estudantes:**  
   - Após o login, clique na seção “Estudantes” no dashboard principal.  
3. **Cadastrar um Novo Estudante:**  
   - Clique no botão “Novo Estudante”.  
   - Preencha o formulário com as informações (Matrícula, CPF, Nome, E-mail, Data de Nascimento, etc.) seguindo a ordem indicada no manual do usuário.  
   - Clique em “Salvar” e aguarde a confirmação de cadastro.  
4. **Importar Dados via CSV:**  
   - Selecione a opção “Carregar CSV”.  
   - Escolha o arquivo CSV formatado corretamente e clique em “Carregar”.  
   - Verifique as mensagens de sucesso ou erro na tela.

**Exceções ou Potenciais Problemas:**  
- **CSV com erros:**  
  - Se o sistema indicar erros de validação, revise o arquivo CSV para corrigir formatações incorretas ou dados duplicados.  
- **Falha no Cadastro:**  
  - Caso algum campo não seja aceito (ex.: CPF inválido), o sistema exibirá uma mensagem de erro específica. Siga as instruções para corrigir o dado e tente novamente.

### Guia de Instruções – Estudante

**Tarefa B: Consultar Perfil e Notificações**  
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
1. **Login no Sistema:**  
   - Acesse a URL e insira suas credenciais fornecidas pelo coordenador.  
2. **Acessar o Dashboard Pessoal:**  
   - Após o login, você será direcionado para sua página inicial, onde poderá ver notificações sobre datas de defesa, qualificação e prorrogações.  
3. **Visualizar Perfil:**  
   - Clique no ícone ou link que leva ao seu perfil para visualizar informações pessoais, histórico acadêmico e detalhes de dissertações ou extensões.  
4. **Solicitar Prorrogação:**  
   - Caso precise de uma prorrogação, clique na opção “Novo Pedido de Prorrogação”, preencha o formulário e confirme sua solicitação.

**Exceções ou Potenciais Problemas:**  
- **Dados Desatualizados:**  
  - Se as informações apresentadas estiverem incorretas, entre em contato com o coordenador para solicitar atualização.  
- **Erro de Notificação:**  
  - Se não receber notificações importantes, verifique se há algum problema de conexão ou entre em contato com o suporte técnico.

### Guia de Instruções – Professor/Orientador

**Tarefa C: Atualizar Perfil e Gerenciar Informações Pessoais**  
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
1. **Login no Sistema:**  
   - Acesse o Gerdisc e insira suas credenciais.  
2. **Acessar a Seção de Professores:**  
   - No painel principal, clique na seção “Professores”.  
3. **Editar Perfil:**  
   - Selecione o professor desejado e clique no ícone de edição.  
   - Atualize os campos necessários (CPF, Matrícula, e-mail, etc.) e clique em “Atualizar”.  
4. **Verificar Mensagens de Sucesso:**  
   - Confirme se as alterações foram salvas com sucesso por meio da mensagem exibida.

**Exceções ou Potenciais Problemas:**  
- **Problemas de Validação:**  
  - Se o sistema não aceitar a alteração de determinados campos, verifique as regras de validação e ajuste os dados conforme indicado pela mensagem de erro.  
- **Dificuldade de Acesso:**  
  - Em caso de falha no acesso ou na atualização, contate o suporte técnico para resolução.