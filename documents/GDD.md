# Game Design Document — Sinfonia de um Bardo Só

### Desenvolvido por:
Felipe Oliveira Barbosa Viana

## 1. Visão Geral

| Campo | Valor |
|---|---|
| **Título** | A Sinfonia do Bardo |
| **Gênero** | Plataforma 2D / Aventura |
| **Plataforma** | PC |
| **Público-alvo** | Fãs de jogos de plataforma clássicos |
| **Faixa etária** | Livre |
| **Modo de jogo** | Single-player |
| **Engine utilizada** | Unity ou Godot |

### 1.1 Conceito
*Sinfonia de um Bardo Só* é um jogo de plataforma 2D focado em precisão e gerenciamento das habilidade. O jogador controla um jovem bardo que utiliza acordes mágicos para atacar, imobilizar inimigos e se curar. O grande diferencial do jogo reside na metalinguagem sonora e visual: o mundo reage diretamente às ações musicais do jogador, transformando cenários mudos e acinzentados em ambientes repletos de cor e melodia à medida que o jogo progride.

### 1.2 Premissa
O último bardo do reino precisa cruzar um mundo completamente silenciado e acinzentado, utilizando seu alaúde mágico para derrotar as forças do silêncio, recuperar partituras perdidas e devolver o som e a vida ao seu lar.

---

## 2. História e Narrativa

### 2.1 Sinopse
O próspero e melódico mundo de "Harmonia" foi dominado pelo terrível Lorde do Silêncio. Invejoso da alegria e da música dos habitantes, o vilão utilizou um feitiço antigo para sugar toda a música do reino, transformando a fauna, a flora e as pessoas em criaturas mudas, apáticas e completamente cinzentas. Tom, o último bardo aprendiz do reino, conseguiu se esconder e proteger a sua maior relíquia: o seu alaúde mágico. Portando a única fonte de som restante no universo, Tom inicia uma jornada solitária para coletar as partituras perdidas e quebrar o feitiço do Silêncio.

### 2.2 O Mundo: Harmonia
O mundo é dividido em zonas temáticas que representam diferentes estágios da opressão do Lorde do Silêncio. Visualmente, o cenário evolui de acordo com o desempenho do jogador:
- **Estado Inicial:** Totalmente em tons de cinza, sem música de fundo, apenas com efeitos sonoros abafados.
- **Estado Purificado:** Cores vibrantes e saturadas retornam ao ambiente, e a trilha sonora ganha novos instrumentos e arranjos dinâmicos baseados no progresso do nível.

### 2.3 Personagens

#### Tom (O Protagonista)
- **Papel:** Jovem bardo aprendiz, sobrevivente do cataclismo musical.
- **Visual:** Traje clássico de bardo adaptado para agilidade, carregando sempre o seu alaúde mágico nas costas.
- **Motivação:** Provar o seu valor como bardo, salvar os habitantes de Harmonia e derrotar o Lorde do Silêncio.

#### Lorde do Silêncio (O Antagonista)
- **Papel:** O governante supremo da Fortaleza Muda.
- **Visual:** Uma figura imponente, envolta em mantos escuros e sombras táteis que absorvem qualquer vibração sonora ao seu redor.
- **Motivação:** Erradicar o barulho, o caos emocional e a música, instituindo uma ordem fria, estática e silenciosa.

---

## 3. Gameplay e Mecânicas Principais

### 3.1 Loop Principal (Core Loop)
```
[Explorar Fases e Desviar de Obstáculos] ➔ [Coletar Notas e Desbloquear habilidades] ➔ [Derrotar Inimigos e ganhar experiência] ➔ [Finalizar fases e Purificar o Cenário]
```

### 3.2 Sistema de Recursos: Mana Musical (Fôlego)
Para garantir a viabilidade técnica e o equilíbrio do jogo, todas as habilidades especiais de Tom consomem uma barra de **Mana**. 
- A barra é recarregada ativamente ao coletar notas musicais básicas pelas fases ou ao golpear inimigos com o ataque padrão.
- O gerenciamento desse recurso cria uma tomada de decisão estratégica: o jogador deve escolher entre gastar mana atacando à distância ou guardá-la para momentos de perigo para usar a cura.

### 3.3 Habilidades Musicais

| Habilidade | Descrição Mecânica | Impacto no Level Design | Comando (Exemplo) |
|---|---|---|---|
| **Rajada de Som** *(Ataque Padrão)* | Dispara um projétil rápido em formato de semínima (🎵). Funciona de forma similar à flor de fogo do Mario, quicando no chão até colidir com um inimigo. | Permite combater ameaças à distância e ativar interruptores musicais distantes. | Botão esquerdo do mouse |
| **Canção de Ninar** *(O Stun)* | Gasta mana para emitir uma onda circular suave que coloca os inimigos atingidos em sono profundo por 3 a 5 segundos. O inimigo não sofre dano, mas fica estático. | Com os inimigos paralizados você consegue fugir ou atacar eles causando dano crítico. | Botão direito do mouse |
| **Acorde da Vitalidade** *(A Cura)* | Tom para e canaliza uma melodia sagrada segurando o botão. Consome uma quantidade elevada de Mana Musical para restaurar um ponto de vida. | Pune o jogador que não gerencia bem a mana, pois ele precisa ficar vulnerável e parado durante a canalização. | Tecla R |

---

## 4. Colecionáveis e Progressão

O sistema de itens foi planejado para ser intuitivo, de fácil programação e diretamente ligado à exploração do cenário.

### 4.1 Economia das Fases
- **As Notas Douradas:** São o equivalente às moedas clássicas de plataforma. Ficam flutuando pelo cenário incentivando rotas de pulo. Ao juntar **50 Notas Douradas**, o jogador ganha automaticamente um Aumento na vida máxima ou um Upgrade Permanente na capacidade máxima da sua Barra de Mana.

### 4.2 Power-Ups (Evolução Temporária)
Mudar o estado do bardo altera sua jogabilidade e facilita a travessia:

1. **Palheta de Prata:** (média duração)
   - *Efeito:* Aumenta significativamente a cadência das Rajadas de Som.
2. **Amplificador Mágico:** (curta duração)
   - *Efeito:* Tom ganha um chapéu místico com chifres. Suas Rajadas de Som tornam-se notas gigantescas que causam o dobro de impacto, eliminam múltiplos inimigos em linha reta.

---

## 5. Mundo e Level Design

### 5.1 Estrutura dos Mundos

| Mundo | Nome | Cenário e Atmosfera | Inimigos Típicos | Mecânica/Gimmick Única |
|---|---|---|---|---|
| **1** | **A Floresta dos Sussurros** | Fase tutorial. Uma mata densa tomada por névoa cinzenta e caminhos lineares seguros. | **Slimes de Tinta Preta** (tentam apagar as Notas) e **Árvores Ranzinzas** (disparam gravetos). | Introdução aos comandos básicos e ao uso da Canção de Ninar como plataforma. |
| **2** | **O Desfiladeiro do Eco** | Desfiladeiros profundos com forte progressão vertical e plataformas móveis. | **Monstros de Pedra** que usam pratos de bateria pesados como escudos refletores. | Ataques frontais nos escudos inimigos refletem os projéteis contra o jogador. |
| **3** | **A Fortaleza Muda** | O castelo final do vilão. Arquitetura gótica, fria e completamente monocromática. | **Gárgulas Silenciosas** e **Guardas do Vácuo**. | **Ausência de Som Absoluta:** Não há música ambiente. Os únicos sons ouvidos são os efeitos sonoros gerados diretamente pelos poderes de Tom. |

### 5.2 A Dinâmica do Clímax Final
Ao confrontar o **Lorde do Silêncio** no topo da Fortaleza Muda, a batalha é travada em total silêncio. À medida que o jogador golpeia o chefe e destrói seus pontos fracos, a trilha sonora do jogo vai retornando, culminando em uma explosão de cores e som quando o vilão é finalmente derrotado.

---

## 6. Interface (UI / UX)

### 6.1 HUD na Tela
- **Canto Superior Esquerdo:** Três corações representando a saúde de Tom. Ao lado, uma barra horizontal azul brilhante representando a Mana Musical.
- **Canto Superior Direito:** Contador de Notas Douradas `[ 🎵 x 99 ]`.

### 6.2 Feedbacks Visuais e Sonoros (Game Feel)
- **Acerto Rítmico:** Inimigos derrotados soltam pequenas partículas de purpurina colorida.
- **Dano:** Quando Tom é atingido, uma nota musical desafinada e estridente toca e o personagem pisca em cinza.