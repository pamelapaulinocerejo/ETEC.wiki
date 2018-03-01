**(01) Crie um programa que leia dois números e realize operações aritméticas com eles.**

``package exercicio01;``  

``import java.util.Scanner;``  

``public class Exercicio01 {``  

    ``public static void main(String[] args) {``  
    ``Scanner leitor = new Scanner(System.in);``  
    ``int operacao;``  
    
    ``System.out.println("Primeiro Valor: ");``  
    ``int n1 = leitor.nextInt();``  
    
    ``System.out.println("Segundo Valor: ");``  
    ``int n2 = leitor.nextInt();``  
    
    ``operacao = n1 +n2;``  
    ``System.out.println("Soma: "+operacao);``  
    
    ``operacao = n1 -n2;``  
    ``System.out.println("Subtração: "+operacao);``  
    
    ``operacao = n1 /n2;``  
    ``System.out.println("Divisão: "+operacao);``  
    
    ``operacao = n1 *n2;``  
    ``System.out.println("Multiplicação: "+operacao);``  
    ``}``  
    
``}``  

**(02) Crie um programa que leia quatro variáveis (nome, peso, idade, sexo) e mostre seus valores.**

``package exercicio02;``  

``import java.util.Scanner;``  

``public class Exercicio02 {``  

    public static void main(String[] args) {
        Scanner leitor = new Scanner(System.in);
        
        System.out.println("Nome: ");
        String nome = leitor.nextLine();
        
        System.out.println("Peso: ");
        float peso = leitor.nextFloat();
        
        System.out.println("Idade: ");
        int idade = leitor.nextInt();
        
        System.out.println("Sexo: ");
        char sexo = (char)leitor.next().charAt(0);
        
        System.out.println("Formulário: ");
                
    }
    
``}``