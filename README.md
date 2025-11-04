# Deklarasi Class
class Siswa:
    # Atribut Class
    sekolah = "SMK PGRI 35 Solokanjeruk"

    # Konstruktor (Inisialisasi atribut instance)
    def __init__(self, nama, nis, kelas):
        self.nama = nama
        self.nis = nis
        self.kelas = kelas

    # Method untuk menampilkan data
    def tampilkan_profil_siswa(self):
        print(f"Nama   : {self.nama}")
        print(f"NIS    : {self.nis}")
        print(f"Kelas  : {self.kelas}")
        print(f"Sekolah: {Siswa.sekolah}")

# Membuat Objek
s1 = Siswa("Keyla Putri", "12345", "XI RPL 1")
s2 = Siswa("Dede Lestari", "12346", "XI RPL 2")

# Memanggil Method
s1.tampilkan_profil_siswa()
print()  # baris kosong
s2.tampilkan_profil_siswa()
