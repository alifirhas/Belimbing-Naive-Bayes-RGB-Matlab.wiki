# Gaussian Naive Bayes

[rumus yang digunakan](Naive-Bayes-Rumus.md)

Metode yang digunakan untuk proses klasifikasi adalah **Gaussian Naive Bayes**. Ini dikarenakan data merupakan angka, bukan kata yang bisa diubah menjadi nilai 1,2, atau 3. Flowchart dibagi menjadi 2 bagian, yaitu 
1. Flowchart untuk membuat model dari data training
2. Flowchart untuk membuat final guess dari data test dan model

## Flowchart context

<p align="center">
    <img src="images/naive-bayes-naive-bayes.jpg">
</p>

Context disini adalah membuat model pada proses training dan menghasilkan final guess pada proses test. 

## Flowchat Training

<p align="center">
    <img src="images/naive-bayes-naive-bayes-train.jpg">
</p>

Context disini adalah membuat data model berupa

1. Prior probabilities yang berisikan initial guess dari semua label
2. Train result yang bersikan mean, label dan stdv dari data train

Keduanya kemudian akan disimpan pada 2 file .csv yang berbeda.

## Flowchart Testing

<p align="center">
    <img src="images/naive-bayes-naive-bayes-test.jpg">
</p>

Disini proses final guess dihitung.

## Struktur .csv

<p align="center">
    <img src="images/naive-bayes-table-structure.jpg">
</p>