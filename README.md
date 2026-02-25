# technical_assignment
1.	High-level design Architecture 
	<img width="1000" height="288" alt="image" src="https://github.com/user-attachments/assets/ece5ca16-39b4-4867-bb13-c884d77892b0" />

2.	Screen Flow :
a.	Login Flow
1.	Jika Login -> Homescreen
2.	Jika belum Login -> Onboarding Registration
b.	Registration & KYC Flow
1.	Registration user and KYC screen
				Input:
•	Nama lengkap
•	No Handphone
•	Email
•	Password
•	Selfie + Face Recognition dengan kamera Handphone	
•	Foto KTP dengan kamera Handphone

2.	Login user 
•	Input Email hasil registrasi
•	Input Password hasil registrasi

3.	Review Data 
•	 Submit KYC
•	Status : KYC Processing

4.	KYC Result
•	Verified -> lanjut ke Homescreen
•	Not Verified -> popup dialog gagal verifikasi di halaman registrasi

c.	Homescreen Flow
Homescreen
•	Outstanding loan
•	Total Installment
•	Tenor
•	Menu : Loan Application

d.	 Loan Application Flow
	Loan Simulation
				Input :
•	Nominal
•	Tenor
Output :
•	Total Pembayaran per bulan

e.	Loan Submission Flow
			Loan Submission
•	Submit FDS & Credit Scoring
•	Status : FDS & Credit Scoring verification
	FDS & Credit Scoring result
•	Loan Approved -> Popup Notifikasi sent email dan nomor handphone Debitur
•	Loan Rejected-> Popup Notifikasi sent email dan nomor handphone Debitur

ER-Diagram
<img width="797" height="629" alt="image" src="https://github.com/user-attachments/assets/05f29a16-aa31-4ee1-b592-6ce076178acb" />

3.	


4. Screen behavior
  a.<img width="247" height="469" alt="image" src="https://github.com/user-attachments/assets/db181988-cbc0-44e8-ba51-db72f9a00c72" />
 		b.<img width="254" height="477" alt="image" src="https://github.com/user-attachments/assets/8f149d75-9462-48de-8e0b-8424afe074ed" />
			<img width="256" height="476" alt="image" src="https://github.com/user-attachments/assets/bd9bd05f-5e5c-46c0-b5fe-147eee8fec97" />
      
Screen behavior :
  (4a) Untuk user Debitur yang baru akses aplikasi pinjaman digital akan gagal login karena diarahkan untuk melakukan registrasi akun di nomor 4b.
	(4b) User melakukan registrasi akun pada halaman onboarding registrasi calon Debitur dengan mengisi inputan data diri yang berisi nama, email, nomor handphone, password yang di-masking serta upload foto diri dan KTP sebagai verifikasi KYC. Bila selesai dilakukan maka user klik button complete registration kemudian ada pop up dialog registration succesful dan kembali ke halaman login di nomor 4c.

	c.<img width="244" height="458" alt="image" src="https://github.com/user-attachments/assets/95f874f3-7a18-496b-af44-e35917bfb613" />
  <img width="247" height="467" alt="image" src="https://github.com/user-attachments/assets/f52d528c-34f6-46c3-a2ea-dd72bc6c5c98" />		
  d.<img width="237" height="453" alt="image" src="https://github.com/user-attachments/assets/32238ac3-ff8a-412e-87ed-79d1974be1d3" />
  	(4c.) setelah berhasil registrasi, user Debitur kembali ke halaman login dan memasukkan email dan password yang telah di-registrasi kemudian klik button login maka akan direct ke halaman homescreen dan menampilkan data outstanding dan button apply for a loan untuk melakukan pengajuan pinjaman digital melalui aplikasi di nomor 4d.
	(4d.) pada halaman pengajuan pinjaman digital, terdapat jumlah pinjaman s.d. 12 juta Rupiah, tenor hingga 12 bulan yang bisa diatur oleh user Debitur kemudian akan ditampilkan juga total yang dibayarkan tiap bulannya. Apabila sudah sesuai maka user Debitur klik button submit application untuk mengajukan pinjaman kemudian pengajuan pinjaman akan diverifikasi FDS dan Credit Scoring pada nomor 4e. 

	e.<img width="237" height="437" alt="image" src="https://github.com/user-attachments/assets/d90d2585-1b77-46bb-9ecc-c415a7be0b51" />
  f.<img width="245" height="447" alt="image" src="https://github.com/user-attachments/assets/b1605796-7b75-432e-a420-3aba513f00dd" />
 (4e.) proses pengajuan pinjaman digital diarahkan ke FDS untuk pengecekan indikasi fraud dan Credit scoring untuk pengecekan skor kredit sebagai bahan keputusan pengajuan pinjaman diterima / ditolak. Baik Loan Approved dan atau Loan Rejected akan mendapat notifikasi dialog kemudian klik button OK seperti pada nomor 4f. 
(4f.) Notifikasi dialog ditampilkan setelah proses verifikasi FDS dan Credit Scoring telah dijalankan dan menghasilkan keputusan Loan Approved dan atau Loan Rejected yang dikirimkan ke email dan nomor handphone user debitur, kemudian klik button OK maka akan kembali ke halaman homescreen yang sudah menampilkan balance outstanding, total installment, tenor seperti pada nomor 4g.

g. <img width="225" height="418" alt="image" src="https://github.com/user-attachments/assets/d82aa702-da19-4f4b-9261-606ac3ab9179" />
(4g.) setelah Loan Approved kemudian user Debitur kembali ke halaman homescreen dengan menampilkan balance outstanding, total installment, tenor pembayaran. Dengan kondisi user Debitur masih memiliki pinjaman maka button Apply for a loan tidak diaktifkan (disabled).




