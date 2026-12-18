# C++'ta For Döngüsü

## Nerede karşılaştım?
Programlamaya giriş dersinde ekrana aynı şeyi birden fazla kez yazdırmamız gerektiğinde alt alta onlarca `cout` yazmak yerine bu yapı ile karşılaştım.

## Ne öğrendim?
`for` döngüsünün bir işlemi belirli bir sayıda tekrar etmek için kullanıldığını öğrendim. Parantez içinde sırasıyla başlangıç değeri, devam etme koşulu ve artış miktarı yazılıyor. Koşul doğru olduğu sürece süslü parantez içindeki kodlar tekrar çalışıyor.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 5; i++) {
        cout << i << ". merhaba" << endl;
    }
    return 0;
}
