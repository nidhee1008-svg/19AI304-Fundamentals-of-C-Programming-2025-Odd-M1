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

```c
#include <stdio.h>

int main(void) {
    printf("Integer: %d, size: %zu bytes\n", 10, sizeof(10));
    printf("Float: %.2f, size: %zu bytes\n", 3.14f, sizeof(3.14f));
    printf("Character: %c, size: %zu bytes\n", 'A', sizeof('A'));
    printf("String: %s, size: %zu bytes\n", "Hello C", sizeof("Hello C"));
    return 0;
}
```

# Output:

Program output

```text
Integer: 10, size: 4 bytes
Float: 3.14, size: 4 bytes
Character: A, size: 4 bytes
String: Hello C, size: 8 bytes
```

# Result:

Printed integer, floating-point, character and string literals with their sizes. The size of a character constant in C is the size of int.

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

```c
#include <stdio.h>
#define PI 3.14159

int main(void) {
    const int DAYS = 7;
    printf("PI = %.5f\nDAYS = %d\n", PI, DAYS);
    return 0;
}
```

# Output:

Program output

```text
PI = 3.14159
DAYS = 7
```

# Result:

Displayed the macro constant PI and the constant variable DAYS.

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

```c
#include <stdio.h>

int main(void) {
    int age = 20;
    float height = 1.75f;
    double pi = 3.1415926535;
    char grade = 'A';
    printf("int: %d\nfloat: %.2f\ndouble: %.10f\nchar: %c\n",
           age, height, pi, grade);
    return 0;
}
```

# Output:

Program output

```text
int: 20
float: 1.75
double: 3.1415926535
char: A
```

# Result:

Declared and displayed values of int, float, double and char variables.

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

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    int a, b;
    printf("Enter two integers: ");
    if (scanf("%d%d", &a, &b) != 2) return 1;
    printf("Sum = %lld\nDifference = %lld\nProduct = %lld\n",
           (long long)a + b, (long long)a - b, (long long)a * b);
    if (b != 0 && !(a == INT_MIN && b == -1))
        printf("Quotient = %d\nRemainder = %d\n", a / b, a % b);
    else
        puts("Division and remainder unavailable.");
    printf("AND = %d\nOR = %d\nXOR = %d\n", a & b, a | b, a ^ b);
    printf("NOT a = %d\nNOT b = %d\n", ~a, ~b);
    if (b >= 0 && (unsigned)b < sizeof(unsigned) * CHAR_BIT)
        printf("Left shift = %u\nRight shift = %u\n",
               (unsigned)a << b, (unsigned)a >> b);
    else
        puts("Invalid shift count.");
    return 0;
}
```

# Output:

Sample input

```text
10 2
```

Program output

```text
Enter two integers: Sum = 12
Difference = 8
Product = 20
Quotient = 5
Remainder = 0
AND = 2
OR = 10
XOR = 8
NOT a = -11
NOT b = -3
Left shift = 40
Right shift = 2
```

# Result:

Performed arithmetic and bitwise operations on the entered integers.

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

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    int ch;
    const char *type;
    printf("Enter a character: ");
    if ((ch = getchar()) == EOF) return 1;
    type = isdigit((unsigned char)ch) ? "Digit" :
           isalpha((unsigned char)ch) ?
               (tolower((unsigned char)ch) == 'a' ||
                tolower((unsigned char)ch) == 'e' ||
                tolower((unsigned char)ch) == 'i' ||
                tolower((unsigned char)ch) == 'o' ||
                tolower((unsigned char)ch) == 'u' ? "Vowel" : "Consonant")
           : "Special Symbol";
    puts(type);
    return 0;
}
```

# Output:

Sample input

```text
A
```

Program output

```text
Enter a character: Vowel
```

# Result:

Classified the entered character using the conditional operator.

