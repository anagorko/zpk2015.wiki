## Dziedziczenie (inheritance)

```c++
#include <iostream>
using namespace std;

class A
{
protected:
    string name;

public:    
    A() {
        name = "A"; 
    }
    
    void hello() {
        cout << "My name is " << name << "." << endl;
    };
};

class B : public A
{
public:
    B() {
        name = "B";
    }
    
    void hello() {
        cout << "Hi! "; A::hello();
    }    
};

int main()
{
    A a; B b;
    
    a.hello();
    b.hello();
}
```

Dziedziczenie pozwala uniknąć duplikacji kodu, nie jest to jednak główna racja istnienia tego mechanizmu.

## Dziedziczenie wielokrotne i polimorfizm

Ponieważ obie klasy Point i Square implementują ten sam interfejs Figure (tzn. dziedziczą z tej samej klasy Figure), można je w pewien sposób traktować jako obiekty klasy Figure. Po co? Wyobraźmy sobie, że chcemy napisać kod rysujący nasze figury. Będzie on implementowany przez poniższą klasę.

```c++
class Display
{
public:
    void init();
    void close();
    void show();
    
    void drawPoint(double, double);
    void drawLine(double, double, double, double);
    void clear();
};
```

Jest to przykład minimalny. Metoda init() otwiera okno, w którym rysowane będą obiekty. Metoda close() je zamyka. Metoda show() wyświetla narysowaną zawartość w okienku. Metody drawPoint, drawLine i clear rysują punkt o podanych współrzędnych, odcinek o podanych końcach i czyszczą zawartość okna.

Będziemy chcieli, by nasze figury implementowały metodę draw(), rysującą je na ekranie.

Nie żądamy, by każda figura "umiała się" narysować. Będą to umiały te figury, które implementują interfejs Shape.

```c++
class Shape
{
public:
    virtual void draw(Display) = 0;
};
```

Wykorzystamy mechanizm dziedziczenia wielokrotnego.

```c++
class Point : public Figure, public Shape
{
  // ...
```

Deklaracja ta mówi, że klasa Point dziedziczy zarówno z klasy Figure i klasy Shape - w szczególności implementuje metody tam oznaczone jako abstrakcyjne.

Działanie polimorfizmu widzimy w poniższym przykładzie.

```c++
const int n = 5;

int main(int argc, char ** argv)
{
    Figure* f[n];
    
    f[0] = new Square(Point(), 20.0);
    f[0] -> translate(-10.0, -10.0);
    
    f[1] = new Square(*static_cast<Square*>(f[0]));
    f[1] -> scale(2.0);
    
    f[2] = new Square(*static_cast<Square*>(f[0]));
    f[2] -> scale(4.0);
    
    f[3] = new Point(50.0, 50.0);

    f[4] = new Point(70.0, 70.0);
    
    Display d;
    d.init();

    while (true) {
        d.clear();
        for (int i = 0; i < n; i++) {
            dynamic_cast<Shape*>(f[i]) -> draw(d);
        }
        d.show();

        usleep(10000);  

        double m = 1.0;
        for (int i = 0; i < n; i++) {
            f[i] -> rotate(m * 0.02);
            m = -m;
        }
    }
}
```
