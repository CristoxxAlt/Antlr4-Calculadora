Para ejecutar nuestra aclculadora en Antlr4 lo que debemos hacer es ejecutar el siguiente comando:

Lo primero es compilar todos los archivos:
javac -cp .:/usr/local/lib/antlr-4.13.2-complete.jar *.java

Luego de esto podemos ejecutar la calculadora y que haga las pruebas que esten en el entrada.txt:

java -cp .:/usr/local/lib/antlr-4.13.2-complete.jar Calc entrada.txt





