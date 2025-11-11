#include <iostream>
using namespace std;

class Matrix {
private:
    int rows, cols;
    int **data;  // Pointer to 2D array

public:
    // Dynamic Constructor
    Matrix(int r, int c) {
        rows = r;
        cols = c;
        data = new int*[rows];  // Allocate memory for rows
        for (int i = 0; i < rows; i++) {
            data[i] = new int[cols];  // Allocate memory for columns
        }

        cout << "Enter elements of " << rows << "x" << cols << " matrix:\n";
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                cin >> data[i][j];
            }
        }
    }

    // Copy Constructor (Deep Copy)
    Matrix(const Matrix &m) {
        rows = m.rows;
        cols = m.cols;
        data = new int*[rows];
        for (int i = 0; i < rows; i++) {
            data[i] = new int[cols];
            for (int j = 0; j < cols; j++) {
                data[i][j] = m.data[i][j];
            }
        }
    }

    // Display Function
    void display() {
        cout << "Matrix (" << rows << "x" << cols << "):\n";
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                cout << data[i][j] << " ";
            }
            cout << endl;
        }
    }

    // Destructor
    ~Matrix() {
        for (int i = 0; i < rows; i++)
            delete[] data[i];
        delete[] data;
        cout << "Memory released for " << rows << "x" << cols << " matrix.\n";
    }
};

int main() {
    cout << "Enter size for first matrix (rows cols): ";
    int r, c;
    cin >> r >> c;

    Matrix m1(r, c);
    cout << "\nOriginal Matrix:\n";
    m1.display();

    Matrix m2 = m1; // Copy constructor called
    cout << "\nCopied Matrix:\n";
    m2.display();

    return 0;
}
