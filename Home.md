### Dias da semana 

## crie uma função que sera execultada 

    fun main() {
         println("digite um número de 1 a 7") 
        var txt = readLine()!! 
        var dias = txt.toInt()


## Coloque os dias da semana e suas funçoes

    val result = when (dias){ 
        1 -> "1° dia da semana é domingo" 
        2 -> "2° dia da semana é segunda" 
        3 -> "3° dia da semana é terça" 
        4 -> "4° dia da semana é quarta" 
        5 -> "5° dia da semana é quinta"
        6 -> "6° dia da semana é sexta" 
        7 -> "7° dia da semana é sabado" 
        else -> "Valor errado" }

## Para exibir o resultado da busca adicione o seguinte codigo

        println(result)

## Um pouco mais sobre as funçoes 

A função when() serve para aliviar o uso de muitos if() e else() no seu código, deixando-o mais limpo e facíl de ler

var txt = readLine()!!

essa variável pega o que foi digitado pelo usuário

var dias = txt.toInt()

transforma a variável criada pelo usuário em um número inteiro
    

## Resultado

https://replit.com/@wendellnunes/if-else#main.kt
