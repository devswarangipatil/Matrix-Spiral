# Matrix-Spiral

You are given a 2D matrix with 
m
m rows and 
n
n columns. Your task is to print all the elements of the matrix in spiral order.

Spiral order means starting from the top-left corner of the matrix, you first traverse the top row from left to right, then move down along the last column, then traverse the bottom row from right to left, and finally move up along the first column. After completing one outer layer, you continue the same process for the inner remaining matrix until all elements are visited.

In simpler terms, you move around the matrix layer by layer in a spiral pattern.

#include <stdio.h>

int main() {
    int m, n;
    scanf("%d %d", &m, &n);

    int matrix[10][10];

    for(int i = 0; i < m; i++) {
        for(int j = 0; j < n; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    int top = 0, bottom = m - 1;
    int left = 0, right = n - 1;

    while(top <= bottom && left <= right) {

        // top row
        for(int i = left; i <= right; i++)
            printf("%d ", matrix[top][i]);
        top++;

        // right column
        for(int i = top; i <= bottom; i++)
            printf("%d ", matrix[i][right]);
        right--;

        // bottom row
        if(top <= bottom) {
            for(int i = right; i >= left; i--)
                printf("%d ", matrix[bottom][i]);
            bottom--;
        }

        // left column
        if(left <= right) {
            for(int i = bottom; i >= top; i--)
                printf("%d ", matrix[i][left]);
            left++;
        }
    }

    return 0;
}
