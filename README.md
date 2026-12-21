# sistem-hitung-rata-rata-nilai-dan-status-lulus

package main

import "fmt"

func main() {
	var jumlahMapel int
	var nilai, totalNilai float64
	kkm := 75.0

	fmt.Print("Masukkan jumlah matkul: ")
	fmt.Scan(&jumlahMapel)

	if jumlahMapel <= 0 {
		fmt.Println("Jumlah matkul harus lebih dari 0.")
		return
	}

	for i := 1; i <= jumlahMapel; i++ {
		fmt.Printf("Masukkan nilai ke-%d: ", i)
		fmt.Scan(&nilai)
		totalNilai += nilai
	}

	rataRata := totalNilai / float64(jumlahMapel)

	fmt.Println("\n VVV NILAI ANDA  VVV ")
	fmt.Printf("Total Nilai : %.2f\n", totalNilai)
	fmt.Printf("Rata-rata   : %.2f\n", rataRata)

	if rataRata >= kkm {
		fmt.Println("Status      : LULUS")
	} else {
		fmt.Println("Status      : TIDAK LULUS")
	}
}
