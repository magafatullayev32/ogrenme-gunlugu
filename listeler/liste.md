# Python'da Listeler ve Temel Metotlar

## Nerede karşılaştım?
Programlama pratiği yaparken birden fazla veriyi tek bir değişken altında sıralı şekilde tutmam ve yeni veriler eklemem gerektiğinde Python listeleriyle karşılaştım.

## Ne öğrendim?
Listeler köşeli parantezler (`[]`) ile tanımlanan, sıralı ve sonradan değiştirilebilen veri yapılarıdır. `append()` metoduyla listenin sonuna yeni eleman eklenebildiğini, `remove()` ile belirli bir elemanın silinebildiğini ve `len()` fonksiyonuyla eleman sayısının bulunabildiğini öğrendim.

## Örnek
```python
dersler = ["Matematik", "Fizik"]
dersler.append("Programlama")
dersler.remove("Fizik")
print(dersler)        # Çıktı: ['Matematik', 'Programlama']
print(len(dersler))   # Çıktı: 2
```

## Kaynak
[Python Resmi Belgelendirmesi - Veri Yapıları](https://docs.python.org/tr/3/tutorial/datastructures.html)
