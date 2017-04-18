### main.cpp
```c++
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

#include "KangGL.h"
#include "vec3d.h"
#include "sphere.h"

double rand(double minV, double maxV) {
	double interval = maxV - minV;
	return minV + interval * ((rand() % 10001) / 10000.0);
}

#define NSPHERES 200

class CMyWindow : public CKangGL {
public:
	sphere *sphere[NSPHERES];

	CMyWindow() : CKangGL() {
		for(int i=0;i<NSPHERES;i++) sphere[i] = addSphere();
		addPlane(50, 50, 5);
		setCamera(200,200,200, 0, 0, 0, 0, 1, 0);		
	}
	~CMyWindow() {
		removeSpheres();
	};

	virtual void init(void) {
		for (int i = 0; i < NSPHERES; i++) {
			sphere[i]->setLocation(vec3d(rand(-100,100), 0, rand(-100,100)));
			sphere[i]->setVelocity(vec3d(0,0,0));
			sphere[i]->setAcc(vec3d(0, 0, 0));
			sphere[i]->setRadius(rand(0.5, 3.0));
		}
	};

	virtual void clean(void) {

	}

	virtual void doSimulation(double dt, double currentTime) { // time in seconds

		float G = 100.0;
		for (int i = 0; i < NSPHERES; i++) {
			for (int j = i+1; j < NSPHERES; j++) {
				vec3d xi = sphere[i]->getLocation();
				vec3d xj = sphere[j]->getLocation();
				vec3d xij = xj - xi;
				float mi = sphere[i]->mass;
				float mj = sphere[j]->mass;
				float M = mi+mj;
				float len = xij.len();
				float ri = sphere[i]->getRadius();
				float rj = sphere[j]->getRadius();
				float R = ri + rj;
				xij.normalize();			
				// collision.....
				if (len < R) {
					len = R;
					float d = R - len;  // penetration
					sphere[i]->move(-(mj*d/M)*xij);
					sphere[j]->move( (mi*d/M)*xij);
					// is sphere i trying to approach?
					vec3d vi = sphere[i]->getVelocity();
					vec3d vj = sphere[j]->getVelocity();
					vec3d v_rel = vi - vj;
					float approaching = dot(v_rel, xij);
					if (approaching > 0) {
						vec3d appVel = approaching*xij;
						sphere[i]->setVelocity(vi - appVel);
						sphere[j]->setVelocity(vj + appVel);
					}
				}
				
				vec3d f = (G*mi*mj/(len*len))*xij;
				sphere[i]->addAcc(f/mi);
				sphere[j]->addAcc(f/(-mj));			
			}
		}

		// simulate
		for (int i = 0; i < NSPHERES; i++) {
			sphere[i]->simulate(dt);
			sphere[i]->initAcc();
		}

	}	
};



int main(int argc, char **argv) {

	CMyWindow* mywin = new CMyWindow();
	GLSetupWith(mywin, &argc, argv, "my simple window");
}
```


### sphere.h

```c++
#ifndef SPHERE_YMKANG
#define SPHERE_YMKANG

#include "./GLUT/freeglut.h"
#include "vec3d.h"

class sphere {
public:
	float radius;
	float mass;
	vec3d loc;
	vec3d vel;
	vec3d acc;
	vec3d pVel;
	vec3d pAcc;


	sphere() : mass(1), radius(1), 
		loc(vec3d(0,0,0)), vel(vec3d(0,0,0)), acc(vec3d(0,0,0)) {}
	sphere(const vec3d& _center, float _radius) : 
		loc(_center), radius(_radius), mass(_radius*_radius*_radius), 
		vel(vec3d(0, 0, 0)), acc(vec3d(0, 0, 0)) {}

	void setRadius(float _radius);
	float getRadius(void);

	void setLocation(const vec3d& vec);
	vec3d getLocation(void);
	void setVelocity(const vec3d& vec);
	vec3d getVelocity(void);
	void setAcc(const vec3d& vec);
	vec3d getAcc(void);
	void addAcc(const vec3d& vec);
	vec3d initAcc(void);

	// simulation
	void simulate(float dt);

	void visualize(void);
};
#endif

```

### spehre.cpp

```c++
#include "sphere.h"

void sphere::setRadius(float _radius) {
	radius = _radius;
	mass = radius * radius * radius;
}

float sphere::getRadius(void) {
	return radius;
}

void sphere::setLocation(const vec3d& vec) {
	loc = vec;
}

vec3d sphere::getLocation(void) {
	return loc;
}

void sphere::setVelocity(const vec3d& vec) {
	vel = vec;
}

vec3d sphere::getVelocity(void) {
	return vel;
}

void sphere::setAcc(const vec3d& vec) {
	acc = vec;
}
vec3d sphere::getAcc(void) {
	return acc;
}

void sphere::addAcc(const vec3d& vec) {
	acc = acc + vec;
}

vec3d sphere::initAcc(void) {
	acc.set(0, 0, 0);
}

// simulation
void sphere::simulate(float dt) {
	vel = vel + acc*dt;
	loc = loc + vel*dt;
}

void sphere::visualize(void) {
	glPushMatrix();
	glTranslatef(loc.x, loc.y, loc.z);
	glutWireSphere(radius, 20, 20);
	glPopMatrix();
}
```