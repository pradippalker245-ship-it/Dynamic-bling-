# Dynamic-bling-
My c++ language daily practice 
#include "stm32f4xx.h"

int main(void)
{
    RCC->AHB1ENR |= (1U << 0);  // Enable GPIOA clock

    GPIOA->MODER &= ~(3U << 10);
    GPIOA->MODER |=  (1U << 10); // PA5 Output

    while(1)
    {
        GPIOA->ODR ^= (1U << 5); // Toggle LED

        for(volatile int i = 0; i < 1000000; i++);
    }
}
