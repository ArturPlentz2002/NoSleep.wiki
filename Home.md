# Bem vindo a Wiki do Pop-up Nosleep.

## Visão geral do Projeto

O objetivo do nosso software é proporcionar um ambiente prático, rápido e intuitivo para o envio e recebimento de feedbacks entre usuários, promovendo a comunicação e o reconhecimento mútuo em ambientes colaborativos.

Como diferencial, a aplicação é implementada como uma extensão em forma de pop-up no navegador, permitindo que o usuário interaja com o sistema sem sair do seu fluxo de trabalho. Além disso, ela é projetada para se integrar com ferramentas de comunicação já existentes, oferecendo uma experiência fluida e integrada ao ecossistema do usuário.

Essa solução visa estimular uma cultura de feedback contínuo, reduzir barreiras para o compartilhamento de reconhecimentos e facilitar o acompanhamento do desempenho e da colaboração em equipe.

## Escopo 

###  Funcionalidades incluídas no escopo:

-  Envio rápido de feedbacks positivos (ex: “Parabéns!”, “Boa contribuição!”).
-  Visualização de feedbacks recebidos por meio de um histórico.
-  Exibição de um ranking com os usuários mais reconhecidos.
-  Interface leve e acessível via pop-up da extensão.
-  Armazenamento temporário de dados localmente (sem backend).
-  Atualização dinâmica da interface usando React com Vite.
-  Suporte básico à privacidade: feedbacks não são compartilhados externamente.

###  Fora do escopo (por enquanto):

-  Autenticação de usuários (login com conta).
-  Armazenamento em nuvem ou persistência em banco de dados externo.
-  Painel de administração ou controle de moderação.
-  Geração de relatórios estatísticos ou gráficos.
-  Interface para dispositivos móveis.
-  Integrações completas com plataformas como Slack ou Teams (em fase de planejamento).

## Motivação

O feedback é uma das ferramentas mais valiosas para o crescimento individual e coletivo. Ele pode ser positivo, como um reconhecimento por um bom trabalho, ou construtivo, como uma sugestão de melhoria. Em ambos os casos, quando bem utilizado, o feedback fortalece equipes, melhora a comunicação e impulsiona resultados.

Apesar da sua importância, muitas vezes o feedback acaba sendo esquecido no dia a dia, seja por falta de tempo, de hábito ou de ferramentas que tornem esse processo mais simples.

Foi pensando nisso que criamos o **NoSleep** — uma extensão de navegador leve e prática, que permite enviar e receber feedbacks de forma rápida, direta e sem sair do seu fluxo de trabalho. Seja para agradecer, elogiar ou apontar algo que pode ser melhorado, o NoSleep torna essa troca mais acessível, constante e natural.

Porque dar feedback não precisa ser complicado — e não deveria acontecer só de vez em quando.

## Público-alvo

O NoSleep é voltado para pessoas e equipes que buscam melhorar a comunicação e o reconhecimento mútuo no ambiente digital, especialmente em contextos colaborativos.

### Quem se beneficia com o NoSleep:

- **Profissionais que trabalham remotamente** e precisam de uma forma rápida de trocar feedbacks sem sair de ferramentas como o navegador, Slack ou plataformas de gestão.
- **Estudantes e grupos acadêmicos** que desenvolvem projetos em equipe e desejam manter uma cultura de troca constante de opiniões e sugestões.
- **Times de empresas e startups** que valorizam a cultura do feedback contínuo e desejam uma solução leve e integrada ao fluxo de trabalho.
- **Usuários de ferramentas de colaboração online** que sentem falta de um canal direto e informal para reconhecimento e melhoria entre colegas.

O foco é atender pessoas que querem **trocar feedbacks positivos ou construtivos de forma prática, acessível e frequente**, sem a burocracia de sistemas complexos.

## Tecnologias principais

React - Biblioteca JavaScript para construção da interface do usuário 

TypeScript - Superset de JavaScript para tipagem estática 

Vite - Ferramenta de build e servidor de desenvolvimento rápido 

Axios - Cliente HTTP para integração com APIs 

## Documentos Técnicos
## Arquitetura do sistema 

### Arquitetura em Camadas 

- Camada de Apresentação (Interface do Usuário)
Responsável por exibir a interface gráfica e interagir com o usuário.

Construída com React + TypeScript, usando componentes reutilizáveis.

Exibe listas de feedbacks, botões de ação, formulários, rankings etc.

- Camada de Lógica de Aplicação (Controle)
Controla o comportamento da interface com base nas ações do usuário.

Contém funções, hooks e lógica de estado (useState, useEffect) para manipular dados e acionar reações.

Filtra o que vai para a visualização e quando.
- Camada de Dados (Modelo)
Responsável por armazenar e estruturar os dados da aplicação em memória.

Usa o estado do React para representar entidades como "feedback", "usuário", "ranking", etc.

Pode futuramente se conectar com APIs ou persistência local.

## Padrões do Modelo 

- Princípios SOLID 

- Padrão REST (planejado)
A estrutura da lógica está preparada para consumir e enviar dados via API REST no futuro.

## Guia de Instalação e Execução
### Como fazer deploy.

-Pré-requisitos
Certifique-se de ter as seguintes ferramentas instaladas:

Node.js (versão 16 ou superior): https://nodejs.org/

npm (vem junto com o Node)

Navegador Chrome (para rodar a extensão)

-Como rodar o projeto localmente 

Clone o repositório

git clone https://github.com/seu-usuario/nosleep.git
cd nosleep/feedback-extension
Instale as dependências

Acesse no navegador o endereço mostrado no terminal, geralmente:

arduino
Copiar
Editar
http://localhost:5173

-Como empacotar e instalar como extensão de navegador (Deploy local)
Build do projeto

bash
Copiar
Editar
npm run build
Uma pasta chamada dist será gerada. Ela contém a versão final da extensão.

Carregar no navegador (Chrome/Edge)

Vá em chrome://extensions/

Ative o modo Desenvolvedor

Clique em "Carregar sem compactação"

Selecione a pasta dist

## Gerência do Projeto

### Requisitos Funcionais (RF)

| Código  | Descrição                                                                 |
|---------|---------------------------------------------------------------------------|
| **RF01** | O sistema deve permitir que o usuário envie um feedback.                 |
| **RF02** | O sistema deve permitir que o usuário visualize os feedbacks recebidos.  |
| **RF03** | O sistema deve exibir um ranking com os usuários mais reconhecidos.      |
| **RF04** | O sistema deve abrir automaticamente um pop-up com a interface da extensão. |
| **RF05** | O sistema deve limitar o envio de feedbacks por sessão (ex: evitar spam). |
| **RF06** | O sistema deve identificar o usuário (por nome ou ID do sistema de comunicação). |
| **RF07** | O sistema deve destacar os 3 primeiros colocados no ranking.             |

---

### Requisitos Não Funcionais (RNF)

| Código   | Descrição                                                                  |
|----------|----------------------------------------------------------------------------|
| **RNF01** | A extensão deve ser leve, com tempo de carregamento inferior a 2 segundos. |
| **RNF02** | A interface deve ser responsiva e intuitiva.                              |
| **RNF03** | O código deve seguir boas práticas de desenvolvimento (ex: modularização). |
| **RNF04** | O sistema deve utilizar tecnologias modernas (React + Vite).              |
| **RNF05** | A extensão deve ser compatível com navegadores baseados em Chromium.      |
| **RNF06** | O sistema deve manter a privacidade dos dados dos usuários.               |
| **RNF07** | O sistema deve funcionar mesmo em ambientes com conexão limitada.         |

## Casos de uso

### Caso de Uso 01: Enviar Feedback

- **ID:** CU01  
- **Ator Principal:** Usuário  
- **Descrição:** Permite ao usuário enviar um feedback para outro colaborador.  
- **Pré-condições:** A extensão deve estar instalada e ativa no navegador.  
- **Fluxo Principal:**
  1. O usuário abre o pop-up da extensão.
  2. O usuário digita o nome do destinatário.
  3. O usuário escreve a mensagem de feedback.
  4. O usuário clica em “Enviar”.
  5. O sistema registra o feedback e exibe uma confirmação.

### Caso de Uso 02: Visualizar Feedbacks Recebidos

- **ID:** CU02  
- **Ator Principal:** Usuário  
- **Descrição:** Exibe ao usuário os feedbacks recebidos.  
- **Pré-condições:** O usuário deve estar identificado e possuir feedbacks recebidos.  
- **Fluxo Principal:**
  1. O usuário abre o pop-up.
  2. O sistema exibe uma lista dos feedbacks recebidos.

### Caso de Uso 03: Visualizar Ranking

- **ID:** CU03  
- **Ator Principal:** Usuário  
- **Descrição:** Mostra um ranking com os usuários mais reconhecidos com base na quantidade de feedbacks recebidos.  
- **Pré-condições:** O sistema deve conter dados de feedbacks enviados.  
- **Fluxo Principal:**
  1. O usuário abre o pop-up.
  2. O usuário acessa a aba de ranking.
  3. O sistema exibe o ranking geral.

## Histórias de usuário

### História 01: Envio de Feedback

**Como** colaborador,  
**quero** poder enviar um feedback rápido para um colega,  
**para que** eu possa reconhecer algo bom ou sugerir melhorias de forma direta.

### História 02: Recebimento de Feedback

**Como** usuário,  
**quero** visualizar os feedbacks que recebi,  
**para que** eu entenda como estou sendo percebido pelos meus colegas.

### História 03: Visualizar Ranking

**Como** colaborador,  
**quero** ver um ranking dos usuários mais reconhecidos,  
**para que** eu saiba quem está se destacando na equipe.

### História 04: Pop-up de Feedback

**Como** usuário,  
**quero** que a interface de feedback apareça automaticamente em um pop-up,  
**para que** eu não precise sair da minha rotina de trabalho para acessá-la.


### História 05: Identificação de Usuário

**Como** sistema,  
**quero** identificar o usuário logado automaticamente,  
**para que** os feedbacks enviados e recebidos sejam associados corretamente.

## Equipe 
- Arthur Blasi (Nome no gitHub: ArthurBlasi)
- Artur Plentz (Nome no gitHub: ArturPlentz2002)
- João Vitor Krampe (Nome no gitHub: JoaoKS1)
- Thiago Cardoso (Nome no gitHub: magotiti)
- Letícia Davi (Nome no gitHub: leticiadavinunes)

