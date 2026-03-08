// g++ atm.cpp -o atm

// pin = 1234
// minimum balance = 750
// maximum deposit = 9999

#include <iostream>
using namespace std;

int main()
{
    int pin;
    int balance = 10000;

    cout << "Enter your PIN: ";
    cin >> pin;

    if(pin != 1234)
    {
        cout << "Invalid PIN\n";
        return 0;
    }

    int menu;

    while(true)
    {
        cout << "\nATM MENU\n";
        cout << "1) Check Balance\n";
        cout << "2) Withdraw\n";
        cout << "3) Deposit\n";
        cout << "4) Exit\n";
        cout << "Enter choice: ";

        cin >> menu;

        if(menu == 1)
        {
            cout << "Current balance = " << balance << endl;
        }

        else if(menu == 2)
        {
            int withdrawAmount;

            cout << "Enter amount to withdraw: ";
            cin >> withdrawAmount;

            if(withdrawAmount <= 0)
            {
                cout << "Invalid amount\n";
            }
            else if(balance - withdrawAmount < 750)
            {
                cout << "Minimum balance of 750 must remain\n";
            }
            else
            {
                balance -= withdrawAmount;
                cout << "Withdrawal successful\n";
                cout << "New balance = " << balance << endl;
            }
        }

        else if(menu == 3)
        {
            int depositAmount;

            cout << "Enter amount to deposit: ";
            cin >> depositAmount;

            if(depositAmount <= 0)
            {
                cout << "Invalid amount\n";
            }
            else if(depositAmount > 9999)
            {
                cout << "Maximum deposit is 9999\n";
            }
            else
            {
                balance += depositAmount;
                cout << "Deposit successful\n";
                cout << "New balance = " << balance << endl;
            }
        }

        else if(menu == 4)
        {
            cout << "Thank you for using the ATM\n";
            break;
        }

        else
        {
            cout << "Invalid option\n";
        }
    }

    return 0;
}
