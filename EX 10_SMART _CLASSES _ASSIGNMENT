

#include <stdio.h>

// Function 1: Classroom Information
void classroom()
{
    printf("\n--- CLASSROOM INFORMATION ---\n");
    printf("Block       : A Block\n");
    printf("Classroom   : Room 101\n");
    printf("Department  : Computer Science\n");
    printf("Floor       : First Floor\n");
}

// Function 2: Library Information
void library()
{
    printf("\n--- LIBRARY INFORMATION ---\n");
    printf("Opening Time : 9:00 AM\n");
    printf("Closing Time : 4:00 PM\n");
    printf("Available    : Books, Journals, Computers\n");
}

// Function 3: College Facilities
void facilities()
{
    printf("\n--- COLLEGE FACILITIES ---\n");
    printf("1. Computer Laboratory\n");
    printf("2. Science Laboratory\n");
    printf("3. Canteen\n");
    printf("4. Playground\n");
    printf("5. Wi-Fi Facility\n");
}

// Function 4: Campus Events
void events()
{
    printf("\n--- UPCOMING CAMPUS EVENTS ---\n");
    printf("1. Technical Symposium\n");
    printf("2. Coding Competition\n");
    printf("3. Cultural Festival\n");
}

// Function 5: Student Help
void studentHelp()
{
    printf("\n--- STUDENT HELP DESK ---\n");
    printf("1. Contact Class Tutor\n");
    printf("2. Contact Department Office\n");
    printf("3. Contact Library Staff\n");
    printf("Ask your college office for actual contact details.\n");
}

// Main Function
int main()
{
    int choice;

    printf("====================================\n");
    printf("       SMART CAMPUS ASSISTANT       \n");
    printf("====================================\n");
    printf("Welcome to Your Digital Campus Helper!\n");

    while(1)
    {
        printf("\n========== MAIN MENU ==========\n");
        printf("1. Classroom Information\n");
        printf("2. Library Timings\n");
        printf("3. College Facilities\n");
        printf("4. Campus Events\n");
        printf("5. Student Help Desk\n");
        printf("6. Exit\n");

        printf("\nEnter your choice (1-6): ");
        if(scanf("%d", &choice) != 1)
        {
            printf("\nInvalid input! Please enter a number.\n");
            break;
        }

        switch(choice)
        {
            case 1:
                classroom();
                break;

            case 2:
                library();
                break;

            case 3:
                facilities();
                break;

            case 4:
                events();
                break;

            case 5:
                studentHelp();
                break;

            case 6:
                printf("\nThank you for using Smart Campus Assistant!\n");
                printf("Have a great day!\n");
                return 0;

            default:
                printf("\nInvalid choice! Please select 1 to 6.\n");
        }
    }

    return 0;
}
