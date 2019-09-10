# //
//  main.cpp
//  Calculator
//
//  Created by Parikshit Thapa on 9/10/19.
//  Copyright © 2019 Parikshit Thapa. All rights reserved.
//
#include "stdio.h"
int main (void)
{
    int x, y, sum, sub, mul, div;
    printf ("Please enter any two numners to add:\n");
        scanf("%d %d", &x, &y);
    sum = x+y;
        printf ("Addition result = %d\n", sum);
        getchar();
    printf ("Please enter any two numbers to subtract:\n");
        scanf("%d %d", &x, &y);
    sub = x-y;
        printf ("Subtraction result  = %d", sub);
        getchar();
        getchar();
    printf ("Please enter any two numbers that you want to find the product of:\n");
        scanf("%d %d", &x, &y);
    mul = x*y;
        printf ("multiplication result  = %d", mul);
        getchar();
    
    printf ("Please enter any two numbers that you want to divide:\n");
        scanf("%d %d", &x, &y);
    div = x/y;
    printf ("Divide result  = %d", div);
    getchar();
    
    
    return 0;
}
