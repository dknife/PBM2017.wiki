``` c++

#include "cloth.h"
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

CCloth::CCloth() {

}

void CCloth::visualize() {
	glutWireSphere(10.1, 10, 10);
}


```

