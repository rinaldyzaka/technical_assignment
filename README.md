# technical_assignment
1.	High level design Architecture
2.	<img width="1000" height="288" alt="image" src="https://github.com/user-attachments/assets/b5d62071-f45b-4fdd-a726-a7529cd4e150" />
2.	Screen Flow :
a.	Login Flow
1.	Jika Login -> Homescreen
2.	Jika belum Login -> Onboarding Registration
b.	Registration & KYC Flow
1.	Registration user dan KYC screen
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



