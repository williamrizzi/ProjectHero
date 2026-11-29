# Project Hero

Este jogo foi desenvolvido como parte da disciplina de Programação 2, com o objetivo de criar uma experiência multiplayer para Windows utilizando a Unreal Engine 5. Nele, os jogadores controlam um trio de aventureiros que trabalham em equipe para enfrentar inimigos em um jogo de sobrevivência cooperativo de 5 ondas.

Comandos de jogo:
- W A S D - Controle do personagem
- Q - Skill 1
- E - Skill 2
- R - Ultimate
- Mouse1 - Auto-Attack
- Mouse - Mira do personagem

---

## Estrutura do Projeto

| Arquivo                           | Descrição                                                     |
|-----------------------------------|---------------------------------------------------------------|
| `BP_Knight BP_Ranger BP_Witch`    | Gerencia os comandos de movimentação e Ataques dos jogadores. |
| `AB_Knight AB_Ranger AB_Witch`    | Controla as animações e eventos dos jogadores.                |
| `BP_Enemy_Base`                   | Configura os estados básicos dos inimigo e barra de vida.     |
| `BP_GameMode`                     | Gerencia a conexão entre os jogadores e seleção de personagem.|
| `BP_GameMode_CharacterSelect`     | Gerencia a tela de seleção de personagem.			    |
| `BP_GameMode_Map1`                | Gerencia o fluxo de inimigos e condições de vitória e derrota.|
| `BP_PlayerState`                  | Gerencia o fluxo de dados de cada player em sua sessão local. |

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
- [x] Conjuração de Ataques / Particulas
- [x] Level Design
- [x] IA inimigos (Minion, Sorcerer, Boss)
- [x] Game Controller
- [x] Transição de levels
- [x] Interface / Tela de seleção de personagem

---

## Link para a Build

https://drive.google.com/file/d/1FAK8XjkincqX24BlbSWBtwyS8RR16Foa/view?usp=sharing

---

## Vídeo de Apresentação

TBD

---

## Referências e/ou créditos

 Caso o projeto utilize assets com licença ou baseados em tutoriais, cite as fontes aqui.

 - Free use Models by Kay Lousberg — [https://kaylousberg.itch.io/]
 - William Rizzi (autor) - Game Design e Programação

---

## Comentários Finais 

 O projeto está em seu primeiro teste público, ou seja, pode conter bugs e problemas de performance. Contém apenas o conteúdo pré estabelecido na disciplina para entrega na data final.
Este jogo desenvolvido utiliza um sistema multiplayer local composto por um Host e dois Clients, utilizando as ferramentas básicas de replicação e comunicação oferecidas pela Unreal Engine. Atualmente, o projeto não possui mecanismos específicos de segurança ou validação de requisições simultâneas, o que pode gerar alguns problemas relacionados à sincronização e à integridade dos dados.

Atualmente, existe a possibilidade de ocorrerem condições de corrida caso os dois jogadores tentem causar praticamente ao mesmo tempo. Como o jogo ainda não possui um sistema de verificação coletiva para identificar requisições duplicadas, ambos os clientes podem tentar executar a mesma ação. Dependendo de como a coleta está implementada e da autoridade do Host, isso pode resultar em inconsistências, como os dois jogadores acreditarem que causaram o dano.

Atualmente, o jogo não possui mecanismos específicos de segurança contra trapaças. Como são utilizadas as ferramentas básicas de multiplayer da Unreal Engine, não existem validações adicionais para garantir que todas as ações solicitadas pelos clientes sejam legítimas. Dessa forma, um cliente modificado poderia tentar enviar requisições indevidas, alterar informações locais ou solicitar ações que não deveriam ser permitidas. A ausência de verificações mais rigorosas aumenta o risco de comportamentos incorretos, já que o sistema ainda não conta com uma camada de segurança dedicada para validar as ações dos jogadores.

O multiplayer atual atende à proposta básica de comunicação entre um Host e dois Clients, porém ainda apresenta limitações relacionadas à segurança, à consistência dos dados e ao tratamento de ações simultâneas. Como possíveis melhorias futuras, seria interessante implementar validações centralizadas no Host, garantindo que ações como coleta de recursos sejam processadas apenas uma vez e que os clientes não tenham autoridade para definir diretamente informações importantes do jogo.

---

## Data de inicio do Projeto

9 de Outubro de 2026.

## Entrega e Finalização desta Versão do Projeto

27 de Novembro de 2026.


 