#include <iostream>
#include <cstdlib>
#include <ctime>

using namespace std;

int main()
{
    // Step 1 : Welcome Message
    cout << "========== NUMBER GUESSING GAME ==========" << endl;

    // Step 2 : Random Number Generate
    srand(time(0));
    int number = rand() % 10 + 1;

    int guess;
    int attempts = 0;

    cout << "\nGuess a number between 1 to 10" << endl;

    // Step 6 : Loop Repeat
    do
    {
        // Step 3 : User Input
        cout << "\nEnter your guess : ";
        cin >> guess;

        // Step 5 : Count Attempts
        attempts++;

        // Step 4 : Check Number
        if (guess > number)
        {
            cout << "Too High!" << endl;
        }
        else if (guess < number)
        {
            cout << "Too Low!" << endl;
        }
        else
        {
            cout << "\nCongratulations! You guessed the correct number!" << endl;
            cout << "Total Attempts : " << attempts << endl;
        }

    } while (guess != number);

    // Step 7 : Game Over Message
    cout << "\n=========== GAME OVER ===========" << endl;

    return 0;
}
