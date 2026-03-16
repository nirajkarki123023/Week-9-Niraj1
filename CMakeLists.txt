#include <iostream>
#include <cmath>
using namespace std;

void sort(double dataset[], int size);
void displayArray(double dataset[], int size);

int main() {
    cout << "Descriptive Statistics Calculator" << endl;
    const int MAX = 100;
    double originalData[MAX];
    int size = 0;
    cout << "How many numbers? ";
    cin >> size;
    for (int i = 0; i < size; i++) {
        cout << "Value " << i + 1 << ": ";
        cin >> originalData[i];
    }
    double sortedData[MAX];
    for (int i = 0; i < size; i++) {
        sortedData[i] = originalData[i];
    }
    sort(sortedData, size);
    cout << "\nOriginal: ";
    displayArray(originalData, size);
    cout << "Sorted:   ";
    displayArray(sortedData, size);
    double sum = 0;
    for (int i = 0; i < size; i++) {
        sum += originalData[i];
    }
    double mean = sum / size;
    double median;
    if (size % 2 != 0) {
        median = sortedData[size / 2];
    } else {
        median = (sortedData[(size / 2) - 1] + sortedData[size / 2]) / 2.0;
    }
    double range = sortedData[size - 1] - sortedData[0];
    double sumSqDiff = 0;
    for (int i = 0; i < size; i++) {
        sumSqDiff += pow(originalData[i] - mean, 2);
    }
    double variance = sumSqDiff / (size - 1);
    double stdDev = sqrt(variance);
    double modeTable[2][100];
    int filled = 0;
    for (int i = 0; i < size; i++) {
        bool found = false;
        for (int j = 0; j < filled; j++) {
            if (modeTable[0][j] == originalData[i]) {
                modeTable[1][j]++;
                found = true;
                break;
            }
        }
        if (!found) {
            modeTable[0][filled] = originalData[i];
            modeTable[1][filled] = 1;
            filled++;
        }
    }
    double maxFreq = modeTable[1][0];
    for (int i = 1; i < filled; i++) {
        if (modeTable[1][i] > maxFreq) {
            maxFreq = modeTable[1][i];
        }
    }
    bool allEqual = true;
    for (int i = 0; i < filled; i++) {
        if (modeTable[1][i] != maxFreq) {
            allEqual = false;
        }
    }
    cout << "\nCENTRAL TENDENCY" << endl;
    cout << "Mean: " << mean << endl;
    cout << "Median: " << median << endl;
    cout << "Mode: ";
    if (allEqual) {
        cout << "None" << endl;
    } else {
        for (int i = 0; i < filled; i++) {
            if (modeTable[1][i] == maxFreq) {
                cout << "[" << modeTable[0][i] << "]";
            }
        }
        cout << endl;
    }
    cout << "\nDISPERSION" << endl;
    cout << "Range: " << range << endl;
    cout << "Variance: " << variance << endl;
    cout << "Std Deviation: " << stdDev << endl;
    return 0;
}

void sort(double dataset[], int size) {
    for (int i = 0; i < size; i++) {
        int minIndex = i;
        for (int j = i; j < size; j++) {
            if (dataset[j] < dataset[minIndex]) {
                minIndex = j;
            }
        }
        double temp = dataset[i];
        dataset[i] = dataset[minIndex];
        dataset[minIndex] = temp;
    }
}

void displayArray(double dataset[], int size) {
    for (int i = 0; i < size; i++) {
        cout << "[" << dataset[i] << "] ";
    }
    cout << endl;
}
