# ♠️ Blackjack 21

Um jogo de cartas baseado no clássico Blackjack (21), desenvolvido com HTML, CSS e JavaScript puro.

O objetivo é vencer a banca acumulando cartas com valores o mais próximo possível de 21, sem ultrapassar esse limite.

O jogo apresenta uma interface moderna com temática tecnológica, visual escuro, detalhes em neon e elementos inspirados em cassinos digitais.

## 🎮 Como jogar

Cada jogador recebe duas cartas, assim como a banca. O objetivo é conseguir uma pontuação maior que a da banca, sem ultrapassar 21 pontos.

### Ações disponíveis

- **Pedir (Hit):** recebe mais uma carta.
- **Parar (Stand):** encerra sua vez e permite que a banca jogue.
- **Dobrar (Double Down):** dobra o valor da aposta e recebe exatamente mais uma carta.

### Controles do teclado

- **H:** pedir uma carta.
- **S:** parar.
- **D:** dobrar a aposta.
- **Enter:** distribuir as cartas ou iniciar uma nova rodada.

## ✨ Funcionalidades

- Sistema de apostas com fichas de 10, 20, 50, 100 e 500.
- Saldo inicial de 1.000 fichas.
- Baralho tradicional de 52 cartas.
- Embaralhamento utilizando o algoritmo Fisher-Yates.
- Distribuição animada de cartas.
- Cartas da banca inicialmente ocultas.
- Cálculo automático da pontuação das mãos.
- Sistema inteligente de valores para o Ás (1 ou 11).
- Identificação de Blackjack natural.
- Opção de dobrar a aposta.
- Sistema de pagamentos e recompensas.
- Histórico das últimas ações.
- Estatísticas de rodadas, vitórias, derrotas e empates.
- Sistema de persistência de dados com LocalStorage.
- Efeitos sonoros para as ações do jogo.
- Música de fundo gerada proceduralmente.
- Controles para ativar e desativar os sons e a música.
- Reembaralhamento automático quando restam menos de 15 cartas.
- Sistema de reinicialização do saldo.

## 📜 Regras do jogo

1. O objetivo é chegar o mais próximo possível de 21 pontos, sem ultrapassar esse valor.
2. Cartas numéricas valem seu próprio número.
3. Valete (J), Dama (Q) e Rei (K) valem 10 pontos.
4. O Ás vale 11 pontos, mas passa automaticamente a valer 1 quando necessário para evitar que a mão ultrapasse 21.
5. A banca compra cartas enquanto possuir 16 pontos ou menos.
6. A banca para ao atingir 17 pontos ou mais, inclusive 17 soft.
7. Blackjack natural é formado por um Ás e uma carta de valor 10 nas duas primeiras cartas.
8. Blackjack natural paga 3:2.
9. Vitórias comuns pagam 1:1.
10. Em caso de empate, a aposta é devolvida.
11. A opção de dobrar só está disponível nas duas primeiras cartas e concede exatamente mais uma carta.

## 💰 Sistema de apostas

O jogador começa com um saldo de 1.000 fichas.

| Ficha | Valor |
|---|---:|
| Azul | 10 |
| Verde | 20 |
| Laranja | 50 |
| Roxa | 100 |
| Vermelha | 500 |

Também é possível:
- Limpar a aposta atual.
- Repetir a última aposta.
- Dobrar a aposta durante a rodada, respeitando as regras.
- Reiniciar o jogo com 1.000 fichas quando o saldo for insuficiente.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura e organização dos elementos.
- **CSS3:** interface, responsividade, animações e efeitos visuais.
- **JavaScript:** regras do Blackjack, gerenciamento das rodadas e sistema de apostas.
- **Web Audio API:** geração de efeitos sonoros e música procedural.
- **LocalStorage:** armazenamento do saldo, estatísticas e preferências do jogador.
- **Crypto API:** geração de números aleatórios para o embaralhamento, quando disponível.

## 🚀 Como executar

O projeto não exige instalação de dependências ou servidor backend.

1. Baixe ou clone o repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno.
4. Escolha suas fichas para realizar uma aposta.
5. Clique em **Distribuir** para iniciar a rodada.

## 📁 Estrutura do projeto

```text
blackjack-21/
│
└── index.html
```

Todo o projeto está concentrado em um único arquivo HTML, contendo os estilos CSS e scripts JavaScript.

## 🏆 Objetivo

Vença a banca, administre suas fichas e acumule vitórias utilizando estratégia e raciocínio.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

**Será que você consegue chegar aos 21 pontos e superar a banca?**
