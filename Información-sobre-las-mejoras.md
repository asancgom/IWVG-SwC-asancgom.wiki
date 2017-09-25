# Mejoras

## Point 

`ISSUE#1`

Se pretende ampliar la funcionalidad de dicha clase añadiendo dos funciones que permitan modificar las coordenadas.

    public void setX(int x);
    public void setY(int y);
Cada función actualizará el valor de esa coordenada por el valor que se informa por parámetro.

## DecimalCollection 
`ISSUE#2` 

Se pretende ampliar la funcionalidad de dicha clase añadiendo las siguientes funciones:

    public double Menor();
Esta función nos devuelve el valor del elemento menor de la colección actual.

`ISSUE#3`

    public int Means();
Esta función nos devuelve la media de la colección. La media es igual al la división entre la suma de los números de la colección y el número de elementos que tiene la misma. 

## Fraction 
Se pretende ampliar la funcionalidad de dicha clase añadiendo las siguientes funciones:

`ISSUE#4`

    public boolean isMayor(Fraction f);
Esta función nos devuelve `true` or `false` si se cumple o no que la fracción actual es mayor que la fracción informada por parámetro.

`ISSUE#5`

    public boolean isImPropia();
Esta función nos devuelve `true` or `false` si se cumple o no que la fracción actual es impropia. Una fracción es impropia cuando el numerador no es menor que el denominador.

`ISSUE#6`

    public boolean isEquivalente(Fraction f);
Esta función nos devuelve `true` or `false` si se cumple o no que la fracción actual es equivalente a la fracción informada por parámetro. Dos funciones son equivalentes cuando la multiplicación de `numerador1`X`denominador2` es igual a la de `denominador1`X`numerador2`.