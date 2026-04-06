# 25331a05d8-1Darray
#include <stdio.h>

int main() {
    int n, i, sum = 0;
    printf("25331a05d8\n");

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int arr[n];  // Declare array

    printf("Enter %d elements:\n", n);
    for(i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    // Calculate sum
    for(i = 0; i < n; i++) {
        sum += arr[i];
    }

    printf("Sum of elements = %d\n", sum);

    return 0;
}
