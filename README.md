# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main(void) {
    printf("Integer literal: %d | Size: %zu bytes\n", 10, sizeof(10));
    printf("Float literal: %f | Size: %zu bytes\n", 3.14, sizeof(3.14));
    printf("Character literal: %c | Size: %zu bytes\n", 'A', sizeof('A'));
    printf("String literal: %s | Size: %zu bytes\n", "Hello C", sizeof("Hello C"));

    return 0;
}
# Output:
<img width="367" height="167" alt="image" src="https://github.com/user-attachments/assets/9d086fd0-55b3-4fc7-b915-7fe4db4e1db7" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define PI 3.14159

int main(void) {
    const int DAYS = 7;

    printf("Macro constant PI: %.5f\n", PI);
    printf("Constant variable DAYS: %d\n", DAYS);

    return 0;
}
# Output:
<img width="260" height="82" alt="image" src="https://github.com/user-attachments/assets/61fa381d-dbed-464d-90dc-d5fefd6a1db0" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int age = 20;
    float price = 99.5f;
    double pi = 3.1415926535;
    char grade = 'A';

    printf("Integer (int): %d\n", age);
    printf("Float (float): %.2f\n", price);
    printf("Double (double): %.10lf\n", pi);
    printf("Character (char): %c\n", grade);

    return 0;
}
# Output:
<img width="321" height="132" alt="image" src="https://github.com/user-attachments/assets/7dcf80bc-c2bc-4864-af4e-330009c99a7b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.



# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    int a, b;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (a + b) = %d\n", a + b);
    printf("Subtraction (a - b) = %d\n", a - b);
    printf("Multiplication (a * b) = %d\n", a * b);

    if (b != 0) {
        printf("Division (a / b) = %d\n", a / b);
        printf("Remainder (a %% b) = %d\n", a % b);
    } else {
        printf("Division and remainder undefined (b == 0).\n");
    }

    printf("\n--- Bitwise Operations ---\n");
    printf("AND (a & b) = %d\n", a & b);
    printf("OR (a | b) = %d\n", a | b);
    printf("XOR (a ^ b) = %d\n", a ^ b);

    if (b >= 0 && b < (int)(sizeof(int) * 8)) {
        printf("Left shift (a << b) = %d\n", a << b);
        printf("Right shift (a >> b) = %d\n", a >> b);
    } else {
        printf("Shift operations skipped (b out of safe range).\n");
    }

    printf("Bitwise NOT (~a) = %d\n", ~a);
    printf("Bitwise NOT (~b) = %d\n", ~b);

    return 0;
}
# Output:
<img width="275" height="462" alt="image" src="https://github.com/user-attachments/assets/d5d33e5d-8061-4520-b4f8-9526770391b1" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    char ch;

    printf("Enter a character: ");
    if (scanf(" %c", &ch) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    const char *category =
        (ch >= '0' && ch <= '9') ? "Digit" :
        (((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) ?
            ((ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
              ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
                ? "Vowel" : "Consonant")
            : "Special Symbol");

    printf("%s\n", category);

    return 0;
}
# Output:
<img width="202" height="62" alt="image" src="https://github.com/user-attachments/assets/6459c685-a3f7-4d2f-9ae7-eb01d55fe214" />
<img width="198" height="62" alt="image" src="https://github.com/user-attachments/assets/8747ccb0-07a4-43d2-92b4-49d565f65eb0" />
<img width="191" height="77" alt="image" src="https://github.com/user-attachments/assets/5463680b-751c-4bb9-9065-799a1af599de" />
<img width="210" height="52" alt="image" src="https://github.com/user-attachments/assets/fd11e5ed-3480-40e4-a759-b29ea8307098" />




# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


