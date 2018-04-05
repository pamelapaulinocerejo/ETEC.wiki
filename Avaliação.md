package av;

import java.util.Scanner;

public class Av {

    public static void main(String[] args) {
      Scanner leitor = new Scanner(System.in);
        
      int[][] matriz = new int [6][4];
      
      double s = 0.0;
      
             
      for(int j = 1; j<=6; j++){
          for(int i = 1; i<=6; i++){                 
          
                System.out.println("Nome " +i+ "º funcionário: "); 
                String n = leitor.next();
                
                System.out.println("CPF: "); 
                double cpf = leitor.nextDouble();
                
                System.out.println("RG: "); 
                int rg = leitor.nextInt();
                
                System.out.println("Salário (R$): "); 
                s = leitor.nextDouble();     
                
                System.out.println("\n"); 
           }
      }
      if (s >2601){
          s = s + 350;
      }
      if(s<= 1800){
          s = s + 120;
      }
      if(s> 1801 & s<=2600){
          s = s + 210;
      }       
      
    }
    
}
