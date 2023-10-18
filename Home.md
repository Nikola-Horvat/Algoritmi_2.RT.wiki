using namespace std;
#include <iostream>

bool prosti(int a) {
	for (int i = 2; i < a; i++) {
		if (a % i == 0) {
			return 0;//false
		}
	}
	return 1;//true
}

void ispisProstih(int a, int b) {
	for (a; a < b; a++) {
		if (prosti(a)) {
			cout << a << endl;
		}
	}
}

int main()
{
ispisProstih(3, 17);
}
