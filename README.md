****************H-shape****************
public class Main {
    public static void main(String[] args) {
        int rows = 7;
        int cols = 5;
        for(int i = 1; i <= rows; i++) {
            for(int j = 1; j <= cols; j++) {
                if(j == 1 || j == cols || i == (rows / 2 + 1)) {
                    System.out.print(" + ");
                } else {
                    System.out.print("   "); // 3 spaces for alignment
                }
            }
            System.out.println();
        }
    }
}
******************E shape******************
public class Main {
    public static void main(String[] args) {
        int rows = 7;
        int cols = 5;
        for(int i = 1; i <= rows; i++) {
            for(int j = 1; j <= cols; j++) {
                if(j == 1 ||i == 1 ||i == (rows / 2 + 1) || i == rows ) {
                    System.out.print(" + ");
                } else {
                    System.out.print("   "); 
                }
            }
            System.out.println();
        }
    }
}
*********************HELLO PATTERN**************
public class HelloPattern {
    public static void main(String[] args) {
        printH();
        printE();
        printL();
        printL();
        printO();
    }

    static void printH() {
        for (int i = 0; i < 7; i++) {
            for (int j = 0; j < 7; j++) {
                if (j == 0 || j == 6 || i == 3) {
                    System.out.print("+");
                } else {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        System.out.println();
    }

    static void printE() {
        for (int i = 0; i < 7; i++) {
            for (int j = 0; j < 7; j++) {
                if (j == 0 || i == 0 || i == 3 || i == 6) {
                    System.out.print("+");
                } else {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        System.out.println();
    }

    static void printL() {
        for (int i = 0; i < 7; i++) {
            for (int j = 0; j < 7; j++) {
                if (j == 0 || i == 6) {
                    System.out.print("+");
                } else {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        System.out.println();
    }

    static void printO() {
        for (int i = 0; i < 7; i++) {
            for (int j = 0; j < 7; j++) {
                if ((i == 0 || i == 6) && j > 0 && j < 6 ||
                    (j == 0 || j == 6) && i > 0 && i < 6) {
                    System.out.print("+");
                } else {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        System.out.println();
    }
}
**************SQUARE SHAPE***************
import java.util.Scanner;
public class main{
    public static void main(String[]args){
        int rows=5;
        int cols=5;
        for(int i=1;i<=rows;i++){
            for(int j=1;j<=rows;j++){
                System.out.print(" + ");
            }
            System.out.println();
        }
    }
}
*******************HOLLOW SHAPE SQUARE********************
import java.util.Scanner;
public class main{
    public static void main(String[]args){
        int rows=5;
        int cols=5;
        for(int i=1;i<=rows;i++){
            for(int j=1;j<=cols;j++){
                if(i == 1||i == rows||j == 1||j == cols){
                System.out.print(" + ");
            }
            else {
                System.out.print("   ");
            }
            }
            System.out.println( );
        }
    }
}

