import java.util.Scanner;

public class MultiplyWithoutStar {
    static long multiply(int a, int b) {
        long number = a;
        long count = Math.abs((long) b);
        long result = 0;
        // удваиваем число, а количество делим пополам
        while (count > 0) {
            if (count % 2 == 1) {
                result += number;
            }
            number += number;
            count /= 2;
        }
        return b < 0 ? -result : result;
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("введи два целых числа: ");
        int a = input.nextInt();
        int b = input.nextInt();
        System.out.println("результат: " + multiply(a, b));
    }
}
