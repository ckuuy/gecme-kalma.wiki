import java.util.Scanner;

public class Main {

    public static void main(String[] args) {


        double mat, fizik, turkce, kimya, muzik;
        double gecmeNotu = 55, ort;

        Scanner input = new Scanner(System.in);

        System.out.print("Matematik Notunuzu Giriniz:");
        mat = input.nextInt();
        mat = (mat < 0 || mat > 100) ? 0 : mat;

        System.out.print("Fizik Notunuzu Giriniz: ");
        fizik = input.nextInt();
        fizik = (fizik < 0 || fizik > 100) ? 0 : fizik;

        System.out.print("Türkçe Notunuzu Giriniz: ");
        turkce = input.nextInt();
        turkce = (turkce < 0 || turkce > 100) ? 0 : turkce;

        System.out.print("Kimya Notunuzu Giriniz: ");
        kimya = input.nextInt();
        kimya = (kimya < 0 || kimya > 100) ? 0 : kimya;

        System.out.print("Müzik Notunuzu Giriniz: ");
        muzik = input.nextInt();
        muzik = (muzik < 0 || muzik > 100) ? 0 : muzik;

        ort = (mat + fizik + turkce
                + kimya + muzik) / 5 ;
        if (ort>gecmeNotu){
            System.out.println("Tebrikler Geçtiniz ! \nGeçme Notunuz:"+ort);
        }
        else {
            System.out.println("Kaldınız! \nOrtalamanız:"+ort);
        }



    }
}