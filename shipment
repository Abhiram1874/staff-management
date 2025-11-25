#include <stdio.h>
#include <string.h>

struct Shipment {
    int trackingID;
    char sender[50];
    char receiver[50];
    char status[50];
};

// Function declarations
void addShipment(struct Shipment s[], int *count);
void trackShipment(struct Shipment s[], int count);

int main() {
    struct Shipment s[50];
    int count = 0, choice;

    while (1) {
        printf("\n--- Shipment Tracking System ---\n");
        printf("1. Add Shipment\n");
        printf("2. Track Shipment\n");
        printf("3. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addShipment(s, &count);
                break;

            case 2:
                trackShipment(s, count);
                break;

            case 3:
                printf("Exiting...\n");
                return 0;

            default:
                printf("Invalid choice!\n");
        }
    }
    return 0;
}

// Function to add a shipment
void addShipment(struct Shipment s[], int *count) {
    printf("Enter Tracking ID: ");
    scanf("%d", &s[*count].trackingID);

    printf("Enter Sender Name: ");
    scanf("%s", s[*count].sender);

    printf("Enter Receiver Name: ");
    scanf("%s", s[*count].receiver);

    printf("Enter Status (In-Transit/Delivered/Pending): ");
    scanf("%s", s[*count].status);

    (*count)++;

    printf("Shipment Added Successfully!\n");
}

// Function to track a shipment by ID
void trackShipment(struct Shipment s[], int count) {
    int id, found = 0;

    printf("Enter Tracking ID to search: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (s[i].trackingID == id) {
            printf("\n--- Shipment Details ---\n");
            printf("Tracking ID : %d\n", s[i].trackingID);
            printf("Sender      : %s\n", s[i].sender);
            printf("Receiver    : %s\n", s[i].receiver);
            printf("Status      : %s\n", s[i].status);
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("Shipment Not Found!\n");
    }
}
