OrdemCrescente POO
import java.util.Scanner;
public class OrdemCrescente {
		
	public static void main(String[] args) {
        Scanner S = new Scanner(System.in);
        int a = S.nextInt();
        int b = S.nextInt();
        int c = S.nextInt();
        
        	if ((a<b) && (b<c)){
               System.out.println("" + a);
               System.out.println("" + b);
               System.out.println("" + c);
        }else
        	if ((a<c) && (c<b)){
                System.out.println("" + a);
                System.out.println("" + c);
                System.out.println("" + b);
        }else
             if ((b<a)&&(a<c)) {
                 System.out.println("" + b);
                 System.out.println("" + a);
                 System.out.println("" + c);
         }else
             if ((b<c) && (c<a)) {
                 System.out.println(""+ b);
                 System.out.println("" + c);
                 System.out.println("" + a);
         }else
             if ((c<a)&&(a<b)) {
                 System.out.println("" + c);
                 System.out.println("" + a);
                 System.out.println("" + b);
          }else
             if ((c<b)&&(c<a)) {
                 System.out.println(""+ c);
                 System.out.println(""+ b);
                 System.out.println("" + a);
          }
        	
        System.out.println("" + a);
        System.out.println("" + b);
        System.out.println("" + c);
        S.close();
    }
      
}
