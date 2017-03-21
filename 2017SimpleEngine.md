### KangGL.h ###
``` c++
#ifndef _TONGMYONG_YMKANG_SIMPLE_GL_2017_
#define _TONGMYONG_YMKANG_SIMPLE_GL_2017_


#include "./GLUT/freeglut.h"
#include <math.h>
#ifdef WIN32   // Windows system specific
#include <windows.h>
#else          // Unix based system specific
#include <sys/time.h>
#endif

#ifdef WIN32
typedef LARGE_INTEGER _timeCountType;
#else
typedef timeval _timeCountType;
#endif

#pragma comment(lib, "freeglut.lib")


class CPoint {
	double x;
	double y;
	double z;
public:
	void setLocation(float x, float y, float z) { this->x = x; this->y = y; this->z = z; }
	void visualize(void) {
		glPointSize(5);
		glColor3f(0, 0, 0);
		glBegin(GL_POINTS);
		glVertex3f(x, y, z);
		glEnd();
	}
};

class CPlane {
	double w;
	double h;
	double interval;
public:
	void setPlane(double w, double h, double interval) {
		this->w = w;
		this->h = h;
		this->interval = interval;
	}

	void visualize(void) {
		double currentLoc = 0.0;

		
		glColor3f(0.5, 0.5, 0.5);
		glBegin(GL_QUADS);
		glVertex3f(-w, 0, h);
		glVertex3f( w, 0, h);
		glVertex3f( w, 0,-h);
		glVertex3f(-w, 0,-h);
		glEnd();
		
		glDisable(GL_DEPTH_TEST);
		glColor3f(1.0, 0.0, 0.0);
		glBegin(GL_LINES);
		while (currentLoc < w) {
			glVertex3f( currentLoc, 0.0, -h);
			glVertex3f( currentLoc, 0.0, h);
			glVertex3f(-currentLoc, 0.0, -h);
			glVertex3f(-currentLoc, 0.0, h);
			currentLoc += interval;
		}
		currentLoc = 0.0;
		while (currentLoc < h) {
			glVertex3f( w, 0.0, currentLoc);
			glVertex3f(-w, 0.0, currentLoc);
			glVertex3f( w, 0.0, -currentLoc);
			glVertex3f(-w, 0.0, -currentLoc);
			currentLoc += interval;
		}
		glEnd();
		glEnable(GL_DEPTH_TEST);
	}
};



////////////////////////////////
//
// Simple GL Interface
//
// Young-Min Kang
// Tongmyong University

class CKangGL {
	bool bStarted;
	bool bPaused;

	CPoint *pointList[256];
	int nPoints;

	CPlane *plane;


#ifdef WIN32
	_timeCountType frequency; // ticks per seconds (required only on Windows)
#endif
	_timeCountType startCount;

	_timeCountType endCount;
	_timeCountType checkCount;
	_timeCountType tempCount;
	_timeCountType pauseStart;
	_timeCountType pauseEnd;

public:
	
	double mEx, mEy, mEz; // eye
	double mTx, mTy, mTz; // camera target
	double mUx, mUy, mUz; // camera up vector

	// Constructor and destructor
	CKangGL();
	virtual ~CKangGL();

	// initialization
	virtual void init(void) = 0;
	// clean
	virtual void clean(void) = 0;


	// idle function
	void idle(void);

	// display function
	void display(void);

	virtual void actions(double dt, double currentTime);

	
	virtual void doSimulation(double dt, double currentTime) = 0;

	// Control Event Handlers
	void start();
	void stop();
	void pause();
	void resume();


	CPoint *addPoint(void);
	void removePoints(void);
	void addPlane(double w, float h, float interval);
	void setCamera(float x, float y, float z, float tx, float ty, float tz, float ux, float uy, float uz);

private:


	// timer
	void	initTime(void);
	void    getCurrentTime(_timeCountType* timeData);
	double  diffTimeInMicroSec(_timeCountType  timePre, _timeCountType timeNext);
	void    addMicroSeconds(_timeCountType* orgTime, double timeToBeAddedInMicroSec);
	bool	bRunning(void) { return bStarted; }
	void	checkTime(double &dt, double &eT);
};




void GLSetupWith(CKangGL *window, int *pargc, char **argv, const char *title);

#endif
```

### KangGL.cpp ###
``` c++
#include "KangGL.h"
#include <stdlib.h>
#include <stdio.h>



// Constructor
CKangGL::CKangGL() : bStarted(false), bPaused(false), plane(NULL) {  
	nPoints = 0;
	mEx = 1;
	mEy = 1;
	mEz = 1;
	mTx = 0;
	mTy = 0;
	mTz = 0;
	mUx = 0;
	mUy = 1;
	mUz = 0;

	this->initTime();
}


CKangGL::~CKangGL() { }

CPoint *CKangGL::addPoint(void) {
	CPoint *p = new CPoint;
	pointList[nPoints++] = p;
	return p;
}

void CKangGL::removePoints(void) {
	for (int i = 0; i < nPoints; i++) {
		delete pointList[i];
	}
	nPoints = 0;
}
void CKangGL::addPlane(double w, float h, float interval) {
	if (plane) delete plane;
	plane = new CPlane();
	plane->setPlane(w, h, interval);
}

void CKangGL::idle(void) {
	double dt, et;
	checkTime(dt, et); // in microseconds

	actions(dt/1000000.0, et/1000000.0); // in seconds

}

void CKangGL:: display(void) {
	if (plane) plane->visualize();
	for (int i = 0; i < nPoints; i++) {
		pointList[i]->visualize();
	}



}

void CKangGL::actions(double dt, double currentTime) {
	if (bStarted && !bPaused) {
		doSimulation(dt, currentTime);
	}
}



// Control Event Handlers

void CKangGL::start() {
	if (bStarted) return;

	bStarted = true; bPaused = false;
	this->init();
	
	
}

void CKangGL::stop() {
	if (!bStarted) return;

	bStarted = false; bPaused = false;
	this->clean();
}

void CKangGL::pause() {	
	bPaused = true;
}

void CKangGL::resume() {
	bPaused = false;
}


//////////////////////////////////// timer
void CKangGL::initTime(void) {
#ifdef WIN32
	QueryPerformanceFrequency(&frequency);
	startCount.QuadPart = 0;
	checkCount.QuadPart = 0;
	endCount.QuadPart = 0;
#else
	startCount.tv_sec = startCount.tv_usec = 0;
	checkCount.tv_sec = checkCount.tv_usec = 0;
	endCount.tv_sec = endCount.tv_usec = 0;
#endif
}

void CKangGL::getCurrentTime(_timeCountType* timeData) {
#ifdef WIN32
	QueryPerformanceCounter(timeData);
#else
	gettimeofday(timeData, NULL);
#endif
}

double CKangGL::diffTimeInMicroSec(_timeCountType  timePre, _timeCountType timeNext) {
#ifdef WIN32
	double startTimeInMicroSec = timePre.QuadPart * (1000000.0 / frequency.QuadPart);
	double endTimeInMicroSec = timeNext.QuadPart * (1000000.0 / frequency.QuadPart);
	return endTimeInMicroSec - startTimeInMicroSec;
#else
	double startTimeInMicroSec = (timePre.tv_sec * 1000000.0) + timePre.tv_usec;
	double endTimeInMicroSec = (timeNext.tv_sec * 1000000.0) + timeNext.tv_usec;
	return endTimeInMicroSec - startTimeInMicroSec;
#endif
}

void CKangGL::addMicroSeconds(_timeCountType* orgTime, double timeToBeAddedInMicroSec){
	long addSec = (long)timeToBeAddedInMicroSec / 1000000;
	long addMicro = (long)timeToBeAddedInMicroSec - addSec * 1000000;
#ifdef WIN32
	orgTime->QuadPart += timeToBeAddedInMicroSec * frequency.QuadPart / 1000000;
#else
	orgTime->tv_sec += addSec;
	orgTime->tv_usec += addMicro;
#endif
}

void CKangGL::checkTime(double &dt, double &et) {
	// dt
	if (!bStarted || bPaused) dt = 0.0;
	else {
		tempCount = checkCount;
		getCurrentTime(&checkCount);
		dt = diffTimeInMicroSec(tempCount, checkCount);
	}

	// et
	if (!bStarted) {		
		getCurrentTime(&endCount);
		startCount = endCount;		
	}
	else {
		getCurrentTime(&endCount);
	}
	et = diffTimeInMicroSec(startCount, endCount);
	printf("et = %f\n", et);
}



void CKangGL::setCamera(float x, float y, float z, float tx, float ty, float tz, float ux, float uy, float uz) {
	mEx = x;
	mEy = y;
	mEz = z;
	mTx = tx;
	mTy = ty;
	mTz = tz;
	mUx = ux;
	mUy = uy;
	mUz = uz;
}


CKangGL *win = NULL;

void idle() {
	win->idle();
	glutPostRedisplay();
}

void display() {
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
	glMatrixMode(GL_MODELVIEW);
	glLoadIdentity();
	gluLookAt(win->mEx, win->mEy, win->mEz, win->mTx, win->mTy, win->mTz, win->mUx, win->mUy, win->mUz);

	win->display();
	glutSwapBuffers();	
}

void reshapeFunction(int w, int h) {
	if (h == 0) h = 1;
	float ratio = 1.0* w / h;
	glMatrixMode(GL_PROJECTION);
	glLoadIdentity();
	glViewport(0, 0, w, h);
	gluPerspective(60, ratio, 0.1, 1000);
	glMatrixMode(GL_MODELVIEW);
	glutSwapBuffers();
}

void keyboard(unsigned char c, int x, int y) {
	switch (c) {
	case 's': win->start(); break;
	case ' ': win->stop(); break;
	case 'p': win->pause(); break;
	case 'r': win->resume(); break;
	}
}

void GLinit(void) {
	glEnable(GL_DEPTH_TEST);
}
void GLSetupWith(CKangGL *window, int *pArgc, char **argv, const char *title) {
	win = window;
	glutInit(pArgc, argv);
	glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGBA | GLUT_DEPTH);
	glutInitWindowPosition(100, 100);
	glutInitWindowSize(500, 500);
	glutCreateWindow(title);
	GLinit();
	win->init();
	glutIdleFunc(idle);
	glutDisplayFunc(display);
	glutKeyboardFunc(keyboard);
	glutReshapeFunc(reshapeFunction);
	glClearColor(1, 1, 1, 1);
	glutMainLoop();
}
```

### main.cpp ###
``` c++
#include "./GLUT/freeglut.h"
#include <math.h>
#include <stdio.h>
#pragma comment(lib, "freeglut.lib")

#include "KangGL.h"

class CMyWindow : public CKangGL {
public:
	CMyWindow() : CKangGL() {
		point = addPoint();
		addPlane(5, 5, 0.2);
		setCamera(5, 5, 5, 0, 0, 0, 0, 1, 0);
	}
	~CMyWindow() {
		removePoints();
	};

	CPoint *point;

	virtual void init(void) {
		
	};

	virtual void clean(void) {
		
	}
	
	virtual void doSimulation(double dt, double currentTime) { // time in seconds
		
		point->setLocation(cos(currentTime*6.28), 3, sin(currentTime*6.28));
		printf("currentTime = %lf", currentTime);
	}
};



int main(int argc, char **argv) {

	CMyWindow* mywin = new CMyWindow();
	GLSetupWith(mywin, &argc, argv, "my simple window");
}
```

