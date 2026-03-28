# Simulador de Série de Fourier — Onda Quadrada

Simulador interativo para visualização da decomposição de uma onda quadrada em harmônicos senoidais, desenvolvido como material didático para cursos de Engenharia de Computação e Segurança da Informação.

---

## O que é a Série de Fourier

Em 1822, o matemático e físico francês **Jean-Baptiste Joseph Fourier** demonstrou que qualquer função periódica — por mais complexa que seja — pode ser representada como uma **soma (possivelmente infinita) de funções seno e cosseno** com frequências múltiplas inteiras de uma frequência fundamental.

Essa ideia é a base da análise espectral e tem aplicações diretas em processamento de sinais, compressão de dados, telecomunicações, análise de circuitos e muito mais.

A forma geral da série é:

```
f(t) = a₀/2 + Σ [ aₙ cos(nωt) + bₙ sin(nωt) ]
```

onde os coeficientes `aₙ` e `bₙ` determinam o peso de cada harmônico na composição do sinal original.

---

## A Onda Quadrada e seus Harmônicos

A onda quadrada é um caso clássico e didaticamente rico porque:

- É uma função **descontínua** (tem saltos abruptos entre +1 e -1)
- Sua série de Fourier contém **apenas harmônicos ímpares** (1ª, 3ª, 5ª, 7ª... ordem)
- A amplitude de cada harmônico decai como **1/k** (harmônico de ordem k)
- Não há componente de cosseno — apenas senos (função ímpar)

A expressão exata é:

```
f(t) = (4/π) × [ sin(ωt)/1  +  sin(3ωt)/3  +  sin(5ωt)/5  +  sin(7ωt)/7  + ... ]
```

ou de forma compacta:

```
f(t) = (4/π) × Σ  sin((2k-1)ωt) / (2k-1)     para k = 1, 2, 3, ...
```

Cada termo dessa soma é um **harmônico**: uma senóide com frequência múltipla inteira ímpar da fundamental. O simulador permite adicionar esses termos um a um e observar como a soma converge progressivamente para a forma quadrada.

---

## Por que só harmônicos ímpares?

A onda quadrada é uma **função ímpar** (simétrica em relação à origem) e possui **simetria de meia onda**: a segunda metade do período é o negativo da primeira. Essas duas propriedades juntas implicam que:

- Os coeficientes `aₙ` (cossenos) são todos zero — restam só os senos
- Os coeficientes dos harmônicos pares também são zero

O resultado é que apenas as frequências `f₀, 3f₀, 5f₀, 7f₀, ...` participam da composição.

---

## O Fenômeno de Gibbs

Ao aumentar o número de harmônicos, é possível observar um **overshoot (ultrapassagem)** de aproximadamente **9% da amplitude** nas bordas da onda — imediatamente antes e depois de cada transição abrupta. Esse comportamento é conhecido como **fenômeno de Gibbs**, descoberto por Henry Wilbraham (1848) e redescoberto por J. Willard Gibbs (1899).

O fenômeno de Gibbs é uma propriedade intrínseca da reconstrução de funções **descontínuas** por séries de Fourier:

- O overshoot **não diminui** conforme N aumenta — ele apenas se comprime lateralmente
- A área do pico lateral tende a zero, mas sua altura permanece ~9%
- A série converge no sentido da **norma L²** (energia total), mas não converge **uniformemente** nos pontos de descontinuidade

Isso tem implicações práticas em processamento de sinais: filtros passa-baixa ideais (que cortam abruptamente no domínio da frequência) produzem artefatos de Gibbs no domínio do tempo — problema relevante em áudio digital, imagens e comunicações.

---

## Como usar o simulador

### Requisitos

Nenhum. O arquivo `simulador_fourier.html` é completamente autônomo — basta abrir em qualquer navegador moderno (Chrome, Firefox, Edge, Safari). Não requer internet, servidor ou instalação.

### Interface

```
┌─────────────────────────────────────────────────────┐
│  Fórmula matemática da série                        │
├──────────────────────┬──────────────────────────────┤
│  Slider: N harmôn.   │  Slider: velocidade anim.    │
├─────────────────────────────────────────────────────┤
│  Atalhos rápidos: 1 · 3 · 5 · 10 · 20 · 50         │
├──────────────────────┬──────────────┬───────────────┤
│  Harmônico mais alto │ Freq. máxima │ Erro RMS      │
├─────────────────────────────────────────────────────┤
│                                                     │
│              CANVAS — visualização                  │
│   vermelho: onda quadrada ideal                     │
│   roxo:     aproximação de Fourier                  │
│   verde:    harmônicos individuais (N ≤ 12)         │
│                                                     │
├─────────────────────────────────────────────────────┤
│  Texto explicativo contextual                       │
└─────────────────────────────────────────────────────┘
```

### Controles

| Controle | Função |
|---|---|
| Slider **N** (1–50) | Define quantos harmônicos são somados |
| Slider **velocidade** (0–3×) | Controla a animação; valor 0 pausa |
| Chips de atalho | Salta diretamente para N = 1, 3, 5, 10, 20, 50 |

### Métricas exibidas

| Métrica | Descrição |
|---|---|
| Harmônico mais alto | Ordem do último harmônico incluído (sempre ímpar: 2N-1) |
| Frequência máxima | Múltiplo de f₀ do harmônico mais alto |
| Erro RMS residual | Raiz do erro quadrático médio entre a soma e a onda ideal |

### Visualização

As três curvas exibidas são:

- **Vermelho tracejado** — onda quadrada ideal (referência matemática perfeita)
- **Roxo sólido** — soma dos N primeiros harmônicos de Fourier
- **Verde semitransparente** — cada harmônico individual (visível apenas para N ≤ 12, para não poluir o gráfico)

O eixo horizontal representa um período completo T, com marcações em T/4, T/2 e 3T/4.

---

## Roteiro de aula sugerido

### Passo 1 — Motivação (N = 1)
Inicie com N = 1. A curva roxa é idêntica a sin(ωt). Pergunte aos alunos: *"Esta senoide tem algo a ver com uma onda quadrada?"* A resposta intuitiva é não — e é justamente aí que reside a magia de Fourier.

### Passo 2 — Primeiros harmônicos (N = 3 e 5)
Avance para N = 3 e N = 5. O topo começa a achatar, os flancos ficam mais inclinados. Os harmônicos verdes individuais são visíveis — mostre como cada um contribui de forma diferente.

### Passo 3 — Convergência visível (N = 10)
Em N = 10 a forma quadrada já é inconfundível. Este é o momento ideal para introduzir o **fenômeno de Gibbs**: o overshoot nas bordas já é claramente visível. Pergunte: *"Por que há esse pico? Será que ele some com mais harmônicos?"*

### Passo 4 — Gibbs não desaparece (N = 20 e 50)
Compare N = 20 com N = 50. O erro RMS cai (a curva fica mais precisa no geral), mas o pico de Gibbs continua com a mesma altura (~9%). Isso demonstra que a convergência é em energia, não pontual nas descontinuidades.

### Passo 5 — Discussão
- Por que sinais reais nunca são perfeitamente quadrados?
- O que acontece quando um sinal quadrado passa por um filtro passa-baixa?
- Qual a relação entre largura de banda e fidelidade de forma de onda?
- Como esse princípio se aplica à compressão JPEG e MP3?

---

## Fundamentos matemáticos complementares

### Convergência da série

A série de Fourier de uma função `f(t)` converge para:
- `f(t)` nos pontos de continuidade
- A média dos limites laterais `[f(t⁺) + f(t⁻)] / 2` nos pontos de descontinuidade

Para a onda quadrada, nos pontos de salto (t = 0, T/2, T...) a série converge para **zero** — a média entre +1 e -1.

### Energia e erro RMS

O erro quadrático médio entre a série truncada com N termos e a onda ideal é:

```
E_N = (1/T) ∫₀ᵀ [f(t) - f_N(t)]² dt  →  0   quando N → ∞
```

Isso é a convergência em norma L² (Parseval). O simulador calcula e exibe essa quantidade numericamente por amostragem.

### Espectro de amplitude

As amplitudes dos harmônicos formam o **espectro** do sinal. Para a onda quadrada:

| Harmônico | Frequência | Amplitude relativa |
|---|---|---|
| 1ª | f₀ | 1,000 (= 4/π) |
| 3ª | 3f₀ | 0,333 |
| 5ª | 5f₀ | 0,200 |
| 7ª | 7f₀ | 0,143 |
| 9ª | 9f₀ | 0,111 |
| ... | ... | 1/(2k-1) |

O espectro decai como 1/f — característica de sinais com descontinuidades de primeira ordem.

---

## Referências

- FOURIER, J. *Théorie analytique de la chaleur*. Paris, 1822.
- OPPENHEIM, A. V.; WILLSKY, A. S. *Signals and Systems*. 2. ed. Prentice Hall, 1997.
- HAYKIN, S.; VAN VEEN, B. *Sinais e Sistemas*. Bookman, 2001.
- PROAKIS, J. G.; MANOLAKIS, D. G. *Digital Signal Processing*. 4. ed. Pearson, 2006.
- GIBBS, J. W. Fourier's Series. *Nature*, v. 59, p. 606, 1899.

---

*Material didático — Engenharia de Computação / Segurança da Informação*
