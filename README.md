# 🌙 Calculadora Científica — Los Git

<p align="center">
  <strong>Calculadora Científica Web</strong><br>
  Projeto desenvolvido para a disciplina de Matemática Computacional — UNA Contagem
</p>

---

## 📖 Sobre o projeto

A **Calculadora Científica Los Git** é uma aplicação web desenvolvida utilizando HTML, CSS e JavaScript puro, com o objetivo de reunir diferentes ferramentas matemáticas em uma única interface, acessível diretamente pelo navegador.

O projeto possui uma identidade visual inspirada em **Persona 3 Reload**, utilizando elementos visuais em tons de azul e ciano.

A aplicação foi desenvolvida sem necessidade de backend ou instalação de dependências externas.

## ✨ Funcionalidades

O projeto conta com os seguintes módulos:

- **Calculadora Básica:** operações matemáticas fundamentais.
- **Funções f(x):** avaliação de expressões matemáticas a partir de um valor de entrada.
- **Matrizes:** operações com matrizes de ordem 2×2 e 3×3.
- **Análise Combinatória:** ferramentas para cálculos de fatorial, permutação e combinação.
- **Conversão de Bases:** conversão de números entre os sistemas binário, octal, decimal e hexadecimal.
- **Suporte a teclado físico:** permite realizar operações utilizando o teclado.
- **Interface responsiva:** adaptação da interface para diferentes tamanhos de tela.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização e identidade visual |
| JavaScript | Lógica e operações matemáticas |
| Git | Controle de versão |
| GitHub | Hospedagem do código-fonte |

O projeto utiliza JavaScript puro (*Vanilla JavaScript*), sem frameworks ou bibliotecas externas obrigatórias.

## 🔢 Módulo Diferencial: Conversão de Bases

O diferencial escolhido pelo grupo foi a conversão entre sistemas de numeração, um conceito fundamental na computação.

O módulo permite inserir um número e selecionar sua base de origem, apresentando sua representação em:

- Binário (Base 2)
- Octal (Base 8)
- Decimal (Base 10)
- Hexadecimal (Base 16)

### Fundamentação matemática

Um número representado em uma base \(b\) pode ser convertido para decimal por meio da soma de seus dígitos multiplicados pelas respectivas potências da base:

\[
N = \sum_{i=0}^{n} d_i \cdot b^i
\]

Para converter um número decimal para outra base, são realizadas divisões sucessivas pela base desejada, utilizando os restos para construir o resultado.

### Exemplo

Conversão de 42 (decimal) para binário:

| Divisão | Quociente | Resto |
|---|---:|---:|
| 42 ÷ 2 | 21 | 0 |
| 21 ÷ 2 | 10 | 1 |
| 10 ÷ 2 | 5 | 0 |
| 5 ÷ 2 | 2 | 1 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Lendo os restos de baixo para cima:

**42₁₀ = 101010₂**

As demais representações são:

- Binário: `101010`
- Octal: `52`
- Decimal: `42`
- Hexadecimal: `2A`

O módulo utiliza `BigInt` para trabalhar com números inteiros grandes.

## 🚀 Como executar

Não é necessário instalar dependências.

1. Clone o repositório:

   ```bash
   git clone URL_DO_REPOSITORIO
   ```

2. Entre na pasta do projeto:

   ```bash
   cd NOME_DO_REPOSITORIO
   ```

3. Abra o arquivo HTML principal no navegador.

A aplicação poderá ser utilizada diretamente, sem configuração de servidor ou backend.

## 👥 Integrantes

| Integrante | Função |
|---|---|
| Lucas Nascimento | UI/UX |
| João Pedro | Líder técnico — Back End |
| Carlos Antonio | Front End |

## 🎓 Informações acadêmicas

- **Instituição:** Centro Universitário UNA — Contagem
- **Disciplina:** Matemática Computacional
- **Professor:** André Rodrigues
- **Grupo:** Los Git
- **Tema visual:** Persona 3 Reload
- **Entrega:** 30/11/2026

---

<p align="center">
  <strong>Los Git</strong><br>
  Calculadora Científica — Matemática Computacional
</p>
