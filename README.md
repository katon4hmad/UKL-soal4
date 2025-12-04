# UKL-soal4
package latihanukl1;

import java.util.HashSet;

public class soal4 {
    public static void main(String[] args) {
        int[] array = {1, 2, 3, 4, 2, 5};

        HashSet<Integer> set = new HashSet<>();
        boolean adaDuplikat = false;

        System.out.print("Array memiliki elemen duplikat: ");

        for (int num : array) {
            if (!set.add(num)) {    // jika gagal ditambahkan artinya sudah ada
                System.out.println(num);
                adaDuplikat = true;
                break;  // karena hanya diminta menampilkan satu duplikat
            }
        }

        if (!adaDuplikat) {
            System.out.println("Tidak ada duplikat");
        }
    }
}
