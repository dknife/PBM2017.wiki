``` c++

#include "cloth.h"
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

CCloth::CCloth(int nRow, int nCol, float width, float height,  float _mass):
	w(nCol), h(nRow)
{
	int nPart = w * h;
	loc = new vec3d[nPart];
	vel = new vec3d[nPart];
	force = new vec3d[nPart];
	mass = new float[nPart];

	float xStep = width / (w-1);
	float yStep = height / (h - 1);
	for (int i = 0; i < w*h; i++) {
		float x = (i % w)*xStep;
		float y = (i / w)*yStep;
		loc[i].set(x, y, 0);
		vel[i].set(0, 0, 0);
		force[i].set(0, 0, 0);

		mass[i] = _mass / (w*h);
	}

	// springs....
	spring = new CSpring[(w - 1)*h + (h - 1)*w + (w - 1)*(h - 1) * 2];

	// horizontal springs
	for (int i = 0; i < (w - 1)*h; i++) {
		// which row
		int col = i % (w - 1);
		int row = i / (w - 1);
		spring[i].i = row*w + col;
		spring[i].j = spring[i].i + 1;
	}
	// vertical springs
	for (int i = 0; i < (h-1)*w; i++) {
		// which row
		int col = i % w ;
		int row = i / w ;
		spring[i + (w - 1)*h].i = row*w + col;
		spring[i + (w - 1)*h].j = (row + 1)*w + col;
	}
	
	// diagonal springs
	for (int i = 0; i < (w - 1)*(h - 1) ; i++) {
		// which row
		int col = i % (w - 1);
		int row = i / (w - 1);
		spring[i * 2 + (w - 1)*h + (h - 1)*w].i = row*w + col;
		spring[i * 2 + (w - 1)*h + (h - 1)*w].j = (row+1)*w + col+1;
		spring[i * 2 + (w - 1)*h + (h - 1)*w + 1].i = (row + 1)*w + col;
		spring[i * 2 + (w - 1)*h + (h - 1)*w + 1].j = row*w + col+1;
	}

}

void CCloth::simulate(float dt) {

	// set force
	for (int i = 0; i < w*h; i++) {
		force[i].set(0, 0, 0);
		force[i] = mass[i] * vec3d(0, -10, 0);
	}

	// integrate
	for (int i = 0; i < w*h; i++) {
		vel[i] = vel[i] + (force[i]/mass[i]) * dt;		
		loc[i] = loc[i] + vel[i] * dt;
	}


}

void CCloth::visualize() {
	glColor3f(1, 0, 0);
	glPointSize(3);
	glBegin(GL_POINTS);
	for (int i = 0; i < w*h; i++) {
		glVertex3f(loc[i].x, loc[i].y, loc[i].z);
	}
	glEnd();
	glPointSize(0);

	glBegin(GL_LINES);
	for (int i = 0; i < (w - 1)*h + (h - 1)*w + (w - 1)*(h - 1) * 2; i++) {
		int idx1 = spring[i].i;
		int idx2 = spring[i].j;
		glVertex3f(loc[idx1].x, loc[idx1].y, loc[idx1].z);
		glVertex3f(loc[idx2].x, loc[idx2].y, loc[idx2].z);
	}
	glEnd();
	glColor3f(0, 0, 1);

}


```

