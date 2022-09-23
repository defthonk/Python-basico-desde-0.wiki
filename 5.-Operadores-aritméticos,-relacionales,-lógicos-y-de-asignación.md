1. **Prioridades de operadores aritméticos**

* Paréntesis ()
* Exponenciacion **
* Multiplicación, División, modulo *,/,%
* Suma y resta +,-
* Si quiero la división exacta es //, para que redondee el resultado

`resultado = 3**3 * (13/5 - (2*4))`

`print(resultado)`

![image](https://user-images.githubusercontent.com/90302182/192057724-990a3a03-f000-4026-9402-8b261c630edc.png)

2. **Operadores relacionales**

(>) mayor que, (<) menor que, (>=) mayor o igual que, (<=) menor o igual que, (!=) diferente, (==) igual

* `a = 10`
* `b = 20`
* `c = 30`

* `resultado = a+b == c`
* `print(resultado)`

![image](https://user-images.githubusercontent.com/90302182/192058764-7bdf5362-286b-4d38-8d64-958cb7e1bb49.png)

Lo que nos quiere decir este resultado True, es que si la suma de a+b es igual a c, en términos fáciles, en la variable a hay un 10 y en la variable b hay un 20, lo que nos dice que si 10+20 es igual a 30

* `resultado = 10 >= 20`
* `print(resultado)`

![image](https://user-images.githubusercontent.com/90302182/192058841-83758236-bfe4-411d-b587-e7ce2932d050.png)

En este algoritmo nos dice que si 10 mayor o igual a 10, lo cual nos sale False, debido que 10 no es mayor o igual a 20

3. **Operadores logicos**

and(conjuncion),or(disyuncion),not(negacion)

Operador and(de acá para abajo escribiré como usarlo y cual es su resultado)

* Operando 1   Operador   Operando2   Resuelto 

* True         and          true      true

* True         and          false     false

* False        and          true      False

* False        and          False     false

**Operador or(si hay un operando true, el resultado es verdadero)**

* Operando 1   Operador   Operando2   Resuelto

* True         or         true      true

* True         or         false     true

* False        or         true      true

* False        or         False     false

**Operador negación**

* Operador    Resultado

* not(True)   false

* nor(False)  True


`a=10`

`b=15`

`c=20`

`r =  not((a<b) or (b<c))`

`print(r)`

`r = ((a==b))and((a!=c))`

`print(r)`

![image](https://user-images.githubusercontent.com/90302182/192059757-805acb1e-7671-4e24-bd10-8bef4bed9108.png)

4. ****Operadores de asignación****

`a = 0 `

`a += 5 #Suma en asignacion`

`a -= 2 #Resta en asignacion`

`a *= 3 #Multiplicacion en asignacion`

`a /= 3 #Division en asignacion`

`a **=2 #Potencia en asignacion`

`a %=2  #Modulo en asignacion`

`print(a)`

![image](https://user-images.githubusercontent.com/90302182/192060072-a70a4131-66a6-48a5-ad89-617f1bac9bd8.png)




