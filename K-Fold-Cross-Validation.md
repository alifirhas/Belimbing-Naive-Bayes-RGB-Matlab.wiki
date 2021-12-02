# K-Fold-Cross-Validation

## Context

K-fold Cross Validation akan membagi data yang telah diolah menjadi beberapa fold dengan jumlah sebanyak k. Cross validation secara bergantian membuat fold yang sudah dibagi menjadi data test dan data training. Data training akan diproses oleh naive bayes test untuk menghasilkan model, yang akan dipakai oleh naive bayes test untuk menghasilkan label guess.

Label guess dan label data test akan dibandingkan akurasinya dengan menggunakan confusion matrix. fold data training dan data test yang memiliki akurasi tertinggi akan dikembalikan dan digunakan untuk keperluan membuat model untuk penggunaan aplikasi.

## Flowchart

<p align="center">
    <img src="images/k-fold-k-fold-cross-validation.jpg">
</p>

## Flowchart Confusion Matrix

<p align="center">
    <img src="images/k-fold-confusion-matrix.jpg">
</p>