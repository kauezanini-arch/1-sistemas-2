programa {
  funcao inicio() {
    inteiro a, b, c

     escreva("digite o lado a: ")
     leia(a)
     escreva("digite o lado b: ")
     leia(b)
     escreva("digite o lado c: ")
     leia(c)
    
    se ((a+b>c) e (a+c>b) e (b+c>a)) {

      se(a==b e b==c) {
        escreva("Equilátero")
       }
      senao se (a==b ou b==c ou a==c) {
        escreva("Isósceles")
      }
    }
    senao {
      escreva("Não é triangulo")
    }
  }
}
