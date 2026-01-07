# 🃏 CALCULADORA PONTINHO

Uma aplicação web moderna, vibrante e totalmente responsiva projetada especificamente para facilitar a contagem de pontos em partidas de baralho, com foco especial no jogo **Pontinho**.

## 📱 Visão Geral
A **Calculadora Pontinho** foi desenvolvida pensando na praticidade durante o lazer. Embora funcione em qualquer navegador, sua interface foi **prioritariamente otimizada para dispositivos móveis (Android/iOS)**, permitindo que os jogadores acompanhem a pontuação diretamente de seus smartphones na mesa de jogo.

> **Nota:** Este é um aplicativo para fins de **recreação e entretenimento**. Não utiliza banco de dados; todas as informações são processadas em tempo real e reiniciadas a cada nova sessão para garantir leveza e privacidade.

---

## ✨ Funcionalidades Principais

- **Configuração Flexível:** Suporta de 2 a 12 jogadores por partida.
- **Interface Animada:** Design alegre e intuitivo com ícones temáticos e feedback visual constante.
- **Gestão de Nomes:** Restrição inteligente de nomes (máximo 9 caracteres) para garantir que a tabela de pontos permaneça legível em telas pequenas.
- **Sincronização de Visualização:** Sistema de rolagem horizontal única que mantém nomes, rodadas, inputs e totais perfeitamente alinhados, evitando confusão visual.
- **Controle de "Estouros":** Marcador visual de bomba (💣) com contador de quantas vezes cada jogador ultrapassou o limite de 100 pontos.
- **Histórico de Rodadas:** Tabela detalhada que mostra o desempenho rodada a rodada.
- **Anúncio de Campeão:** Pop-up comemorativo automático quando a condição de vitória é atingida.

---

## 🕹️ Lógica do Jogo (Regras Implementadas)

O aplicativo automatiza a complexa contagem do jogo Pontinho:

1.  **O Limite dos 100 Pontos:** A pontuação acumulada de um jogador não pode ultrapassar 100 pontos.
2.  **A Regra do Estouro (Explosão):**
    *   Sempre que um jogador soma mais de 100 pontos em uma rodada, ele "estoura".
    *   O aplicativo identifica automaticamente o jogador (ou jogadores) que estourou.
    *   O contador de bombas (💣) do jogador é incrementado.
    *   A pontuação desse jogador é resetada para o valor do **segundo jogador com a maior pontuação** que ainda está abaixo do limite.
3.  **Condição de Vitória:**
    *   O jogo identifica o campeão quando todos os jogadores, exceto um, ultrapassam a barreira dos 100 pontos na mesma rodada.
    *   Um modal de celebração é exibido, permitindo reiniciar a partida com os mesmos nomes ou configurar um novo grupo.

---

## 🛠️ Tecnologias Utilizadas

- **React 19**: Biblioteca principal para construção da interface.
- **TypeScript**: Garantia de robustez e segurança na lógica de cálculo.
- **Tailwind CSS**: Estilização responsiva e moderna com animações fluidas.
- **Lucide/Emoji Icons**: Elementos visuais para uma experiência lúdica.

---

## 🚀 Como Executar

Como o projeto é um SPA (Single Page Application) moderno:

1. Clone o repositório.
2. Certifique-se de ter um ambiente que suporte módulos ES6.
3. Abra o `index.html` através de um servidor local (Live Server ou similar).

---

## 🎨 Design & Experiência do Usuário (UX)

O aplicativo utiliza uma paleta de cores inspirada em mesas de jogos clássicas (verde cassino), com toques de amarelo vibrante para ações principais. A tipografia 'Fredoka' e 'Outfit' foi escolhida para passar uma sensação de modernidade e diversão, sem perder a clareza necessária para a leitura de números.

---
*Desenvolvido para tornar suas noites de jogos mais simples e divertidas!* 🃏✨