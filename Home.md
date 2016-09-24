DoisNumeros POO
import java.util.Scanner;
public class DoisNumeros {
	public static void main(String[] args) {
		System.out.println("Digite um valor:");
		Scanner S = new Scanner (System.in);
		int Valor1 = S.nextInt();
		System.out.println("Digite outro valor:");
		int Valor2 = S.nextInt();
		
		if (Valor1>Valor2){
			System.out.println("O valor"+Valor1+"é maior do que"+Valor2);
		}else if(Valor1==Valor2){
			System.out.println("é igual");
		}else{
			System.out.println("Valor2 é maior");
		}
		
	 S.close();

	}
	
}
