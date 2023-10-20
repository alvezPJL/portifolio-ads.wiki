Algoritmo "CalculoPotencia"

Var
    base, expoente, resultado, i: inteiro

Inicio
    Escreva("Informe a base: ")
    Leia(base)

    Escreva("Informe o expoente: ")
    Leia(expoente)

    resultado <- 1  // Inicialize o resultado como 1

    Para i de 1 ate expoente Faca
        resultado <- resultado * base  // Multiplica o resultado pela base
    FimPara

    Escreva("O resultado de ", base, " elevado a ", expoente, " é igual a ", resultado)

FimAlgoritmo