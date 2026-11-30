# Module-8

## Name: Joshna.M
## Reference Number: 212225230118

# EXP NO: 6 – C Program to Print the Lowercase English Word Corresponding to the Number

# Aim
To write a C program to print the lowercase English word corresponding to the number.

# Algorithm
1. Start.
2. Declare an integer variable n.
3. Read the value of n from the user.
4. Use a switch statement to check the value of n.
5. Print the corresponding English word.
6. If the number does not match any case, print "Greater than 13".
7. Stop.
   
# Program
```
#include <stdio.h>
int main()
{
    int n;
    scanf("%d", &n);
    switch(n)
    {
        case 5:
            printf("seventy one");
            break;
        case 6:
            printf("seventy two");
            break;
        case 7:
            printf("seventy three");
            break;
        case 8:
            printf("seventy four");
            break;
        case 9:
            printf("seventy five");
            break;
        case 10:
            printf("seventy six");
            break;
        case 11:
            printf("seventy seven");
            break;
        case 12:
            printf("seventy eight");
            break;
        case 13:
            printf("seventy nine");
            break;
        default:
            printf("Greater than 13");
    }
    return 0;
}
```
# Output

<img width="821" height="227" alt="image" src="https://github.com/user-attachments/assets/70c2a163-8e16-4242-9f73-b216758d9f6b" />

# Result
Thus, the program is verified successfully.

# EXP NO: 7 – C Program to Print Ten Space-Separated Integers in a Single Line Denoting the Frequency of Each Digit

# Aim
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 9.

# Algorithm:
1. Start.
2. Declare a character array a[50].
3. Read the input string.
4. Use an outer loop to check each digit from 0 to 9.
5. Initialize the counter c to 0.
6. Traverse the string and count the occurrences of the current digit.
7. Print the frequency of each digit separated by spaces.
8. Stop.
   
# Program:
```
#include <stdio.h>
int main()
{
    char a[50];
    int i, j, c;
    scanf("%s", a);
    for(i = 0; i <= 9; i++)
    {
        c = 0;
        for(j = 0; a[j] != '\0'; j++)
        {
            if(a[j] == i + '0')
            {
                c++;
            }
        }
        printf("%d ", c);
    }
    return 0;
}
```
# Output

<img width="825" height="257" alt="image" src="https://github.com/user-attachments/assets/91891a2c-b2e4-45f3-8cfd-efd528a821bf" />

# Result
Thus, the program is verified successfully.

# EXP NO: 8 – C Program to Print All Permutations in Strict Lexicographical Order

# Aim
To write a C program to print all permutations of the given strings in strict lexicographical order.

# Algorithm
1. Start.
2. Declare variables to store the number of strings and an array of string pointers.
3. Read the number of strings.
4. Dynamically allocate memory for each string.
5. Read all the strings.
6. Sort the strings in lexicographical order.
7. Generate all possible permutations in lexicographical order.
8. Print each permutation.
9. Free the dynamically allocated memory.
10. Stop.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int compare(const void *a, const void *b)
{
    return strcmp(*(char **)a, *(char **)b);
}
void swap(char **a, char **b)
{
    char *temp = *a;
    *a = *b;
    *b = temp;
}
int nextPermutation(char **s, int n)
{
    int i = n - 2;
    int j;
    while(i >= 0 && strcmp(s[i], s[i + 1]) >= 0)
        i--;
    if(i < 0)
        return 0;
    j = n - 1;
    while(strcmp(s[j], s[i]) <= 0)
        j--;
    swap(&s[i], &s[j]);
    for(int l = i + 1, r = n - 1; l < r; l++, r--)
        swap(&s[l], &s[r]);
    return 1;
}
int main()
{
    int n, i;
    char **s;
    scanf("%d", &n);
    s = malloc(n * sizeof(char *));
    for(i = 0; i < n; i++)
    {
        s[i] = malloc(50 * sizeof(char));
        scanf("%49s", s[i]);
    }
    qsort(s, n, sizeof(char *), compare);
    do
    {
        for(i = 0; i < n; i++)
            printf("%s ", s[i]);
        printf("\n");
    } while(nextPermutation(s, n));
    for(i = 0; i < n; i++)
        free(s[i]);
    free(s);
    return 0;
}
```
# Output

<img width="814" height="370" alt="image" src="https://github.com/user-attachments/assets/abd549cf-b9d2-4ff0-967b-2c983ec02590" />

# Result
Thus, the program is verified successfully.

# EXP NO: 9 – C Program to Print a Pattern of Numbers from 1 to N

# Aim
To write a C program to print a pattern of numbers from 1 to N as shown below.

# Algorithm:
1. Start.
2. Declare integer variables n, i, j, min, and len.
3. Read the value of n.
4. Calculate the length of the square matrix using len = n * 2 - 1.
5. Use nested loops to generate the pattern.
6. Calculate the minimum distance from the current position to the four borders.
7. Print the corresponding number.
8. Stop.
   
# Program
```
#include <stdio.h>
int main()
{
    int n, i, j, min, len;
    scanf("%d", &n);
    len = n * 2 - 1;
    for(i = 0; i < len; i++)
    {
        for(j = 0; j < len; j++)
        {
            min = i;
            if(j < min)
                min = j;
            if(len - 1 - i < min)
                min = len - 1 - i;
            if(len - 1 - j < min)
                min = len - 1 - j;
            printf("%d ", n - min);
        }
        printf("\n");
    }
    return 0;
}
```
# Output

<img width="798" height="372" alt="image" src="https://github.com/user-attachments/assets/317cf6ba-3418-46b5-a36a-74ac57bda633" />

# Result
Thus, the program is verified successfully.

# EXP NO: 10 – C Program to Find the Square of a Number Using Function Without Arguments with Return Type

# Aim
To write a C program that calculates the square of a number using a function without arguments and with a return type.

# Algorithm
1. Start.
2. Define a function square() without arguments and with an integer return type.
3. Declare an integer variable inside the function.
4. Read a number from the user.
5. Calculate the square by multiplying the number by itself.
6. Return the calculated square.
7. Call the square() function from the main function.
8. Print the result.
9. Stop.
    
# Program
```
#include <stdio.h>
int square()
{
    int n;
    scanf("%d", &n);
    return n * n;
}
int main()
{
    int result;
    result = square();
    printf("Square = %d", result);
    return 0;
}
```
# Output

<img width="777" height="224" alt="image" src="https://github.com/user-attachments/assets/af85c47e-b655-4744-8c7f-d7d7e62bcd76" />

# Result
Thus, the program is verified successfully.

