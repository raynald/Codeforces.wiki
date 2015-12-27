#std::complex#

We can define our point class by typing **typedef complex<double> point;** at the start of our program. To access our x- and y-coordinates, we can macro the **real()** and **imag()** functions by using *#define*. Of course, don't forget to _#include \<complex\>_ before anything.

    #include <iostream>
    #include <complex>
    using namespace std;

    // define x, y as real(), imag()
    typedef complex<double> point;
    #define x real()
    #define y imag()

    // sample program
    int main() {
    	point a = 2;
        point b(3, 7);
    	cout << a << ' ' << b << endl; // (2, 0) (3, 7)
    	cout << a + b << endl;         // (5, 7)
    }

#ios::sync_with_stdio(false)#
Make sure to use 'printf' if handle large output

#std::unique#
Remove consecutive duplicates
#std::lower_bound#
Returns an iterator pointing to the first element in the range [first,last) which does not compare less than val.