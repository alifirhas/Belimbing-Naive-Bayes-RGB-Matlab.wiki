# Gaussian Naive Bayes

[rumus yang digunakan](Naive-Bayes-Rumus.md)

Metode yang digunakan untuk proses klasifikasi adalah **Gaussian Naive Bayes**. Ini dikarenakan data merupakan angka, bukan kata yang bisa diubah menjadi nilai 1,2, atau 3. Flowchart dibagi menjadi 2 bagian, yaitu 
1. Flowchart untuk membuat model dari data training
2. Flowchart untuk membuat final guess dari data test dan model

## Flowchart context

<p align="center">
    <img src="images/naive-bayes-naive-bayes.jpg">
</p>

Context di sini adalah membuat model pada proses training dan menghasilkan final guess pada proses test. 

## Flowchart Training

<p align="center">
    <img src="images/naive-bayes-naive-bayes-train.jpg">
</p>

Context di sini adalah membuat data model berupa

1. Prior probabilities yang berisikan initial guess dari semua label
2. Mean data yang berisikan mean dan label dari data train
3. Standard Deviation data yang berisikan standard deviation dan label dari data train

Ketiganya kemudian akan disimpan pada 3 file .csv yang berbeda.

## Flowchart Testing

<p align="center">
    <img src="images/naive-bayes-naive-bayes-test.jpg">
</p>

Disini proses final guess dihitung.

## Struktur .csv

<p align="center">
    <img src="images/naive-bayes-table-structure.jpg">
</p>