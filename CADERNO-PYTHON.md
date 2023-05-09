# CADERNO PYTHON
![](                                                                                                                           ![](https://media.istockphoto.com/photos/hookah-smoking-on-the-background-of-an-empty-grunge-wall-neon-light-picture-id1277521441?k=20&m=1277521441&s=612x612&w=0&h=eBYoo8Z_hhSOsXiK1Ig2o9-lPoMbMcHAekmpewgU-LI=))


### comandos
 `cmd` <br/>
`python--version`<br/>
 >>> <br/>
`exit()`<br/>


indentação:
`_if 5>2:`<br/>
` _print("cinco é maior que dois")_`<br/>

se **(`if`) **cinco for  maior (`>`) que dois então (`:`)

imprimi-se na tela (`print`) cinco é maior que dois 


# multiplicador

`num1=input("digite um numero:")`<br/>
`num2=input("digite outro numero")`<br/>
`x=int(num1)`<br/>
`y=int(num2)`<br/>
`resultado=x*y`<br/>
`print(resultado)5`<br/>


##  GAME RENPY<br/>

![](https://o.remove.bg/downloads/7bfe8b34-a23e-4cf0-ae6b-1be651b96236/OIP-removebg-preview.png)
Questões:<br/>


3.1 ** O que é RENPY?**<br/>

R: o renpy é uma visual novel.<br/>


3.2 - **Como Fazemos para instalar e criar um novo jogo no RENPY?**<br/>


R: acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para um pasta vazia em seguida, entramos na pasta renpy.exe e passamos pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta ( no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game. <br/>


3.3 **- Qual o comando para criar um novo personagem?**<br/>



R: `define i = Character('nome')`<br/>
` define s = Character('nome')`<br/>

3.4 - Como exibir a fala do personagem?<br/>


R: é preciso anunciar qual personagem vai falar usando comando: <br/>

`show ` nome do personagem <br/>
em seguida digitar o "Character " que define o personagem e na mesma linha escrever dentro de  aspas a fala 

#4-

menu:

  `  "It's a videogame.":`
        `jump game`

    `"It's an interactive book.":`
        `jump book`

`label game:`

    `m "It's a kind of videogame you can play on your computer or a console."`

    `jump marry`

`label book:`
label choco1

   ` m "It's like an interactive book that you can read on a computer or a console."`

    `jump marry`

`label marry:`
label choco2


    "And so, we become a visual novel creating duo."

# 5 - Exercícios Python <br/>
**5.1** - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].<br/>

**CÓDIGO**<br/>

`print ("Nomes Bom dia!")`<br/>
`idnome=input ("digite seu nome:")`<br/>
`print("Bem-Vinde!", idnome)`<br/>

**5.2** - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius. 
EXEMPLO: `C = 5 * ((F-32) / 9).`<br/>

`print ("CALCULE A TEMPERATURA")`<br/>
`num1=input ("digite A TEMPERATURA EM FAHRENHEIT:")`<br/>
`x=float (num1)`<br/>
`resultado = 5 * (( x - 32) / 9)`<br/>
`print("A temperatura é :", resultado ,"º" )`<br/>

## 5.3 - Faça um programa que peça para o usuário digitar uma letra e verifique se a letra é vogal ou consoante <br/>

`letrinha=input("digite uma letra :\n")`<br/>
`if letrinha=="a":`<br/>
    ` print ("voce digitou uma vogal")  `<br/>
`elif letrinha=="e":`<br/>
`     print("voce digitou uma vogal")`<br/>
`elif letrinha=="i":`<br/>
`     print ("voce digitou uma vogal")`<br/>
`elif letrinha=="o":`<br/>
`     print ("voce digitou uma vogal")`<br/>
`elif letrinha=="u":`<br/>
`     print ("voce digitou uma vogal")`<br/>
`else:`<br/>
`      print("voce digitou uma uma consoante ")<br/>     `