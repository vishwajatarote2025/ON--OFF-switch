# ON--OFF-switch

#include <stdio.h>

int main() {
    int freq,switchstate;
    printf("Enter sound Frequency: ");
    scanf("%d",&freq);
    
    if (freq>1000)
    {
        printf("Turn ON the switch");
    }
    else{
        printf("Turn OFF the switch");
    }
    return 0;
}
