# Ex.No.6 AI-Assisted Programming and Debugging

# Date:
# Register no.
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# AI Tools Required:
<p>ChatGPT

Google Gemini

Claude</p>
# Explanation:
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





# Conclusion:


# Result: The corresponding Prompt is executed successfully.
