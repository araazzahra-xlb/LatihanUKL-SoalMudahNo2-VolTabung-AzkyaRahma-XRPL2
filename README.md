# LatihanUKL-SoalSedangNo2-VolTabung-AzkyaRahma-XRPL2
Program menghitung volume tabung menggunakan fungsi hitungVolumeTabung(r, t). User memasukkan jari-jari dan tinggi, hasil volume ditampilkan dengan 2 angka di belakang koma.


    import java.util.Scanner;
    public class SOAL2_VolumeTabung {
    

    // Fungsi untuk menghitung volume tabung
    public static double hitungVolume(double r, double t) {
        return Math.PI * r * r * t; // rumus π * r^2 * t
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Masukkan jari-jari tabung (cm): ");
        double r = sc.nextDouble();

        System.out.print("Masukkan tinggi tabung (cm): ");
        double t = sc.nextDouble();

        // Panggil fungsi untuk menghitung volume
        double volume = hitungVolume(r, t);

        // Tampilkan hasil dengan 2 angka di belakang koma
        System.out.printf("Volume tabung = %.2f cm^3%n", volume);
    }
}


