## Zajęcia

### <a name="z11"></a> Jedenaste zajęcia, 17 maja 2016

#### Projekt Piano Tiles

### <a name="z10"></a> Dziesiąte zajęcia, 10 maja 2016

#### Wybór tematów projektów

### <a name="z9"></a> Dziewiąte zajęcia, 3 maja 2016

#### Biblioteka Allegro - kolejka zdarzeń

* Analiza przykładu

```c++
#include <iostream>
using namespace std;

#include <allegro5/allegro.h>

int main(int, char**)
{
    ALLEGRO_DISPLAY *display = NULL;
    ALLEGRO_EVENT_QUEUE *event_queue = NULL;
    ALLEGRO_TIMER *timer = NULL;

    if (!al_init() || !al_install_mouse() || !al_install_keyboard()) {
        cout << "Inicjalizacja nie powiodła się." << endl; return -1;
    }
    
    timer = al_create_timer(1.0);
    display = al_create_display(800, 600);
    event_queue = al_create_event_queue();
    
    if (!timer || !display || !event_queue) {
        cout << "Inicjalizacja nie powiodła się." << endl; return -1;
    }

    al_register_event_source(event_queue, al_get_display_event_source(display));
    al_register_event_source(event_queue, al_get_timer_event_source(timer)); 
    al_register_event_source(event_queue, al_get_mouse_event_source());
    al_register_event_source(event_queue, al_get_keyboard_event_source());

    al_start_timer(timer);

    while (true) {
        ALLEGRO_EVENT ev;
        al_wait_for_event(event_queue, &ev);
        
        // https://www.allegro.cc/manual/5/ALLEGRO_EVENT
        
        cout << "Event type: " << ev.type << " - ";
        
        switch (ev.type) {
        case ALLEGRO_EVENT_KEY_DOWN: cout << "ALLEGRO_EVENT_KEY_DOWN"; break;
        case ALLEGRO_EVENT_KEY_UP: cout << "ALLEGRO_EVENT_KEY_UP"; break;
        case ALLEGRO_EVENT_KEY_CHAR: cout << "ALLEGRO_EVENT_KEY_CHAR"; break;
        case ALLEGRO_EVENT_MOUSE_AXES: cout << "ALLEGRO_EVENT_MOUSE_AXES"; break;
        case ALLEGRO_EVENT_MOUSE_BUTTON_DOWN: cout << "ALLEGRO_EVENT_MOUSE_BUTTON_DOWN"; break;
        case ALLEGRO_EVENT_MOUSE_BUTTON_UP: cout << "ALLEGRO_EVENT_MOUSE_BUTTON_UP"; break;
        case ALLEGRO_EVENT_MOUSE_ENTER_DISPLAY: cout << "ALLEGRO_EVENT_MOUSE_ENTER_DISPLAY"; break;
        case ALLEGRO_EVENT_MOUSE_LEAVE_DISPLAY: cout << "ALLEGRO_EVENT_MOUSE_LEAVE_DISPLAY"; break;
        case ALLEGRO_EVENT_TIMER: cout << "ALLEGRO_EVENT_TIMER"; break;
        case ALLEGRO_EVENT_DISPLAY_CLOSE: cout << "ALLEGRO_EVENT_DISPLAY_CLOSE"; break;
        }
        
        cout << endl;
    }
        
    al_destroy_timer(timer);
    al_destroy_display(display);
    al_destroy_event_queue(event_queue);

    return 0;
}
```

* Przykład - obsługa myszki (mouse.cpp)
* Przykład - kolejka zdarzeń w programie Dynablaster (dynablaster.cpp)

#### Algorytmy sortujące: bubble sort vs merge sort

* Wyjaśnienie działania algorytmów

#### Zadanie domowe. Termin: 10 maja, 23:59

Napisz implementacje algorytmów sortowania bąbelkowego i przez scalanie, implementując metody bubble_sort i merge_sort w poniższym programie.

```c++
#include <iostream>
#include <chrono>
#include <cstdio>
using namespace std;

void swap(int &a, int &b)
{
    int c = a; a = b; b = c;
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void bubble_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void merge_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

void test(int n)
{
    int t1[n], t2[n];
    
    for (int i = 0; i < n; i++) {
        t1[i] = t2[i] = rand();
    }

    cout << "Table size: " << n << endl;

    auto start = chrono::steady_clock::now();
    bubble_sort(t1, 0, n);
    auto end = chrono::steady_clock::now();

    auto diff_bubble = end - start;

    start = chrono::steady_clock::now();
    merge_sort(t2, 0, n);
    end = chrono::steady_clock::now();

    auto diff_merge = end - start;

    for (int i = 0; i < n - 1; i++) {
        if (t1[i] > t1[i + 1]) {
            cout << "  Wrong answer - bubble sort." << endl; break;
        }
        if (t2[i] > t2[i + 1]) {
            cout << "  Wrong answer - merge sort." << endl; break;
        }
    }
    
    cout << "  Bubble sort time: " << chrono::duration <double> (diff_bubble).count() << endl;
    cout << "  Merge sort time: " << chrono::duration <double> (diff_merge).count() << endl;
    cout << "  Ratio: " << (chrono::duration <double> (diff_bubble).count() / chrono::duration <double> (diff_merge).count()) << endl;
}

int main()
{
    test(100);
    test(1000);
    test(10000);
    test(20000);
    test(30000);
    test(50000);
    test(100000);
}
```

### <a name="z8"></a> Ósme zajęcia, 27 kwietnia 2016

#### Biblioteka Allegro - podstawy

* [Instalacja](https://raw.githubusercontent.com/anagorko/zpk2014/master/z7/allegro_codeblocks.pdf)

* Analiza programu. Uzupełnienie: [allegro primitives](https://www.allegro.cc/manual/5/primitives.html)

```c++
#include<iostream>
using namespace std;

#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>
#include <math.h>

const int w = 800;
const int h = 600;

const double a = -3.14;
const double b = 3.14;

double sup, inf, v[w];

double f(double x)
{
    return sin(x);
}

int zero_x()
{
    return w * (0 - a) / (b - a);
}

int zero_y()
{
    return h * (0 - inf) / (sup - inf);
}


void calculate()
{
    sup = -1000000;
    inf = 1000000;
    
    for (int i = 0; i < w; i++) {
        v[i] = f( a + ((b - a) * i) / w );
        
        if (v[i] > sup) { sup = v[i]; }
        if (v[i] < inf) { inf = v[i]; }
    }
    
    cout << "sup = " << sup << endl;
    cout << "inf = " << inf << endl;
}

int main(int argc, char** argv)
{
    ALLEGRO_DISPLAY       *display = NULL;
 
    al_init();
    al_init_primitives_addon();

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
 
    display = al_create_display(w, h);

    calculate();
    
    al_clear_to_color(al_map_rgb(0,0,0));     
    al_draw_line(0, zero_y(), w, zero_y(), al_map_rgb(255,255,255), 2);
    al_draw_line(zero_x(),0, zero_x(), h, al_map_rgb(255,255,255), 2);

    for (int i = 0; i < w; i++) {
        al_draw_pixel(i, h - (v[i] / (sup - inf) * h + zero_y()), al_map_rgb(255,255,255));
    }
    
    al_flip_display();
    
    al_rest(3);
    al_destroy_display(display);    

    return 0;
}
```

#### Wyszukiwanie binarne

* Wyjaśnienie algorytmu podczas zajęć. Dodatkowo [do poczytania](http://main2.edu.pl/main2/courses/show/7/5/).

#### Praca domowa. Termin: 10 maja, 23:59

* Zadanie [Iteracje - smok Heighwaya](http://www.cke.edu.pl/images/_EGZAMIN_MATURALNY_OD_2015/Arkusze_egzaminacyjne/2009/informatyka/PR_2.pdf).
  Dla ciekawych polecam: [artykuł z Delty](http://www.deltami.edu.pl/temat/matematyka/zastosowania/2011/06/26/Uklady_iterowanych_przeksztalcen/), [fractal art](https://www.google.com/search?site=&tbm=isch&source=hp&biw=1280&bih=625&q=fractal+art&oq=fractal+art&gs_l=img.3..0j0i30l9.620.1728.0.1808.11.10.0.1.1.0.85.619.10.10.0....0...1ac.1.64.img..0.11.621.o8TV-D3in_c), [Mandelbulb](https://youtu.be/xO5fXGqeM5c).
* Zadanie [Akcelerator](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/akc/)
* Zadanie [Zagadka Nicolo Tartaglii](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/tar/)

### <a name="z7"></a> Siódme zajęcia, 20 kwietnia 2016

#### Projekt "Simple Address Book"

  Napisz aplikację służącą do zapamiętywania, wyszukiwania i aktualizacji danych adresowych - czyli książkę adresową.

#### Use cases

  Aplikacja powinna pozwalać na wykonanie następujących czynności.

1. Otwarcie wcześniej utworzonej książki adresowej, dając możliwość przechowywania kilku różnych książek.
2. Przegląd zapisanych adresów, z możliwością sortowania ich po imieniu czy nazwisku.
3. Dodawanie nowych wpisów.
4. Modyfikację istniejących wpisów.
5. Kasowanie istniejących wpisów.

#### Specyfikacja

  Będzie to aplikacja obsługiwana z konsoli. Parametry polecenia do wykonania będzie pobierać z konsoli lub z [linii komend](http://c-for-dummies.com/blog/?p=630) ([linia komend w Windows](http://www.bleepingcomputer.com/tutorials/windows-command-prompt-introduction/)). Książkę adresową będzie przechowywać w pliku ([czytanie i zapis z pliku](http://www.cprogramming.com/tutorial/lesson10.html)). Nazwa pliku z wpisami jest jednym z parametrów wykonywanych poleceń.

  Każdy wpis w książce powinien zawierać pola "name", "surname", "email", "phone" (wypełnienie ich nie jest obowiązkowe). Można dodać pole "id" - identyfikator wpisu. Może ono być pomocne np. jako argument podawany przy usuwaniu wpisów z książki.

  Przykładowe polecenia.

1. `list` - wyświetla zawartość książki adresowej; dodanie `sort name` powoduje sortowanie wyświetlanych wpisów z książki po imionach.

2. `add` - dodaje nowy wpis do książki.

3. `modify <id>` - modyfikuje wpis o identyfikatorze <id>

4. `delete <id>` - usuwa wpis o identyfikatorze <id>

#### Projekt

  Zacznij od zaprojektowania klas i ich interfejsów.

  W mojej implementacji utworzyłem klasy

1. Person - obiekty reprezentują pojedyncze wpisy do książki. Klasa implementuje operatory << i >>, wykorzystywane do zapisu i odczytu rekordów.

2. Addressbook - reprezentuje książkę adresową. Zawiera obiekt z klasy `vector<Person>` przechowujący wpisy. Implementuje metody `read(nazwa pliku)` i `write(nazwa pliku)`, oraz metody pozwalające na odszukanie/modyfikację/usunięcie wpisu.

3. UI - klasa implementująca interfejs użytkownika; zawiera np. metodę tworzącą obiekt Person na podstawie odpowiedzi udzielonych przez użytkownika na zadane pytania (oczywiście z wykorzystaniem konsoli).

#### Technikalia

* Zapisywanie do pliku

```c++
    vector<Person> bk;

    void write(string bookname) {
        ofstream bookfile;
        
        bookfile.open(bookname, ios::trunc);
        
        for (Person& p: bk) {
            bookfile << p;
        }
        
        bookfile.close();
    }
```

* Sortowanie (wymaga kompilacji w standardzie C++11)

```c++
    vector<Person> v = book.getPersons();
    sort(begin(v), end(v), [] (const Person& lhs, const Person& rhs) { return lhs.getName() < rhs.getName(); });
```

* Odczytywanie argumentów z linii komend

```c++
int main(int argc, char* argv[])
{
    UI iface;

    if (argc == 1 || (argc > 1 && string(argv[1]) == "help")) {
        iface.help(); 
        return 0;
    }
```

#### Przykładowa sesja z programem

> $ g++ --std=c++11 addressbook.cpp -o abook

> $ ./abook ex

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Contents:
```

> $ ./abook ex add

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Enter contact information: 
Name: Andrzej
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 1 book entries.

Enter contact information: 
Name: Monika
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 2 book entries.

Enter contact information: 
Name: Franciszek 
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex sort name

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
3 Franciszek Nagórko - -
2 Monika Nagórko - -
```

> $ ./abook ex modify 1

```
Simple Address Book 1.0

Read 3 book entries.

Found address book entry: 1 Andrzej Nagórko - -

Enter updated contact information: 
Name: Andrzej
Surname: Nagórko
Email: amn@...
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko amn@... -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex delete 1

```
Simple Address Book 1.0

Read 3 book entries.

Removing address book entry: 1 Andrzej Nagórko amn@... -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 2 book entries.

Contents:

2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

### <a name="z6"></a> Szóste zajęcia, 13 kwietnia 2016

* Uzupełnienie: implementacja stosu (ćwiczenie z alokacji pamięci i wskaźników)
* Klasa vector<>
    * v.push_back(), v.size(), v[], v.pop_back(), v.empty(), v.clear(), v.resize( , )
* Operatory: operator+, operator==
* Kopiowanie obiektów; konstruktor kopiujący, operator podstawienia; przekazywanie referencji
* Modyfikator const
* Operatory +=, -=, *= etc.

Materiały do zajęć na slajdach, dodatkowo warto poczytać

* [C++ Operator Overloading Guidelines](http://courses.cms.caltech.edu/cs11/material/cpp/donnie/cpp-ops.html)
* [Initialization Lists in C++](http://www.cprogramming.com/tutorial/initialization-lists-c++.html)
* [The Rule of Three](http://stackoverflow.com/questions/4172722/what-is-the-rule-of-three)
* [What's the difference between assignment operator and copy constructor?](http://stackoverflow.com/questions/11706040/whats-the-difference-between-assignment-operator-and-copy-constructor)
* [Return value optimization](https://en.wikipedia.org/wiki/Return_value_optimization)

### Zadanie domowe, termin: 19 kwietnia 2016, 23:59

Zaimplementuj metody poniższej klasy

```c++
class Polynomial
{
    vector<double> a;
    
    double findRoot(double, double);
    
public:
    Polynomial();

    double getA(int) const;
    void setA(int, double);
    
    int deg() const;
    
    Polynomial& operator+=(const Polynomial &q);
    const Polynomial operator+(const Polynomial &q) const;

    Polynomial& operator*=(const Polynomial &q);
    const Polynomial operator*(const Polynomial &q) const;

    Polynomial& operator-=(const Polynomial &q);
    const Polynomial operator-(const Polynomial &q) const;

    bool operator==(const Polynomial &q) const;
    bool operator!=(const Polynomial &q) const;

    double v(double x) const;
    
    friend ostream& operator<<(ostream&, const Polynomial&);
        
    const Polynomial differential() const;
    
    vector<double> rationalRoots() const;
    vector<double> realRoots() const;
};

void div(const Polynomial &W, const Polynomial &P, Polynomial &Q, Polynomial &R);
const Polynomial gcd(const Polynomial &, const Polynomial &);
```

### <a name="z5"></a> Piąte zajęcia, 30 marca 2016

* dynamiczna alokacja pamięci, operatory new i delete, sterta i stos

* polimorfizm

```c++
#include<iostream>
using namespace std;

const bool debug = false;

class Expression
{
    virtual ostream& output(ostream&) = 0;
    
public:
    virtual float evaluate() = 0;
    
    virtual ~Expression() = 0;
    
    friend ostream& operator<<(ostream&, Expression*);
};

Expression::~Expression() {}

ostream& operator<<(ostream &os, Expression *e)
{
    return e -> output(os);
}

class Constant : public Expression
{
    float v;

    virtual ostream& output(ostream& os) {
        return os << v;
    }
    
public:
    Constant(float _v) : v(_v) {
        if (debug) { cout << "Constant(" << _v << ")" << endl; }
    }

    ~Constant() {
        if (debug) { cout << "~Constant()" << endl; }
    }
    
    virtual float evaluate() { return v; }    
};

class Plus : public Expression
{
    Expression *l, *r;

    virtual ostream& output(ostream& os) {
        return os << "(" << l << " + " << r << ")";
    }
    
public:
    Plus(Expression *_l, Expression *_r) : l(_l), r(_r) {
        if (debug) { cout << "Plus(" << _l << "," << _r << ")" << endl; }
    }
    
    ~Plus() {
        if (debug) { cout << "~Plus()" << endl; }

        delete l;
        delete r;
    }
    
    virtual float evaluate() { return l -> evaluate() + r -> evaluate(); }
};

class Mult : public Expression
{
    Expression *l, *r;

    virtual ostream& output(ostream& os) {
        return os << "(" << l << " * " << r << ")";
    }

public:
    Mult(Expression *_l, Expression *_r) : l(_l), r(_r) {
        if (debug) { cout << "Mult(" << _l << "," << _r << ")" << endl; }
    }
    
    ~Mult() {
        if (debug) { cout << "~Mult()" << endl; }

        delete l;
        delete r;
    }
    
    virtual float evaluate() { return l -> evaluate() * r -> evaluate(); }
};

int main()
{
    Expression *two = new Constant(2);
    Expression *three = new Constant(3);
    Expression *five = new Plus(two, three);
    
    cout << five << " = " << five -> evaluate() << endl;
    
    delete five;
    
    return 0;   
}
```

Krótsza wersja.

```c++
int main()
{
    Expression *five = new Plus(new Constant(2), new Constant(3));
    
    cout << five << " = " << five -> evaluate() << endl;
    
    delete five;
    
    return 0;   
}
```

"Kalkulator" działający w notacji polskiej (nie odwrotnej notacji polskiej):

```c++
Expression* read_expression()
{
    string token;
    cin >> token;

    if (token == "+") {
        Expression *l, *r;
        
        l = read_expression();
        r = read_expression();
        
        return new Plus(l, r);
    } else if (token == "*") {
        Expression *l, *r;
        
        l = read_expression();
        r = read_expression();

        return new Mult(l, r);
    } else {
        return new Constant(stoi(token));
    }
}

int main()
{
    Expression *e = read_expression();

    cout << e << " = " << e -> evaluate() << endl;
    
    delete e;
    
    return 0;   
}
```

Wskaż błąd w poniższym programie.

```c++
int main()
{    
    Expression *two = new Constant(2);
    Expression *four = new Plus(two, two);
    
    cout << four << " = " << four -> evaluate() << endl;
    
    delete four;
    
    return 0;   
}
```

#### Zadanie domowe. Termin: 19 kwietnia 2016, 23:59

Napisz implementację klasy Stack w poniższym kodzie, zgodnie ze specyfikacją podaną na zajęciach.

Wymagania:

1. Program powinien poprawnie obliczać wartości wyrażeń zapisanych w odwrotnej notacji polskiej (dopuszczalne operatory to + i *)

1. Program powinien prawidłowo reagować na błędnie sformatowane dane wejściowe, np. podając odpowiedni komunikat o błędzie dla wejścia "2 + ="

```c++
#include<iostream>
using namespace std;

class Stack
{
    struct Element
    {
        Element* prev;
        float value;
    };

    Element* t;
    
public:
    Stack();
    ~Stack();
    
    float pop();
    float top();
    
    bool empty();
    void push(float);
};

int main()
{
    Stack s;
    
    while (!cin.eof()) {
        string token;
        cin >> token;
        
        if (token == "+") {
            float l, r;
            
            r = s.pop();
            l = s.pop();
            
            s.push(l + r);
        } else if (token == "*") {
            float l, r;
            
            r = s.pop();
            l = s.pop();
            
            s.push(l * r);
        } else if (token == "=") {
            cout << s.top() << endl;
        } else {
            s.push(stof(token));
        }
    }
}
```

Test przykładowy: po wpisaniu z konsoli

> 2 3 + 4 * =

program powinien wypisać

> 20

### <a name="z4"></a> Czwarte zajęcia, 23 marca 2016

```c++
int main(int argc, char ** argv)
{
    Square s1(Point(0.0, 0.0), 20.0);
    s1.translate(-10.0, -10.0);
 
    Square s2(Point(0.0, 0.0), 20.0);
    s2.translate(-10.0, -10.0);
    s2.scale(2.0);

    Point p1(0.0, 0.0);
    p1.translate(50.0, 0);

    Display d;
    d.init();

    while (true) {
        d.clear();
        s1.draw(d);
        s2.draw(d);
        p1.draw(d);
        d.show();

        usleep(10000);  

        s1.rotate(0.02);
        s2.rotate(-0.02);
        p1.rotate(0.02);
    }
}
```

- [[Abstrakcyjne Klasy Bazowe|abc]]

- [[Dziedziczenie i polimorfizm|polimorfizm]]

- Sterta i stos, zasięg zmiennych i żywot zmiennej lokalnej

#### Zadanie domowe. Termin: 30 marca 2016

Dopisz do pliku `f_zadanie.cpp` klasy Circle i Line implementujące interfejs Figure tak, by kod kompilował się z następującą funkcją `main`.

```c++
int main(int argc, char ** argv)
{
    Figure* f = new Square(Point(10.0, 20.0), 30.0);
    Figure* g = new Point(-5.0, 15.0);

    cout << *f << " ma pole " << f -> area() << endl;
    cout << *g << " ma pole " << g -> area() << endl;

    // Napisz klasy Circle i Line powyżej tak, by poniższy kod się kompilował

    Figure* c = new Circle(Point(40.0, 50.0), 5.0);
    c -> translate(10.0, 5.0);
    c -> rotate(0.5);
    cout << *c << endl;

    Figure* l = new Line(Point(5.0, 7.0), Point(3.0, 2.0));
    l -> rotate(-0.2);
    l -> translate(3.0, 5.0);
    cout << *l << endl;    
}

```


### <a name="z3"></a> Trzecie zajęcia, 9 marca 2016

- Klasy - prezentacja

- Implementacja klasy Point w 2D

```c++
#include<iostream>
#include<math.h>
using namespace std;

class Point
{
    double x, y;

public:
    Point() {}
    Point(double _x, double _y)
    {
        x = _x;
        y = _y;
    }

    ~Point() {}

    void setX(double _x) { x = _x; }
    void setY(double _y) { y = _y; }

    double getX() { return x; }
    double getY() { return y; }

    friend istream& operator>>(istream&, Point&);
};

ostream& operator<<(ostream &o, Point p)
{
    o << "(" << p.getX() << "," << p.getY() << ")";

    return o;
}

istream& operator>>(istream &i, Point &p)
{
    i >> p.x;
    i >> p.y;

    return i;
}

double area_under(Point a, Point b)
{
    return (b.getX() - a.getX()) * (a.getY() + b.getY()) / 2.0;
}

double area(Point a, Point b, Point c)
{
    return fabs(area_under(a,b) + area_under(b,c) + area_under(c,a));
}

int main()
{
    Point p;
    Point q(2.0, 2.0);
    Point r(0.0, 3.0);

    cout << "Podaj wspolrzedne punktu p: ";
    cin >> p;

    cout << "Punkty: " << p << " " << q << " " << r << endl;
    cout << "Pole: " << area(p,q,r) << endl;

    return 0;
}
```

#### Zadanie domowe. Termin: 22 marca 2016, godz 23:59.

Uzupełnij brakujące fragmenty poniższego kodu.

```c++
#include<iostream>
#include<math.h>
using namespace std;

class Point
{
public:
    Point() {}
    Point(double _x, double _y, double _z)
    {
        // ...
    }

    ~Point() {}

    void setX(double _x) { }  // ...
    void setY(double _y) { }  // ...
    void setZ(double _z) { }  // ...
    
    double getX() { }  // ...
    double getY() { }  // ...
    double getZ() { }  // ...
    
    double distanceTo(Point p) {
        // ...
    }
    
    friend istream& operator>>(istream&, Point&);
};

ostream& operator<<(ostream &o, Point p)
{
    // ...
    
    return o;
}

istream& operator>>(istream &i, Point &p)
{
    // ...
        
    return i;
}


double area(Point a, Point b, Point c)
{
    double ab = a.distanceTo(b);
    double bc = b.distanceTo(c);
    double ac = a.distanceTo(c);
    
    double p = (ab + bc + ac) / 2.0;
    
    return sqrt(p * (p - ab) * (p - ac) * (p - bc));
}

int main()
{
    Point p;
    Point q;
    Point r;

    cout << "Podaj wspolrzedne punktu p: ";
    cin >> p;
    cout << "Podaj wspolrzedne punktu q: ";
    cin >> q;
    cout << "Podaj wspolrzedne punktu r: ";
    cin >> r;

    cout << "Punkty: " << p << " " << q << " " << r << endl;
    cout << "Pole: " << area(p,q,r) << endl;

    return 0;
}
```

Kryterium poprawności: dla punktów (1,0,0), (0,1,0), (0,0,1) wynikiem powinno być 0.866025 (jest to trójkąt równoboczny o boku długości pierwiastek z dwóch).

### <a name="z2"></a> Drugie zajęcia, 2 marca 2016

- Omówienie zadań domowych, w tym schematy blokowe zadań wymagających użycia pętli (z lekcji "Pętla while").

- Omówienie zadań z "gwiazdką" z pracy domowej:
    * [[Stół*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sto/]] (zaokrąglanie w dół, zaokrąglanie w górę)
    * [[Wielkanoc*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/wie/]] -- [[metoda Meeusa|https://pl.wikipedia.org/wiki/Wielkanoc#Metoda_Meeusa.2FJonesa.2FButchera]]
    * [[Czy się zatrzyma?*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/czy/]] -- [[fasada BUW|http://main2.edu.pl/static/image07.jpg]]

- Omówienie algorytmów do zadań z drugiej pracy domowej.

    * [[Silnia|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sil/]]:
        układ dwójkowy, zakresy typów całkowitoliczbowych, [[przekroczenie zakresu|https://www.ima.umn.edu/~arnold/disasters/ariane.html]]
    * [[Na przemian|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nap/]]:
        jednoczesne wypisywanie i czytanie danych, obliczenia na bieżąco
    * [[Pierwszy i ostatni|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pie/]]:
        [[dlaczego pieniędzy nie reprezentujemy za pomocą typu float?|http://stackoverflow.com/questions/3730019/why-not-use-double-or-float-to-represent-currency/3730040#3730040]], [[błędy zaokrągleń|https://www.ima.umn.edu/~arnold/disasters/patriot.html]], schemat blokowy rozwiązania
    * [[Liczby pierwsze|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/lic/]]:
        liczba złożona ma dzielnik nie większy od jej pierwiastka, jak sprawdzić, że d <= pierwiastek(l)?
    * [[Palindrom|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pal/]]:
        klasa string i jej metody ([], .length())
    * [[Oceny|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/oce/]]:
        kubełki (przykład - zliczanie samogłosek); litery jako liczby, arytmetyka na literach
    * [[Największy wspólny dzielnik|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nwd/]]:
        napisz funkcję obliczającą nwd(a,b) i uogólnij wzór nwd(a,b,c) = nwd(nwd(a,b),c).
    * [[Wicemistrz|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/wic/]]:
        napisz funkcję int najwieksza_mniejsza(int t[], int m) 
        obliczającą największą liczbę w tablicy t mniejszą od m.
    * [[Duże liczby|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/duz/]]:
        jak reprezentować relacje "=, <=, >=, >" za pomocą relacji ">"?
        jak zaimplementować relację ">" na napisach reprezentujących liczby?
    * [[Koło|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/kol/]]:
        formatowanie wyjścia (manipulatory setprecision i fixed)
    * [[Ostatnia cyfra|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/ost/]]:
        przepełnianie zakresu, obliczenia modulo 10, jak można wykorzystać cykl w ciągu ostatnich cyfr?
    * [[Dwa markety|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/dwa/]]:
        algorytmy "brute force", schemat blokowy rozwiązania

### Zadania domowe. Termin: 8 marca 2016, godz 23:59.

* Dziękuję tym, którzy wypełnili ankietę. Pozostałym o niej przypominam: [[ankieta|http://goo.gl/forms/VvCvigVFHA]].

* Rozwiąż zadania z "gwiazdką" wymienione powyżej. Wynikiem powinny pliki: 

> sto.cpp, wie.cpp, czy.cpp

zamieszczone w katalogu <twój katalog>/p2/ w repozytorium.

* Przerób lekcje "Pętla for i tablice", "Więcej o pętlach i tablicach", "Funkcje", "Efektywność programów" z kursu [[wstępu do programowania|http://main2.edu.pl/main2/courses/show/6/]].

* Rozwiąż zadania z kursu. Zadania z gwiazdką z nowych lekcji nie są obowiązkowe. Wynikiem powinny pliki: 

> pot.cpp, pom.cpp, lus.cpp (z poprzednich zajęć)
> sil.cpp, nap.cpp, pie.cpp, (pap.cpp), lic.cpp, pal.cpp, oce.cpp, (szy.cpp),
> nwd.cpp, wic.cpp, duz.cpp, (wes.cpp), kol.cpp, ost.cpp, dwa.cpp, (tas.cpp)

zamieszczone w katalogu <twój katalog>/p2/ w repozytorium. (Nazwy plików w nawiasach odpowiadają zadaniom nieobowiązkowym.)

* Swoje rozwiązania przetestuj zgłaszając je w serwisie [[MAIN2|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/submissions/]].

### <a name="z1"></a> Pierwsze zajęcia, 24 lutego 2016

- Computational Thinking - kilka słów wstępu.

- [[Zasady zaliczenia|Zasady]].

- [[Konfiguracja kont i oprogramowania|Konfiguracja]]. **Uwaga**: do wykonania zadań domowych z pierwszych dwóch zajęć wystarczą konta w serwisach GitHub i MAIN2 oraz [kompilator online](http://cpp.sh).


#### Zadania domowe. Termin: 1 marca 2016, godz 23:59.

* Proszę o wypełnienie [[anonimowej ankiety|http://goo.gl/forms/VvCvigVFHA]].

* Przerób lekcje "Pierwszy program w C++", "Wczytywanie, wypisywanie, zmienne", "Instrukcja warunkowa if", "Instrukcja przypisania i typ znakowy char", "Pętla while" z kursu [[wstępu do programowania|http://main2.edu.pl/main2/courses/show/6/]]. 

* Rozwiąż zadania z kursu. Zadania z gwiazdką nie są w tej pracy domowej obowiązkowe. Wynikiem powinny pliki: 

>  nao.cpp, pro.cpp, cza.cpp, max.cpp, cwi.cpp, tro.cpp, (sto.cpp), 
> lan.cpp, kod.cpp, pod.cpp, (wie.cpp), pot.cpp, pom.cpp, lus.cpp, (czy.cpp) 

 zamieszczone w katalogu <twój katalog>/p1/ w repozytorium.

*Uwaga*: termin rozwiązania zadań pot.cpp, pom.cpp, lus.cpp jest przesunięty na 8 lutego (zachęcam do zrobienia zadań już teraz - tych, którzy potrafią).

* Swoje rozwiązania przetestuj zgłaszając je w serwisie [[MAIN2|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/submissions/]]. Podczas zajęć 2 marca poproszę o pokazanie wyników.