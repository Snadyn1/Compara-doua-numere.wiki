#include <stdio.h>

// exemplificarea utilizarii instructiunii switch

int main()
{
	int zi;
	printf("zi: ");
	scanf("%d", &zi);
	switch (zi)
	{
		case 1:
			printf("luni");
			break;
		case 2:
			printf("marti");
			break;
		case 3:
			printf("miercuri");
			break;
		case 4:
			printf("joi");
			break;
		case 5:
			printf("vineri");
			break;
		case 6:
			printf("simbata");
			break;
		case 7:
			printf("duminica");
			break;
		default:
			printf("zi invalida.");
	}
	printf("\n");
	return 0;
}
