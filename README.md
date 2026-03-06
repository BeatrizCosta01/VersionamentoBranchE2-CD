
<h1  align="center">
     VersionamentoBranchE2-CD
<h1/>
    
<p align="center">
<img src="https://img.shields.io/badge/Disciplina-Versionamento%20-blue">
<img src="https://img.shields.io/badge/Atualizado-2026-green">
</p>

---
## Objetivo

Nesta atividade, você atuar ́a como um Cientista de Dados em um time de Machine
Learning. O objetivo  ́e implementar um motor matem ́atico para comparação de
vetores e métricas de erro utilizando apenas Python Puro (sem bibliotecas externas)
e gerenciar o fluxo de trabalho utilizando branches no Git.

## Roteiro de Atividade
---
### Passo 1: Configura ̧c ̃ao e Base (Branch main)
Crie uma pasta para o projeto, inicie o repositório Git e crie o arquivo calc_dados.py.
Implemente a função de validação que garante que as operações ocorram apenas em
vetores de mesmo tamanho.

```
def validar_vetores ( v1 , v2 ) :
    if len( v1 ) != len( v2 ) :
        raise ArithmeticError ("Os vetores devem ter o mesmo tamanho !")
    return True

if __name__ == " __main__ ":
    obs = [1.2 , 2.5 , 3.8]
    pred = [1.0 , 2.7 , 4.0]
    print (" Sistema iniciado com sucesso .")
```

Comandos Git:
- git init
- git add calc_dados.py
- git commit -m "feat: estrutura inicial e validacao"

### Passo 2: Implementando Geometria (Branch feat-distancia)
Crie uma nova branch para implementar a Distˆancia Euclidiana e o Produto
Escalar.

```
def euclidiana ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    soma_quadrados = sum (( a - b ) ** 2 for a , b in zip ( v1 , v2 ) )
    return soma_quadrados ** 0.5

def produto_escalar ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    return sum( a * b for a , b in zip ( v1 , v2 ) )
```

Comandos Git:
-  git checkout -b feat-distancia
-  Adicione as funções ao arquivo e faça o commit.

### Passo 3: Métricas de Erro (Branch feat-erro)
Volte para a main e crie uma nova branch para implementar métricas de performance
de modelos: MAE (Erro Médio Absoluto) e MSE (Erro Quadrático Médio).

```
def mae ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    return sum( abs( a - b ) for a , b in zip ( v1 , v2 ) ) / len ( v1 )

def mse ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    return sum (( a - b ) ** 2 for a , b in zip ( v1 , v2 ) ) / len ( v1 )

```
Comandos Git:
- git checkout main
- git checkout -b feat-erro
- Adicione as funções e faça o commit.

### O Desafio: Integração e Conflito
Sua tarefa final  ́e levar ambas as funcionalidades para a branch main.
1. V ́a para a main e fa ̧ca o merge da branch feat-distancia.
2. Tente fazer o merge da branch feat-erro.
