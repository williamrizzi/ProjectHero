# Project Hero

Este jogo foi desenvolvido como parte da disciplina de Programação 2, com o objetivo de criar uma experiência multiplayer para Windows utilizando a Unreal Engine 5. Nele, os jogadores controlam um trio de aventureiros que trabalham em equipe para enfrentar inimigos, ajudar os moradores locais, descobrir segredos e explorar um mundo de fantasia em uma aventura cooperativa com elementos clássicos de RPG.

---

## Estrutura do Projeto

| Arquivo                           | Descrição                                                     |
|-----------------------------------|---------------------------------------------------------------|
| `BP_Knight BP_Ranger BP_Witch`    | Gerencia os comandos de movimentação e Ataques dos jogadores. |
| `AB_Knight AB_Ranger AB_Witch`    | Controla as animações e eventos dos jogadores.                |
| `BP_GameMode`                     | Gerencia a conexão entre os jogadores e seleção de personagem.|

---

## Informações Técnicas

- **Engine:** Unreal Engine 5.8.2
- **Linguagem:** Blueprint
- **Dependências:** None
- **Plataforma-alvo:** Windows

---

## Checklist de Requisitos

- [x] Sistema de movimentação do personagem  
- [x] Sistema de Animação
- [ ] Conjuração de Ataques / Particulas
- [ ] Level Design
- [ ] IA inimigos 
- [ ] Game Controller
- [ ] Transição de leveis
- [ ] Sincronização total
- [ ] Interface / Tela de seleção de personagem

---

## Link para a Build

TBD

---

## Vídeo de Apresentação

TBD

---

## Referências e/ou créditos

 Caso o projeto utilize assets com licença ou baseados em tutoriais, cite as fontes aqui.

 - Free use Models by Kay Lousberg — [https://kaylousberg.itch.io/]

---

## Comentários Finais 

 O projeto está em seu primeiro teste público, ou seja, pode conter bugs e problemas de performance. Contém apenas o conteúdo pré estabelecido na disciplina para entrega na data final.
Este jogo desenvolvido utiliza um sistema multiplayer local composto por um Host e dois Clients, utilizando as ferramentas básicas de replicação e comunicação oferecidas pela Unreal Engine. Atualmente, o projeto não possui mecanismos específicos de segurança ou validação de requisições simultâneas, o que pode gerar alguns problemas relacionados à sincronização e à integridade dos dados.

Atualmente, existe a possibilidade de ocorrerem condições de corrida caso os dois jogadores tentem causar praticamente ao mesmo tempo. Como o jogo ainda não possui um sistema de verificação coletiva para identificar requisições duplicadas, ambos os clientes podem tentar executar a mesma ação. Dependendo de como a coleta está implementada e da autoridade do Host, isso pode resultar em inconsistências, como os dois jogadores acreditarem que causaram o dano.

Atualmente, o jogo não possui mecanismos específicos de segurança contra trapaças. Como são utilizadas as ferramentas básicas de multiplayer da Unreal Engine, não existem validações adicionais para garantir que todas as ações solicitadas pelos clientes sejam legítimas. Dessa forma, um cliente modificado poderia tentar enviar requisições indevidas, alterar informações locais ou solicitar ações que não deveriam ser permitidas. A ausência de verificações mais rigorosas aumenta o risco de comportamentos incorretos, já que o sistema ainda não conta com uma camada de segurança dedicada para validar as ações dos jogadores.

O multiplayer atual atende à proposta básica de comunicação entre um Host e dois Clients, porém ainda apresenta limitações relacionadas à segurança, à consistência dos dados e ao tratamento de ações simultâneas. Como possíveis melhorias futuras, seria interessante implementar validações centralizadas no Host, garantindo que ações como coleta de recursos sejam processadas apenas uma vez e que os clientes não tenham autoridade para definir diretamente informações importantes do jogo.

---

## Data de inicio do Projeto

9 de outubro de 2026.


 