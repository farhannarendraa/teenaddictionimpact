# Kecanduan dan Dampak yang Dialami Remaja Menggunakan Model Regresi

## Repository Outline
Program ini bertujuan memprediksi tingkat adiksi bermain handphone yang dialami remaja dari usia 13 sampai 19 tahun. 


Deskripsi file:
```
1. README.md - Penjelasan gambaran umum project
2. P1M2_Farhan_Narendra_Achyara.ipynb - Notebook yang berisi pengolahan data dengan python
3. P1M2_Farhan_Narendra_Achyara_inf.ipynb - Notebook yang berisi pengolahan data jika ada data baru masuk
4. P1M2_Farhan_Narendra_Achyara_conceptual.txt - Teks yang berisi jawaban pertanyaan yang diberikan
5. requirements.txt - Requirement package untuk deploy model
6. url.txt - link akses ke dataset, model, dan deployment
7. model_files - file model yang telah disimpan
8. src - sumber file untuk deploy ke huggingface

```

## Problem Background
Tingginya intensitas penggunaan smartphone pada kalangan remaja menunjukkan korelasi yang signifikan dengan munculnya perilaku kecanduan terhadap perangkat tersebut. Keberadaan berbagai fitur pada handphone seperti gaming dan media sosial pada smartphone berperan sebagai salah satu faktor yang memperkuat tingkat ketergantungan remaja terhadap penggunaan ponsel pintar. Penggunaan smartphone secara berlebihan tidak hanya menimbulkan implikasi terhadap kesehatan fisik, tetapi juga berdampak pada kondisi psikologis individu. Salah satu konsekuensi psikologis yang muncul akibat penggunaan media sosial yang berlebihan adalah Fear of Missing Out (FoMO), yakni rasa takut tertinggal dari aktivitas sosial teman sebaya ketika tidak berpartisipasi di ruang digital, serta Need for Touch (NFT), yaitu dorongan adiktif yang timbul dari sensasi fisik saat berinteraksi dengan perangkat. 

## Project Output
Output project adalah memprediksi tingkat adiksi pada remaja berdasarkan model terbaik dari machine learning seperti Support Vector Regression, Decision Tree,Random Forest, Boosting, dan KNN.

## Data
Data yang digunakan adalah data dari kaggle tentang Teen Smartphone Usage and Addiction Impact Dataset. Berikut adalah isi dataset:

*   **ID**: ID 

*   **Name** Nama remaja

*   **Age**: Umur remaja

*   **Gender**: Jenis kelamin remaja

*   **Location**: Tempat remaja tinggal

*   **School Grade**: kelas remaja di sekolah

*   **Daily Usage Hours**: Berapa jam remaja menggunakan HP dalam sehari

*   **Sleep Hours**: Jam tidur remaja dalam sehari

*   **Academic Performance**: Nilai rata-rata remaja di sekolah

*   **Social Interactions**: Level interaksi sosial remaja baik di sekolah atau luar sekolah (1-10)

*   **Excercise Hours**: Berapa jam remaja belajar

*   **Anxiety Level**: Level anxiety remaja (1-10)

*   **Depression Level**: Level depresi remaja (1-10)

*   **Self Esteem**: Tingkat harga diri dari remaja (1-10)

*   **Parental Control**: (Ada/Tidak) kontrol dari orang tua terhadap anaknya

*   **Screen Time Before Bed**: Berapa lama bermain handphone sebelum tidur

*   **Phone Checks Per Day**: Berapa kali handphone dilihat dalam sehari

*   **Apps Used Daily**: Jumlah aplikasi yang digunakan dalam sehari

*   **Time on Social Media**: Berapa jam waktu yang digunakan untuk media sosial

*   **Time on Gaming**: Berapa jam waktu yang digunakan untuk main game

*   **Time_on_Education**: Berapa jam waktu yang digunakan untuk belajar

*   **Phone_Usage_Purpose**: Tujuan remaja bermain handphone

*   **Family_Communication**: Tingkat komunikasi remaja dengan keluarganya (1-10)

*   **Weekend_Usage_Hours**: Berapa jam waktu yang digunakan dalam waktu akhir pekan

*   **Addiction_Level**: Tingkat adiksi pada remaja

## Method
Project ini menggunakan metode machine learning regresi seperti regresi linear, KNN, Random Forest, SVR, dan Boosting. 

## Stacks
Bahasa pemrograman yang dipakai adalah python, menggunakan aplikasi VSCode, kemudian deploy di HuggingFace dengan perantara streamlit. Stacks yang digunakan adalah scikit-learn, pandas, numpy, seaborn, matplotlib, joblib, streamlit, xgboost. dan statsmodels. 

## Reference
- [Teen Smartphone Usage and Addiction Impact Dataset]https://www.kaggle.com/datasets/sumedh1507/teen-phone-addiction/data
- [Intensitas Kecanduan Smartphone di Kalangan Remaja]https://news.unair.ac.id/2020/07/12/intensitas-kecanduan-smartphone-di-kalangan-remaja/
- [Cross validation for uncertain autoregressive model]https://www.researchgate.net/publication/340466280_Cross_validation_for_uncertain_autoregressive_model
- [Kecanduan Gadget]https://www.alodokter.com/kecanduan-gadget
- [Bagging v/s Boosting]https://medium.com/@roshmitadey/bagging-v-s-boosting-be765c970fd1


---

**Referensi tambahan:**
- [Basic Writing and Syntax on Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Contoh readme](https://github.com/fahmimnalfrzki/Swift-XRT-Automation)
- [Another example](https://github.com/sanggusti/final_bangkit)
- [Additional reference](https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/)