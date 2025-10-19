# EX-16-LEFT-SHIFT-OPERATION
## AIM
To write a C Program to perform the basic left shift operation for 44 integer number with 3 shifts.

## ALGORITHM
1.	Start the program.
2.	Assign values of a and b as 44 and 3.
3.	Use left shift operator (<<) and shift the value of a three times.
4.	Display the result.
5.	Stop the program.

## PROGRAM
```
#include <stdio.h>

int main(void) {
    int x = 44;
    int shift_amount = 3;
    int result = x << shift_amount;

    printf("Original value: %d\n", x);
    printf("After left shifting by %d: %d\n", shift_amount, result);

    return 0;
}
```


## OUTPUT
```
Original number: 44
After left shifting by 3 positions: 352
```


## RESULT
Thus the program to perform the basic left shift operation for 44 integer number with 3 shifts has been executed successfully.




 
 


# EX-17-TWO-NUMBERS-ARE-EQUAL-OR-NOT


## AIM

Write a C Program to check whether the two numbers are equal or not using simple if statement.

## ALGORITHM

1.	Start the program.
2.	Read two numbers.
3.	If first number is equal to second number, display both are equal.
4.	Otherwise display both are not equal.
5.	Stop the program.

## PROGRAM

```
#include<stdio.h>
int main()
{
	int num1,num2;

	scanf("%d %d",&num1,&num2);
	if(num1%10==num2%10)
	{
		printf("%d and %d are equal",num1%10,num2%10);
	}
	else
	{
		printf("%d and %d are not equal",num1%10,num2%10);
	}
	return 0;
}
```
## OUTPUT

![WhatsApp Image 2025-10-19 at 18 13 11_81dc1675](https://github.com/user-attachments/assets/81f570cd-9451-4c79-b3a2-b861501d342d)

           
## RESULT

Thus the program to check whether the two numbers are equal or not using simple if statement has been executed successfully
 
 


# EX-18-STRING-LOWERCASE-CONVERSION
## AIM
Write a C Program to convert the given string into lowercase.

## ALGORITHM
1.	Start the program.
2.	Read a string variable.
3.	Using tolower( ) function convert the given string into its lowercase.
4.	Display the result.
5.	Stop the program.

## PROGRAM
```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char str[50];
    int i;

    scanf("%s", str);  // Read string

    for(i = 0; str[i] != '\0'; i++)
        str[i] = tolower(str[i]);  // Convert to lowercase

    printf("Lower case String is:%s", str);

 return 0;
}
```

## OUTPUT

![WhatsApp Image 2025-10-19 at 18 14 59_f368f3c3](https://github.com/user-attachments/assets/27ca331a-ee49-46eb-8051-160a2e315ce7)


## RESULT
Thus the program to convert the given string into lowercase has been executed successfully
 
 


# EX-19-COUNT-OF-WORDS-IN-A-STRING
## AIM
Write a C Program to count the total number of words in a given string using do While loop.

## ALGORITHM
1.	Start the program.
2.	Read a string variable.
3.	Using for loop, inspect the string character by character.
4.	Whenever a space is encountered increment count by 1.
5.	Display the result.
6.	Stop the program.

## PROGRAM
```
#include <stdio.h>

int main()
{
    char str[100];
    int i,count =0,inwords = 0;
    fgets(str,sizeof(str),stdin);
    
    for(i=0; str[i] != '\0'; i++)
  {   if(str[i]== ' ' || str[i] == '\n' || str[i] == '\t')
    {
        inwords = 0;
    }
     else if(inwords == 0)
     {
         inwords = 1;
         count++;
     }
  }
     printf("%d",count);
     return 0;
}
```
## OUTPUT


![WhatsApp Image 2025-10-19 at 18 17 14_865e58e6](https://github.com/user-attachments/assets/ebb2d1f7-42d5-4abf-a7a9-618cc3dd6de2)



## RESULT
Thus the program to count the total number of words in a given string using do While loop has been executed successfully
 
 


# EX  -20 -COMPARING TWO STRINGS
## AIM
write a Program to compare two strings without using strcmp().
## ALGORITHM
Step 1: Start the program.
Step 2: Declare two character arrays c1 and c2 of size 100 to store the strings. Also, declare an integer variable
             flag and initialize it to 0, and i for indexing.      
Step 3: Read the first string c1 using scanf("%[^\n]", c1); — this reads input until a newline is encountered 
            (i.e., can include spaces).
Step 4: Read the second string c2 using scanf("%s", c2); — this reads input until a space or newline (i.e., no 
            spaces in the second string).
Step 5: Start comparing characters of both strings from index i = 0.
Step 6: Repeat the following while neither c1[i] nor c2[i] is '\0' (i.e., end of string):
•	If c1[i] is not equal to c2[i], set flag = 1.
•	Increment i by 1.
Step 7: After the loop, check the value of flag:
•	If flag == 0, print "strings are same".
•	Otherwise, print "strings are not same".
Step 8: End the program.

## PROGRAM
```
#include <stdio.h>

int compareStringsArray(const char s1[], const char s2[]) {
    int i = 0;

    // Compare character by character
    while (s1[i] != '\0' && s2[i] != '\0') {
        if (s1[i] != s2[i]) {
            // Return difference (lexicographically)
            return (unsigned char)s1[i] - (unsigned char)s2[i];
        }
        i++;
    }

    // If both ended at the same time, they are equal
    if (s1[i] == '\0' && s2[i] == '\0') {
        return 0;
    }
    // Otherwise, one ended before the other
    if (s1[i] == '\0') {
        return - (unsigned char)s2[i];
    } else {
        return (unsigned char)s1[i];
    }
}

int main(void) {
    char str1[100];
    char str2[100];

    printf("Enter first string: ");
    if (fgets(str1, sizeof(str1), stdin) == NULL) {
        return 1;
    }
    printf("Enter second string: ");
    if (fgets(str2, sizeof(str2), stdin) == NULL) {
        return 1;
    }

    // Remove newline from fgets if present
    {
        int i;
        for (i = 0; str1[i] != '\0'; i++) {
            if (str1[i] == '\n') { str1[i] = '\0'; break; }
        }
        for (i = 0; str2[i] != '\0'; i++) {
            if (str2[i] == '\n') { str2[i] = '\0'; break; }
        }
    }

    int res = compareStringsArray(str1, str2);

    if (res == 0) {
        printf("The strings are **equal**.\n");
    } else if (res < 0) {
        printf("First string is **lexicographically smaller** than second.\n");
    } else {
        printf("First string is **lexicographically greater** than second.\n");
    }

    return 0;
}

```

## OUTPUT
 
```
input
Enter first string: Peach  
Enter second string: Pear
output 
First string is lexicographically greater than second.
```
## RESULT
Thus the C Program to compare two strings without using strcmp() has been executed successfully.

