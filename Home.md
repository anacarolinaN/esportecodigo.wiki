  public static void main(String[] args) {
        int a=0, b=0, c=0, x=0,y=1,z,soma=0, i=0, n=0;

    while ( a < 4 ) {
   
    System.out.print ("Apresentar os números da série Fibonacci=====1\n");
    System.out.print ("Apresentar números primos====2\n");
    System.out.print ("Apresentar números perfeitos====3\n");   
    System.out.print ("Sair do Programa====4\n");    
    String oqOUsuarioDigitar = JOptionPane.showInputDialog ("Confirme a sua opção:\n");
        String bola;
        bola = JOptionPane.showInputDialog ("Confirme sua opção:\n");
        a = Integer.parseInt (oqOUsuarioDigitar);
       
       
    if ( a==1 ) {
           
    System.out.print ("Fala ae o Intervalo, de 0 a algum número:\n");
    oqOUsuarioDigitar = JOptionPane.showInputDialog ("Fala");
        c = Integer.parseInt (oqOUsuarioDigitar);

    while (soma <= c){

    soma=x+y;
        x=y;
        y=soma;
    System.out.println(soma);
    soma++;
    if (soma >= c) {
           
return;
             }
                  }
            }
       
   
    if ( a==2 ) {
i=3;
    System.out.print ("Digite o número:");
    String oqOUsuarioDigita = JOptionPane.showInputDialog ("Confirme sua opção:");
    for ( soma = 2; soma <= b;) {
        for ( x = 2 ; x <= i - 1 ; x++ ){
        if ( i%x == 0 ) {
            break;
      }
      if ( x == i ){
         System.out.print(i + "\n");
         System.out.print("O valor de i é" + i);
         System.out.print("i é" + i + "! =D \n");
         System.out.print(i + "," + a);
         soma++;
}
      i++;
  }   
}   
    }

    if ( a==3 ) {

    System.out.print ("digite:");
    bola = JOptionPane.showInputDialog ("Confirme a sua opção");
    for(i=1; i <= n; i++)  {
        soma = 0;
        for(x=1; x<i; x++)  {
            if(i%x==0) {
                soma += x;
                }
      }
 
        if(soma == i) {
{
            System.out.println(i);
  }
   }
    }
}
}
return;
        // TODO code application logic here
    }
   
}
