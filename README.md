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

int main() {
    
    printf("Integer literal: %d\n", 42);
    printf("Float literal: %f\n", 3.14);
    printf("Character literal: %c\n", 'A');
    printf("String literal: %s\n", "Hello, World!");

    return 0;
}

# Output:
<img width="1240" height="366" alt="image" src="https://github.com/user-attachments/assets/c2da4140-8dc9-4829-ba10-592e9fbe9d88" />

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

int main() {
    const int DAYS = 7;

    printf("Value of macro constant PI: %.5f\n", PI);
    printf("Value of constant variable DAYS: %d\n", DAYS);

    return 0;
}



# Output:
<img width="1318" height="396" alt="image" src="https://github.com/user-attachments/assets/427f4813-b85b-4bd9-bf13-11c267f9990f" />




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

int main() {
    // Declaring and initializing variables of different data types
    int age = 20;
    float height = 5.9f;
    double distance = 123456.789012;
    char grade = 'A';

    // Displaying the values using appropriate format specifiers
    printf("Integer (int) value: %d\n", age);
    printf("Float (float) value: %f\n", height);
    printf("Double (double) value: %lf\n", distance);
    printf("Character (char) value: %c\n", grade);

    return 0;
}
# Output:
<img width="1250" height="557" alt="image" src="https://github.com/user-attachments/assets/334e1829-a13b-49d0-9273-6a76637bc0c9" />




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

int main() {
    int a, b;

    // Reading two integers from the user
    printf("Enter first integer: ");
    scanf("%d", &a);
    printf("Enter second integer: ");
    scanf("%d", &b);

    // Arithmetic Operations
    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (%d + %d) = %d\n", a, b, a + b);
    printf("Subtraction (%d - %d) = %d\n", a, b, a - b);
    printf("Multiplication (%d * %d) = %d\n", a, b, a * b);

    if (b != 0) {
        printf("Division (%d / %d) = %d\n", a, b, a / b);
        printf("Remainder (%d %% %d) = %d\n", a, b, a % b);
    } else {
        printf("Division and Remainder: Undefined (cannot divide by zero)\n");
    }

    // Bitwise Operations
    printf("\n--- Bitwise Operations ---\n");
    printf("Bitwise AND (%d & %d) = %d\n", a, b, a & b);
    printf("Bitwise OR (%d | %d) = %d\n", a, b, a | b);
    printf("Bitwise XOR (%d ^ %d) = %d\n", a, b, a ^ b);
    printf("Left Shift (%d << 1) = %d\n", a, a << 1);
    printf("Right Shift (%d >> 1) = %d\n", a, a >> 1);
    printf("Bitwise NOT (~%d) = %d\n", a, ~a);
    printf("Bitwise NOT (~%d) = %d\n", b, ~b);

    return 0;
}

# Output:
<img width="540" height="610" alt="image" src="https://github.com/user-attachments/assets/676a2f81-426f-4ccd-9810-f68b4a0fb232" />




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

int main() {
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    // Nested ternary operator to classify the character
    ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z'))
        ? ((ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U' ||
            ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u')
               ? printf("'%c' is a Vowel.\n", ch)
               : printf("'%c' is a Consonant.\n", ch))
        : ((ch >= '0' && ch <= '9')
               ? printf("'%c' is a Digit.\n", ch)
               : printf("'%c' is a Special Symbol.\n", ch));

    return 0;
}

# Output:
<img width="331" height="128" alt="image" src="https://github.com/user-attachments/assets/acc91e34-b0f4-4d91-b858-9e78b7829852" />


<img width="335" height="170" alt="image" src="https://github.com/user-attachments/assets/40f1e5f0-3fdd-4ac5-af17-dd8834a58cbf" />


<img width="328" height="177" alt="image" src="https://github.com/user-attachments/assets/3c889589-9b15-4889-a25d-9bef01801b31" />

<img width="383" height="167" alt="image" src="https://github.com/user-attachments/assets/88201069-9b77-46cc-80bd-a16d2e3d99e5" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


