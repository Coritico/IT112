#include <stdio.h>

int main() {
    char i;
    double num1, num2, result;

    

    printf("Enter first number: ");
    scanf("%lf", &num1);

    printf("Enter second number: ");
    scanf("%lf", &num2);
    
    printf("Enter an operator (+, -, *, /): ");
    scanf(" %c", &i);

    if (i == '+') {
        result = num1 + num2;
        printf("Result: %.2lf\n", result);
    } else if (i == '-') {
        result = num1 - num2;
        printf("Result: %.2lf\n", result);
    } else if (i == '*') {
        result = num1 * num2;
        printf("Result: %.2lf\n", result);
    } else if (i == '/') {
        if (num2 != 0)
            result = num1 / num2;
        else {
            printf("Error! Division by zero.\n");
            return 1;
        }
        printf("Result: %.2lf\n", result);
    } else {
        printf("Invalid operator.\n");
    }

    return 0;
}
