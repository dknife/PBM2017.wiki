``` c++

#include "cloth.h"
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

CCloth::CCloth(int nRow, int nCol, float width, float height, float _mass, float _k) :
	w(nCol), h(nRow)
{
	nPart = w * h;
	loc = new vec3d[nPart];
	vel = new vec3d[nPart];
	force = new vec3d[nPart];
	mass = new float[nPart];

	float xStep = width / (w - 1);
	float yStep = height / (h - 1);
	for (int i = 0; i < nPart; i++) {
		float x = (i % w)*xStep;
		float y = (i / w)*yStep;
		loc[i].set(x, 50, y);
		vel[i].set(0, 0, 0);
		force[i].set(0, 0, 0);

		mass[i] = _mass / nPart;
	}

	// springs....
	nHSpring = (w - 1)*h;
	nVSpring = (h - 1)*w;
	nDSpring = (w - 1)*(h - 1) * 2;
	nSpring = nHSpring + nVSpring + nDSpring;

	spring = new CSpring[nSpring];

	// horizontal springs
	for (int i = 0; i < nHSpring; i++) {
		// which row
		int col = i % (w - 1);
		int row = i / (w - 1);
		spring[i].i = row*w + col;
		spring[i].j = spring[i].i + 1;
		spring[i].l0 = xStep;
		spring[i].k = _k / xStep;
	}
	// vertical springs
	for (int i = 0; i < nVSpring; i++) {
		// which row
		int col = i % w;
		int row = i / w;
		int idx = i + nHSpring;
		spring[idx].i = row*w + col;
		spring[idx].j = (row + 1)*w + col;
		spring[idx].l0 = yStep;
		spring[idx].k = _k / yStep;
	}

	// diagonal springs
	float l0 = sqrt(xStep*xStep + yStep*yStep);
	for (int i = 0; i < nDSpring / 2; i++) {
		// which row
		int col = i % (w - 1);
		int row = i / (w - 1);
		int idx = i * 2 + nHSpring + nVSpring;
		spring[idx].i = row*w + col;
		spring[idx].j = (row + 1)*w + col + 1;
		spring[idx + 1].i = (row + 1)*w + col;
		spring[idx + 1].j = row*w + col + 1;
		spring[idx].l0 = l0;
		spring[idx].k = _k / l0;
		spring[idx + 1].l0 = l0;
		spring[idx + 1].k = _k / l0;
	}

}

void CCloth::simulate(float dt) {

	// init force and set gravity
	for (int i = 0; i < nPart; i++) {
		force[i].set(0, 0, 0);
		// gravity
		force[i] = mass[i] * vec3d(0, -10.0, 0);
	}

	// spring force
	for (int i = 0; i < nSpring; i++) {
		int p1 = spring[i].i;
		int p2 = spring[i].j;
		// f1 = k * d * (p2-p1)/|p2-p1|
		// f1 = spring constant * stretched length * direction
		vec3d dir = loc[p2] - loc[p1]; 
		float d = dir.len() - spring[i].l0;

		vec3d f1 = spring[i].k * d * dir.getNormalized();
		force[p1] = force[p1] + f1;
		force[p2] = force[p2] - f1;
	}

	// damping for each spring
	float dampingCoeff = 0.01;
	for (int i = 0; i < nSpring; i++) {
		int p1 = spring[i].i;
		int p2 = spring[i].j;
		vec3d v1 = vel[p1];
		vec3d v2 = vel[p2];
		vec3d vRel = v1 - v2;
		vec3d dir = loc[p2] - loc[p1];
		dir.normalize();
		
		vec3d F_damp = - dampingCoeff * dot(vRel, dir)*dir;
		force[p1] = force[p1] + F_damp;
		force[p2] = force[p2] - F_damp;
	}

	force[0].set(0, 0, 0);
	force[w*h-1].set(0, 0, 0);

	// integration 
	for (int i = 0; i < nPart; i++) {
		vel[i] = vel[i] + (force[i] / mass[i])*dt;
		loc[i] = loc[i] + vel[i] * dt;
	}
}

void CCloth::visualize() {
	glColor3f(1, 0, 0);
	glPointSize(3);
	glBegin(GL_POINTS);
	for (int i = 0; i < nPart; i++) {
		glVertex3f(loc[i].x, loc[i].y, loc[i].z);
	}
	glEnd();
	glPointSize(0);

	glBegin(GL_LINES);
	for (int i = 0; i < nSpring; i++) {
		int idx1 = spring[i].i;
		int idx2 = spring[i].j;
		glVertex3f(loc[idx1].x, loc[idx1].y, loc[idx1].z);
		glVertex3f(loc[idx2].x, loc[idx2].y, loc[idx2].z);
	}
	glEnd();
	glColor3f(0, 0, 1);

}



```

