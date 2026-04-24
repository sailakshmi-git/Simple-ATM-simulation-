# Simple-ATM-simulation-
Write a  C program for simple ATM simulation with operations Check Balance, Deposit,  Withdraw,  Exit using switch and update balance accordingly.

Program:

```
#include <stdio.h>

int main() {
    int choice;
    float balance = 1000, amount;

    do {
        printf("\n--- ATM MENU ---\n");
        printf("1. Check Balance\n");
        printf("2. Deposit\n");
        printf("3. Withdraw\n");
        printf("4. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Balance = %.2f\n", balance);
                break;

            case 2:
                printf("Enter amount to deposit: ");
                scanf("%f", &amount);
                balance += amount;
                printf("Updated Balance = %.2f\n", balance);
                break;

            case 3:
                printf("Enter amount to withdraw: ");
                scanf("%f", &amount);
                if (amount <= balance) {
                    balance -= amount;
                    printf("Updated Balance = %.2f\n", balance);
                } else {
                    printf("Insufficient Balance\n");
                }
                break;

            case 4:
                printf("Thank you!\n");
                break;

            default:
                printf("Invalid choice\n");
        }

    } while (choice != 4);

    return 0;
}
```

Output:

<img width="1875" height="1015" alt="image" src="https://github.com/user-attachments/assets/d05e3cf1-8601-4731-a033-2f7bb89b8f7f" />

<img width="1873" height="1020" alt="image" src="https://github.com/user-attachments/assets/7670d812-9a87-41f3-9f55-b5b2ce7aeee1" />

