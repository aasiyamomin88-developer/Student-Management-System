# Student-Management-System
A web-based/desktop Student Management System to track records, manage courses, and process grades efficiently.


\\Aasiya Momin

#include<stdio.h>
int main()
{
    int rollno, age, marks1, marks2, marks3, marks4, marks5, total;
    char name[20];
    char grade;
    float perc;
    for(int i = 0; i < 5; i++)
     {
        printf("Enter details for student %d:\n", i + 1);
        printf("Enter roll number: ");
        scanf("%d", &rollno);   
        printf("Enter name: ");
        scanf("%s", name); 
        printf("Enter age: ");
        scanf("%d", &age);  
        printf("Enter marks for 5 subjects:\n");
        printf("Subject 1: ");
        scanf("%d", &marks1);
        printf("Subject 2: ");
        scanf("%d", &marks2);
        printf("Subject 3: ");
        scanf("%d", &marks3);
        printf("Subject 4: ");
        scanf("%d", &marks4);
        printf("Subject 5: ");
        scanf("%d", &marks5);
        total = marks1 + marks2 + marks3 + marks4 + marks5;
        perc = (total / 500.0) * 100;
        printf("\nStudent Details:\n"); 
        printf("Roll Number: %d\n", rollno);
        printf("Name: %s\n", name);
        printf("Age: %d\n", age);
        printf("Marks: %d %d %d %d %d\n", marks1, marks2, marks3, marks4, marks5);
        printf("Total Marks: %d\n", total);
        printf("Percentage: %.2f%%\n", perc);
        if (perc >= 90) {
            grade = 'A';
        } else if (perc >= 80) {
            grade = 'B';
        } else if (perc >= 70) {
            grade = 'C';
        } else if (perc >= 60) {
            grade = 'D';
        } else {
            grade = 'F';
        }
        printf("Grade: %c\n", grade);
    }

    return 0;
}
