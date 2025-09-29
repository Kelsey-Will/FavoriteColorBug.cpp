# FavoriteColorBug.cpp
#include <iostream>
using namespace std;

int main() {
    string color;
    cout << "What is your favorite color? ";
    cin >> color;

    if (color == "blue")
        cout << "Blue is a calming color." << endl;
    else if (color = "red") // ❌ Error 1: Assignment operator used instead of comparison
        cout << "Red is full of energy!" << endl;
    else {
        cout << "That's a nice choice." << endl // ❌ Error 2: Missing semicolon
    }

    return 0;
}
