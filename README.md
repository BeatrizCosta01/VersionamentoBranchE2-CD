# VersionamentoBranchE2-CD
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
-  Adicione as fun ̧c ̃oes ao arquivo e fa ̧ca o commit.

### Passo 3: Métricas de Erro (Branch feat-erro)
Volte para a main e crie uma nova branch para implementar m ́etricas de performance
de modelos: MAE (Erro Médio Absoluto) e MSE (Erro Quadrático Médio).

```
def mae ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    return sum( abs( a - b ) for a , b in zip ( v1 , v2 ) ) / len ( v1 )

def mse ( v1 , v2 ) :
    validar_vetores ( v1 , v2 )
    return sum (( a - b ) ** 2 for a , b in zip ( v1 , v2 ) ) / len ( v1 )

```

