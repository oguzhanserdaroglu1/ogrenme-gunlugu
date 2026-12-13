# C++ İF yapısı

## Nerede karşılaştım?
Programlamaya giriş dersi ve kendim ayrı çalışırken karşılaştım.

## Ne öğrendim?
İf bir karar yapısıdır. Kodu yazan kişi ona bir bilgiyi vererek şu doğruysa yanlışsa veya eşitse gibi ifadeler kullanarak sistemin karar vermesini sağlar.

## Örnek
```
	if(kabul=="EVET" ||kabul=="evet"){
				cout<<"Güle Güle"<<endl;
				return 0;
			}
			else if(kabul=="HAYIR" ||kabul=="hayır"){
				cout<<"Geri dönülüyor."<<endl;
			} else {
			cout <<"Yanlış tuşlama yaptınız."<<endl;
		}
```
  Mesela bu örnekte kullanıcının çıkış yapmak isteyip istemediği hakkında emin olmasını istiyor. Evet yazarsa çıkış işlemini gerçekleştirir.
  Hayır yazarsa ise ana ekrana geri döndürür.

## Kaynak
[W3Schools - C++ If ... Else](https://www.w3schools.com/cpp/cpp_conditions.asp)
