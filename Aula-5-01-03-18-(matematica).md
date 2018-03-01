package calculo;

public class matematica {
    public static int Soma(int v1, int v2){
        return v1 + v2;
    }
    
    public static int Subtracao(int v1, int v2){
        return v1 - v2;
    }  
     public static int Multiplicacao(int v1, int v2){
        return v1 * v2;
    }
     public static float Divisao(float v1, float v2){
        return v1 / v2;
    }
}

***

package exemplo_matematica;

import calculo.matematica;
import java.util.Scanner;


public class Exemplo_matematica {

  
    public static void main(String[] args) {
        
        Scanner leitor = new Scanner(System.in);
        
        System.out.println("Digite um valor: ");
        int v1 = leitor.nextInt();
        
        System.out.println("Digite outro valor: ");
        int v2 = leitor.nextInt();
        
        int soma = matematica.Soma(v1,v2);
        int sub = matematica.Subtracao(v1,v2);
        int mult = matematica.Multiplicacao(v1,v2);
        float div = matematica.Divisao(v1,v2);
        
        System.out.println("Soma: " +soma);
        System.out.println("Subtração: " +sub);
        System.out.println("Multiplicação: " +mult);
        System.out.println("Divisão: " +div);
                
        
    }
    
}
