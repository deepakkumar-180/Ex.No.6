# Ex.No.6 AI-Assisted Programming and Debugging

# Date:
# Register no.212225230042
# NAME : DEEPAKKUMAR S
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# 1.AI Tools Required:
<p>ChatGPT

Google Gemini

Claude</p>
# 2.Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.
# 3. PERSONA-BASED PROMPT
<h4>Prompt:</h4>
<p>Act as an experienced software programmer. Develop a student performance system using Python. Calculate the average of five subject marks, assign grades and display pass or fail status. Explain the code and identify possible errors.</p>

# 4. AI-GENERATED CODE

<h4>Python Program</h4>

```
marks = [85, 90, 78, 88, 92]

average = sum(marks) / 5

if average >= 90:
    grade = "A"
elif average >= 75:
    grade = "B"
elif average >= 60:
    grade = "C"
else:
    grade = "F"

status = "PASS" if all(m >= 35 for m in marks) else "FAIL"

print("Average:", average)
print("Grade:", grade)
print("Status:", status)
```
<h4>OUTPUT:</h4>
<P>Average: 86.6
Grade: B
Status: PASS</P>

<H4>C PROGRAMMIN</H4>

```
#include <stdio.h>

int main() {
    int marks[5], sum = 0, i;
    float avg;

    for(i = 0; i < 5; i++) {
        printf("Enter mark: ");
        scanf("%d", &marks[i]);
        sum += marks[i];
    }

    avg = sum / 5.0;

    printf("Average: %.2f\n", avg);

    if(avg >= 90)
        printf("Grade: A\n");
    else if(avg >= 75)
        printf("Grade: B\n");
    else if(avg >= 60)
        printf("Grade: C\n");
    else
        printf("Grade: F\n");

    if(marks[0]>=35 && marks[1]>=35 &&
       marks[2]>=35 && marks[3]>=35 && marks[4]>=35)
        printf("Status: PASS\n");
    else
        printf("Status: FAIL\n");

    return 0;
}

```

<H4>OUTPUT:</H4>
<P>Enter mark: 85
Enter mark: 90
Enter mark: 78
Enter mark: 88
Enter mark: 92
Average: 86.60
Grade: B
Status: PASS</P>
<H4>JAVA PROGRAMMING:</H4>

```
import java.util.Scanner;

class StudentPerformance {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int[] marks = new int[5];
        int sum = 0;

        for(int i = 0; i < 5; i++) {
            System.out.print("Enter mark: ");
            marks[i] = sc.nextInt();
            sum += marks[i];
        }

        double avg = sum / 5.0;

        System.out.println("Average: " + avg);

        if(avg >= 90)
            System.out.println("Grade: A");
        else if(avg >= 75)
            System.out.println("Grade: B");
        else if(avg >= 60)
            System.out.println("Grade: C");
        else
            System.out.println("Grade: F");

        boolean pass = true;

        for(int m : marks) {
            if(m < 35)
                pass = false;
        }

        System.out.println("Status: " +
            (pass ? "PASS" : "FAIL"));

        sc.close();
    }
}
```
<H4>OUTPUT:</H4>
<P>Enter mark: 85
Enter mark: 90
Enter mark: 78
Enter mark: 88
Enter mark: 92
Average: 86.6
Grade: B
Status: PASS</P>

# 5. BUG IDENTIFICATION AND DEBUGGING
<H4>Prompt:</H4>
<P>Act as a debugging expert. Identify possible errors in the student performance program and suggest corrections.</P>
<H4>Identified Bugs:
</H4>
<P>Negative marks may be accepted.

Marks above 100 may be accepted.

Invalid inputs may cause errors.

Every subject must have a minimum passing mark.

Solution: Input validation and error handling were added to improve program reliability.

</P>

# 6. CODE OPTIMIZATION

<H4>Prompt:</H4>
<P>Optimize the Python program to improve readability and efficiency</P>
<H4>Optimized Code:</H4>

```
def result(marks):
    avg = sum(marks) / len(marks)

    grade = "A" if avg >= 90 else "B" if avg >= 75 else "C" if avg >= 60 else "F"

    status = "PASS" if all(m >= 35 for m in marks) else "FAIL"

    return avg, grade, status

print(result([85, 90, 78, 88, 92]))

```

# 7. COMPLEXITY ANALYSIS

<img width="697" height="318" alt="image" src="https://github.com/user-attachments/assets/2d29bcbd-0b25-48cb-93ee-662ea940a7a9" />

# 8. UNIT TESTING

<img width="782" height="237" alt="image" src="https://github.com/user-attachments/assets/995373c8-1de9-4c85-abe0-7e1b201dd1af" />

# 9. AI TOOLS COMPARISON

<img width="813" height="252" alt="image" src="https://github.com/user-attachments/assets/ebff9a6d-c1b4-4092-a129-8465e5cd582c" />

# 10. MANUAL CODING VS AI CODING

<img width="740" height="312" alt="image" src="https://github.com/user-attachments/assets/2f335357-e937-4dc8-b8ee-b74faa2dd168" />


# Conclusion:
<P>In this experiment, multiple AI tools were used for programming, debugging and code optimization. Python, C and Java code generation was explored. The results show that AI tools reduce coding time, identify errors and help generate test cases. Human verification is necessary to ensure code correctness.</P>

# Result: The corresponding Prompt is executed successfully.
