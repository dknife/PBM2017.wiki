``` c++
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

#include "KangGL.h"
#include "vec3d.h"




class CMyWindow : public CKangGL {
public:


	CMyWindow() : CKangGL() {
		//CCloth* myCloth = new CCloth(100, 100, 10, 10, 1, 1.5);
		CConfetti* myCloth = new CConfetti(101, 101, 10, 10, 1, 1.5);
		addCloth(myCloth);
		addPlane(100, 100, 5);
		setCamera(5, 2, 15, 5, 0, 5, 0, 1, 0);
	}
	~CMyWindow() {

	};

	virtual void init(void) {

	};

	virtual void clean(void) {

	}

	virtual void doSimulation(double dt, double currentTime) { // time in seconds
		if (dt > 0.01) dt = 0.01;

		int iter = 10;

		dt = dt / iter;
		for (int i = 0; i<iter; i++) cloth->simulate(dt);
	}


};



int main(int argc, char **argv) {

	CMyWindow* mywin = new CMyWindow();
	GLSetupWith(mywin, &argc, argv, "Cloth Simulation");
}
```