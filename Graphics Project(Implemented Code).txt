#include <windows.h>
#include <GL/glut.h>
#include <cmath>
#include <stdio.h>

float boatX = -1.2f;
float cloudX = 0.0f; // Cloud Moves
float birdX = -1.0f;
float sellerX = -1.25f;
float pathWalkerX = -1.5f; // Walking start position
bool isShopOpen = false;
bool isClothShopOpen = false; // Starts closed by default
bool isWalking = true;  // People are walking by default
bool isFireRunning = false;
bool showHelpMenu = false;
float currentSunX = 0.0f;  // Starting Sun X for Display 1
float currentSunY = 0.75f; // Starting Sun Y for Display 1

//FIREFLY
bool showFireflies = false;
float fireflyX[50];           // Horizontal positions
float fireflyY[50];           // Vertical positions
float fireflyAlpha[50];       // Brightness (0.0 to 1.0)
float fireflySize[50];        // Glow size


// Display Track
int displayState = 0;

void initGL()
{
    glClearColor(0.8f, 0.9f, 1.0f, 1.0f); // Sky color
    glEnable(GL_BLEND);
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);

}


void drawCircle(float x, float y, float radius)
{
    glBegin(GL_TRIANGLE_FAN);
    for (int i = 0; i <= 100; i++) {
        float angle = 2.0f * 3.1415926f * i / 100;
        glVertex2f(x + radius * cosf(angle), y + radius * sinf(angle));
    }
    glEnd();
}

void drawBigHouse1(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.85f, 0.7f, 0.6f); glRectf(0, 0, 0.5f, 0.35f);
    glColor3f(0.2f, 0.4f, 0.5f); glRectf(0.3f, 0.15f, 0.42f, 0.25f);
    glColor3f(0.25f, 0.1f, 0.05f); glRectf(0.08f, 0, 0.2f, 0.22f);
    glColor3f(0.3f, 0.3f, 0.3f);
    glBegin(GL_TRIANGLES);
        glVertex2f(-0.08f, 0.35f); glVertex2f(0.58f, 0.35f); glVertex2f(0.25f, 0.55f);
    glEnd();
    glPopMatrix();
}

void drawBigHouse2(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.9f, 0.8f, 0.5f); glRectf(0, 0, 0.45f, 0.3f);
    glColor3f(0.1f, 0.1f, 0.1f); glRectf(0.15f, 0, 0.3f, 0.2f);
    glColor3f(0.8f, 0.6f, 0.1f);
    glBegin(GL_POLYGON);
    glVertex2f(-0.05f, 0.3f); glVertex2f(0.5f, 0.3f); glVertex2f(0.35f, 0.5f); glVertex2f(0.1f, 0.5f);
    glEnd();
    glPopMatrix();
}

void drawMotka(float x, float y)
{
    glColor3f(0.15f, 0.08f, 0.05f);
    glLineWidth(3.0f);
    glBegin(GL_LINES); glVertex2f(x, y); glVertex2f(x, y - 0.07f); glEnd();
    glColor3f(0.55f, 0.27f, 0.1f); drawCircle(x, y - 0.1f, 0.04f);
    glColor3f(0.45f, 0.2f, 0.05f); glRectf(x - 0.025f, y - 0.07f, x + 0.025f, y - 0.055f);
}

void drawTeaShop(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Main Pillars
    glColor3f(0.3f, 0.2f, 0.1f);
    glRectf(0, 0, 0.015f, 0.3f);
    glRectf(0.385f, 0, 0.4f, 0.3f);

    // CLOSED SHUTTER
    glColor3f(0.5f, 0.5f, 0.5f);
    glRectf(0.015f, 0.0f, 0.385f, 0.3f);

    // Shutter Lines
    glColor3f(0.3f, 0.3f, 0.3f);
    glLineWidth(1.0f);
    glBegin(GL_LINES);
    for(float i = 0.02f; i < 0.3f; i += 0.02f)
    {
        glVertex2f(0.015f, i); glVertex2f(0.385f, i);
    }
    glEnd();

    // Lock
    glColor3f(0.1f, 0.1f, 0.1f);
    drawCircle(0.2f, 0.02f, 0.01f);

glColor3f(0.45f, 0.45f, 0.48f);
glBegin(GL_POLYGON);
    glVertex2f(-0.05f, 0.3f);
    glVertex2f(0.45f, 0.3f);
    glVertex2f(0.43f, 0.42f);
    glVertex2f(-0.03f, 0.42f);
glEnd();

    glPopMatrix();
}

// Clouds
void drawCloud(float x, float y, float scale, float r, float g, float b)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Layer 1
    if (r == 1.0f && g == 1.0f && b == 1.0f)
    {
        //Original
        glColor3f(0.92f, 0.95f, 0.98f);
    }
    else
    {
        // SUNSET SHADOW for Display 3
        glColor3f(r * 0.85f, g * 0.5f, b * 0.5f);
    }

    drawCircle(0.02f, -0.02f, 0.11f);
    drawCircle(-0.06f, -0.04f, 0.08f);
    drawCircle(0.1f, -0.04f, 0.08f);

    // Layer 2
    glColor3f(r, g, b);
    drawCircle(0.0f, 0.0f, 0.1f);
    drawCircle(-0.08f, -0.02f, 0.07f);
    drawCircle(0.08f, -0.02f, 0.07f);

    glPopMatrix();
}

void drawPerson(float x, float y, float scale, float r, float g, float b)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // SKIN TONE COLOR
    float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;

    // 1. Head
    glColor3f(skinR, skinG, skinB);
    drawCircle(0.0f, 0.22f, 0.04f);

    // 2. Arms
    glColor3f(r, g, b); // Shirt color
    glLineWidth(4.0f);
    glBegin(GL_LINES);
        // Left Arm
        glVertex2f(-0.04f, 0.16f); glVertex2f(-0.08f, 0.08f);
        // Right Arm
        glVertex2f(0.04f, 0.16f);  glVertex2f(0.08f, 0.08f);
    glEnd();

    // 3. Hands
    glColor3f(skinR, skinG, skinB);
    drawCircle(-0.08f, 0.08f, 0.015f); // Left hand
    drawCircle(0.08f, 0.08f, 0.015f);  // Right hand

    // 4. Body
    glColor3f(r, g, b);
    glBegin(GL_POLYGON);
        glVertex2f(-0.04f, 0.18f);
        glVertex2f(0.04f, 0.18f);
        glVertex2f(0.06f, 0.05f);
        glVertex2f(-0.06f, 0.05f);
    glEnd();

    // 5. Legs
    glColor3f(r * 0.7f, g * 0.7f, b * 0.7f);
    glRectf(-0.05f, -0.05f, 0.05f, 0.05f);

    // 6. Feet
    glColor3f(skinR, skinG, skinB);
    glRectf(-0.06f, -0.07f, -0.02f, -0.05f); // Left foot
    glRectf(0.02f, -0.07f, 0.06f, -0.05f);  // Right foot

    glPopMatrix();
}

void drawTpeaShop(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. BACK PILLARS
    glColor3f(0.55f, 0.35f, 0.2f);
    glRectf(-0.22f, 0.0f, -0.18f, 0.5f);
    glRectf(0.18f, 0.0f, 0.22f, 0.5f);

    // 2. CLOSED SHUTTER
    glColor3f(0.6f, 0.6f, 0.6f);
    glRectf(-0.18f, 0.06f, 0.18f, 0.5f);

    // Shutter Ridges
    glColor3f(0.4f, 0.4f, 0.4f);
    glBegin(GL_LINES);
    for(float i = 0.08f; i < 0.5f; i += 0.03f)
        {
        glVertex2f(-0.18f, i); glVertex2f(0.18f, i);
    }
    glEnd();

    // 3. BASE BLOCKS
    glColor3f(0.55f, 0.35f, 0.2f);
    glRectf(-0.25f, 0.0f, -0.15f, 0.06f);
    glRectf(0.15f, 0.0f, 0.25f, 0.06f);

    // 4. STRIPED ROOF
    float roofY = 0.5f;
    float roofHeight = 0.15f;
    for(int i = 0; i < 6; i++) {
        if(i % 2 == 0) glColor3f(0.15f, 0.35f, 0.7f); else glColor3f(1.0f, 1.0f, 1.0f);
        float startX = -0.25f + (i * 0.083f);
        float endX = startX + 0.083f;
        glBegin(GL_POLYGON);
            glVertex2f(startX, roofY); glVertex2f(endX, roofY);
            glVertex2f(endX + 0.02f, roofY + roofHeight); glVertex2f(startX - 0.02f, roofY + roofHeight);
        glEnd();
    }
    glPopMatrix();
}

void drawPalmTree(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.45f, 0.35f, 0.2f);
    glBegin(GL_QUAD_STRIP);
    for(float i=0; i<=0.4f; i+=0.05f) {
        float offset = sin(i*5)*0.025f;
        glVertex2f(-0.02f + offset, i); glVertex2f(0.02f + offset, i);
    }
    glEnd();
    drawMotka(sin(0.32f*5)*0.025f, 0.32f);
    glColor3f(0.0f, 0.4f, 0.0f);
    for(int i=0; i < 10; i++) {
        float angle = i * 36.0f;
        if (angle >= 65.0f && angle <= 115.0f) continue;
        glPushMatrix(); glTranslatef(sin(0.4f*5)*0.025f, 0.4f, 0); glRotatef(angle, 0, 0, 1);
        glBegin(GL_TRIANGLES); glVertex2f(0, 0); glVertex2f(0.22f, 0.02f); glVertex2f(0.18f, -0.07f); glEnd();
        glPopMatrix();
    }
    glPopMatrix();
}

void drawClimber(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Skin Tone
    float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;

    // 1. Head
    glColor3f(skinR, skinG, skinB);
    drawCircle(0.0f, 0.22f, 0.04f);

    // 2. Body
    glColor3f(0.2f, 0.5f, 0.2f); // Shirt color
    glRectf(-0.02f, 0.08f, 0.02f, 0.18f);

    // 3. Stick Arms (
    glLineWidth(3.0f);
    glBegin(GL_LINE_STRIP);
        glVertex2f(0.02f, 0.16f);   // Shoulder
        glVertex2f(0.08f, 0.16f);   // Elbow
        glVertex2f(0.06f, 0.22f);   // Hand
    glEnd();
    glBegin(GL_LINE_STRIP);
        glVertex2f(-0.02f, 0.16f);  // Shoulder
        glVertex2f(-0.06f, 0.14f);  // Arm
    glEnd();

    // 4. Leg
    glColor3f(0.1f, 0.1f, 0.1f);
    // Right Leg
    glBegin(GL_LINE_STRIP);
        glVertex2f(0.01f, 0.08f);   // Hip
        glVertex2f(0.08f, 0.04f);   // Knee
        glVertex2f(0.04f, 0.0f);    // Foot
    glEnd();
    // Left Leg
    glBegin(GL_LINE_STRIP);
        glVertex2f(-0.01f, 0.08f);  // Hip
        glVertex2f(-0.08f, 0.04f);  // Knee
        glVertex2f(-0.04f, 0.0f);   // Foot
    glEnd();

    glPopMatrix();
}

void drawJuiceSeller(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Skin Tone
    float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;

    // 1. Bamboo Pole
    glColor3f(0.25f, 0.15f, 0.05f);
    glLineWidth(4.0f);
    glBegin(GL_LINES);
        glVertex2f(-0.35f, 0.18f); glVertex2f(0.35f, 0.18f);
    glEnd();

    // 2. Hanging Ropes & Motkas
    glLineWidth(1.0f);
    glColor3f(0.3f, 0.2f, 0.1f);
    glBegin(GL_LINES);
        glVertex2f(-0.28f, 0.18f); glVertex2f(-0.31f, 0.05f);
        glVertex2f(-0.28f, 0.18f); glVertex2f(-0.25f, 0.05f);
        glVertex2f(0.28f, 0.18f); glVertex2f(0.25f, 0.05f);
        glVertex2f(0.28f, 0.18f); glVertex2f(0.31f, 0.05f);
    glEnd();
    drawMotka(-0.28f, 0.12f);
    drawMotka(0.28f, 0.12f);

    // 3. Head
    glColor3f(skinR, skinG, skinB);
    drawCircle(0.0f, 0.26f, 0.055f);

    // 4. Arms
    glLineWidth(3.0f);
    glBegin(GL_LINES);
        // Left arm reaching up to stick
        glVertex2f(-0.03f, 0.18f); glVertex2f(-0.12f, 0.18f);
        // Right arm reaching up to stick
        glVertex2f(0.03f, 0.18f); glVertex2f(0.12f, 0.18f);
    glEnd();

    // Hands
    drawCircle(-0.12f, 0.18f, 0.02f);
    drawCircle(0.12f, 0.18f, 0.02f);

    // 5. Body
    glColor3f(0.4f, 0.6f, 0.8f);
    glRectf(-0.04f, 0.05f, 0.04f, 0.20f);

    // 6. Lungi
    glColor3f(0.2f, 0.3f, 0.5f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.04f, 0.05f);
        glVertex2f(0.04f, 0.05f);
        glVertex2f(0.06f, -0.12f);
        glVertex2f(-0.06f, -0.12f);
    glEnd();

    // 7. FEET
    glColor3f(skinR, skinG, skinB);
    // Left foot
    glRectf(-0.08f, -0.15f, -0.02f, -0.12f);
    // Right foot
    glRectf(0.02f, -0.15f, 0.08f, -0.12f);

    glPopMatrix();
}

void drawPineTree(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.3f, 0.2f, 0.1f); glRectf(-0.01f, 0, 0.01f, 0.1f);
    glColor3f(0.05f, 0.35f, 0.1f);
    for(int i=0; i<3; i++) {
        glBegin(GL_TRIANGLES);
            glVertex2f(-0.09f + (i*0.02f), 0.08f + (i*0.07f));
            glVertex2f(0.09f - (i*0.02f), 0.08f + (i*0.07f));
            glVertex2f(0, 0.25f + (i*0.07f));
        glEnd();
    }
    glPopMatrix();
}

void drawRoundTree(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.4f, 0.25f, 0.1f); glRectf(-0.015f, 0, 0.015f, 0.15f);
    glColor3f(0.1f, 0.5f, 0.1f);
    drawCircle(0, 0.22f, 0.08f); drawCircle(-0.05f, 0.18f, 0.06f); drawCircle(0.05f, 0.18f, 0.06f);
    glPopMatrix();
}

void drawBushTree(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);
    glColor3f(0.4f, 0.3f, 0.1f); glRectf(-0.01f, 0, 0.012f, 0.12f);
    glColor3f(0.15f, 0.5f, 0.15f);
    drawCircle(0, 0.2f, 0.09f); drawCircle(0.04f, 0.18f, 0.07f); drawCircle(-0.04f, 0.18f, 0.07f);
    glPopMatrix();
}

void drawBoat(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Boat Body
    glColor3f(0.25f, 0.15f, 0.05f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.12f, 0);
        glVertex2f(0.12f, 0);
        glVertex2f(0.09f, -0.05f);
        glVertex2f(-0.09f, -0.05f);
    glEnd();

    // Roof
    glColor3f(0.4f, 0.3f, 0.2f);
    glBegin(GL_TRIANGLE_FAN);
        glVertex2f(0, 0.02f);
        for(int i = 0; i <= 180; i++)
        {
            float angle = 3.14159f * i / 180.0f;
            glVertex2f(0.07f * cosf(angle), 0.06f * sinf(angle));
        }
    glEnd();
    glPopMatrix();
}


void drawTeaShopOpen(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. Pillars, Counter, and Back Wall
    glColor3f(0.3f, 0.2f, 0.1f); glRectf(0, 0, 0.015f, 0.3f); glRectf(0.385f, 0, 0.4f, 0.3f);
    glColor3f(0.4f, 0.3f, 0.2f); glRectf(-0.02f, 0.1f, 0.42f, 0.13f);
    glColor3f(0.35f, 0.25f, 0.15f); glRectf(0.05f, 0, 0.35f, 0.03f); glRectf(0.07f, -0.05f, 0.09f, 0); glRectf(0.31f, -0.05f, 0.33f, 0);
    glColor3f(0.6f, 0.5f, 0.4f); glRectf(0.015f, 0.13f, 0.385f, 0.3f);

    // 2. Dokandar & Kettle
    drawPerson(0.2f, 0.08f, 0.45f, 0.1f, 0.3f, 0.6f);
    glColor3f(0.7f, 0.7f, 0.7f);
    drawCircle(0.32f, 0.16f, 0.025f);
    glRectf(0.31f, 0.185f, 0.33f, 0.195f);
    glLineWidth(2.0f);
    glBegin(GL_LINES); glVertex2f(0.345f, 0.16f); glVertex2f(0.36f, 0.18f); glEnd();

    // Roof
    glColor3f(0.45f, 0.45f, 0.48f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.05f, 0.3f);
        glVertex2f(0.45f, 0.3f);
        glVertex2f(0.43f, 0.42f);
        glVertex2f(-0.03f, 0.42f);
    glEnd();

    glColor3f(0.1f, 0.1f, 0.1f);
    drawCircle(0.1f, 0.15f, 0.025f);

    glPopMatrix();
}

void drawSittingPerson(float x, float y, float scale, float r, float g, float b)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;
    // Head
    glColor3f(skinR, skinG, skinB);
    drawCircle(0.0f, 0.18f, 0.04f);

    // Body
    glColor3f(r, g, b);
    glBegin(GL_POLYGON);
        glVertex2f(-0.04f, 0.14f);
        glVertex2f(0.04f, 0.14f);
        glVertex2f(0.05f, 0.02f);
        glVertex2f(-0.05f, 0.02f);
    glEnd();

    // Sitting Legs
    glColor3f(r * 0.7f, g * 0.7f, b * 0.7f);
    glRectf(-0.08f, -0.02f, 0.08f, 0.04f);

    // Feet
    glColor3f(skinR, skinG, skinB);
    glRectf(-0.09f, -0.02f, -0.06f, 0.0f);
    glRectf(0.06f, -0.02f, 0.09f, 0.0f);

    glPopMatrix();
}

void drawBaskets(float x, float y)
{
    // Basket 1: Fish/Grain
    glColor3f(0.6f, 0.4f, 0.2f); drawCircle(x, y, 0.05f);
    glColor3f(0.9f, 0.9f, 0.9f); drawCircle(x, y + 0.01f, 0.04f);

    // Basket 2: Vegetables
    glColor3f(0.5f, 0.3f, 0.1f); drawCircle(x + 0.12f, y, 0.05f);
    glColor3f(0.1f, 0.6f, 0.1f); drawCircle(x + 0.12f, y + 0.01f, 0.04f);
}

void drawMarketArea(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // CENTER SHOP
    glColor3f(0.4f, 0.3f, 0.2f);
    glRectf(0.2f, 0, 0.21f, 0.3f); glRectf(0.59f, 0, 0.6f, 0.3f);

    // MATTRESS
    glColor3f(0.25f, 0.25f, 0.25f);
    glRectf(0.15f, 0.0f, 0.65f, 0.08f);

    // SHOPKEEPER 1 (Center - sitting on mattress)
    drawSittingPerson(0.4f, 0.08f, 0.5f, 0.2f, 0.4f, 0.8f);

    // Roof
    glColor3f(0.8f, 0.5f, 0.2f);
    glBegin(GL_POLYGON);
        glVertex2f(0.1f, 0.3f); glVertex2f(0.7f, 0.3f);
        glVertex2f(0.6f, 0.45f); glVertex2f(0.2f, 0.45f);
    glEnd();

    // Things on the mattress
    glColor3f(0.7f, 0.7f, 0.7f); glRectf(0.25f, 0.081f, 0.55f, 0.12f);

    // LEFT SHOP
    glColor3f(0.3f, 0.2f, 0.1f);
    glRectf(-0.3f, 0, -0.285f, 0.35f); glRectf(0.1f, 0, 0.115f, 0.35f);

    // MATTRESS
    glColor3f(0.35f, 0.25f, 0.15f);
    glRectf(-0.35f, 0.0f, 0.15f, 0.05f);

    // SHOPKEEPER 2 (Left - sitting on mattress)
    drawSittingPerson(-0.1f, 0.05f, 0.45f, 0.8f, 0.2f, 0.2f);

    // BLUE CLOTH MAT ROOF
    glColor3f(0.1f, 0.4f, 0.7f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.38f, 0.32f); glVertex2f(0.18f, 0.32f);
        glVertex2f(0.15f, 0.38f); glVertex2f(-0.35f, 0.38f);
    glEnd();

    drawBaskets(-0.25f, 0.06f);

    //  RIGHT SHOP
    glColor3f(0.3f, 0.2f, 0.1f);
    glRectf(0.7f, 0, 0.715f, 0.35f); glRectf(1.1f, 0, 1.115f, 0.35f);

    // MATTRESS
    glColor3f(0.35f, 0.25f, 0.15f);
    glRectf(0.65f, 0.0f, 1.15f, 0.05f);

    // SHOPKEEPER 3 (Right - sitting on mattress)
    drawSittingPerson(0.9f, 0.05f, 0.45f, 0.2f, 0.6f, 0.2f);

    // ROOF
    glColor3f(0.7f, 0.1f, 0.1f);
    glBegin(GL_POLYGON);
        glVertex2f(0.62f, 0.32f); glVertex2f(1.18f, 0.32f);
        glVertex2f(1.15f, 0.38f); glVertex2f(0.65f, 0.38f);
    glEnd();

    drawBaskets(0.75f, 0.06f);

    glPopMatrix();
}

void drawClothShop(float x, float y, float scale)
 {
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. FRAME & BACK WALL
    glColor3f(0.3f, 0.15f, 0.05f);
    glRectf(-0.22f, 0.0f, -0.18f, 0.5f); // Left Pillar
    glRectf(0.18f, 0.0f, 0.22f, 0.5f);  // Right Pillar

    glColor3f(0.15f, 0.05f, 0.05f); // wall
    glRectf(-0.18f, 0.06f, 0.18f, 0.5f);

    // 2. HANGING FABRICS
    // Red
    glColor3f(0.8f, 0.1f, 0.1f);
    glRectf(-0.15f, 0.3f, -0.07f, 0.45f);
    // Blue
    glColor3f(0.1f, 0.4f, 0.8f);
    glRectf(-0.05f, 0.3f, 0.03f, 0.45f);
    // Yellow
    glColor3f(0.9f, 0.8f, 0.1f);
    glRectf(0.05f, 0.3f, 0.13f, 0.45f);

    // 3. SHOPKEEPER
    drawPerson(0.08f, 0.12f, 0.5f, 0.1f, 0.2f, 0.6f);

    // 4. COUNTER & FOLDED CLOTHES
    glColor3f(0.45f, 0.25f, 0.15f);
    glRectf(-0.18f, 0.06f, 0.05f, 0.18f);

    // Folded stacks on counter
    glColor3f(0.1f, 0.7f, 0.6f); glRectf(-0.16f, 0.18f, -0.08f, 0.20f); // Teal
    glColor3f(0.9f, 0.4f, 0.4f); glRectf(-0.16f, 0.20f, -0.08f, 0.22f); // Pink

    glColor3f(0.8f, 0.8f, 0.1f); glRectf(-0.05f, 0.18f, 0.03f, 0.20f); // Yellow
    glColor3f(0.2f, 0.8f, 0.2f); glRectf(-0.05f, 0.20f, 0.03f, 0.22f); // Green

    // 5.Base BLOCKS
    glColor3f(0.3f, 0.15f, 0.05f);
    glRectf(-0.25f, 0.0f, -0.15f, 0.06f);
    glRectf(0.15f, 0.0f, 0.25f, 0.06f);

    // 6. ROOF
    float roofY = 0.5f;
    float roofHeight = 0.12f;
    for(int i = 0; i < 6; i++) {
        if(i % 2 == 0) glColor3f(0.15f, 0.35f, 0.7f); else glColor3f(1.0f, 1.0f, 1.0f);
        float startX = -0.25f + (i * 0.083f);
        float endX = startX + 0.083f;

        // roof stripped
        glBegin(GL_POLYGON);
            glVertex2f(startX, roofY);
            glVertex2f(endX, roofY);
            glVertex2f(endX, roofY + roofHeight);
            glVertex2f(startX, roofY + roofHeight);
        glEnd();

        // circle of the roof
        drawCircle(startX + 0.041f, roofY, 0.042f);
    }

    // Top Red roof
    glColor3f(0.7f, 0.1f, 0.1f);
    glBegin(GL_TRIANGLES);
        glVertex2f(-0.28f, roofY + roofHeight);
        glVertex2f(0.28f, roofY + roofHeight);
        glVertex2f(0.0f, roofY + roofHeight + 0.15f);
    glEnd();

    glPopMatrix();
}

void drawBalloonSeller(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. Seller
    drawPerson(0.0f, 0.0f, 1.0f, 0.2f, 0.5f, 0.3f);

    // 2. THE STRINGS
    glColor3f(0.2f, 0.2f, 0.2f); // Dark gray strings
    glLineWidth(1.0f);
    glBegin(GL_LINES);
        glVertex2f(0.08f, 0.08f); glVertex2f(0.15f, 0.35f);
        glVertex2f(0.08f, 0.08f); glVertex2f(0.25f, 0.40f);
        glVertex2f(0.08f, 0.08f); glVertex2f(0.05f, 0.42f);
        glVertex2f(0.08f, 0.08f); glVertex2f(0.18f, 0.45f);
        glVertex2f(0.08f, 0.08f); glVertex2f(0.32f, 0.38f);
    glEnd();

    // 3. Balloons
    glColor3f(1.0f, 0.0f, 0.0f); drawCircle(0.15f, 0.35f, 0.06f); // Red
    glColor3f(0.0f, 0.0f, 1.0f); drawCircle(0.25f, 0.40f, 0.06f); // Blue
    glColor3f(1.0f, 0.8f, 0.0f); drawCircle(0.05f, 0.42f, 0.07f); // Yellow
    glColor3f(1.0f, 0.0f, 1.0f); drawCircle(0.18f, 0.45f, 0.05f); // Purple
    glColor3f(0.0f, 1.0f, 0.8f); drawCircle(0.32f, 0.38f, 0.06f); // Cyan

    glPopMatrix();
}

void drawChildrenWithBalloons(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // Child 1
    drawPerson(-0.15f, 0.0f, 0.9f, 1.0f, 0.5f, 0.6f);

    // Thin String
    glLineWidth(1.0f);
    glColor3f(0.2f, 0.2f, 0.2f);
    glBegin(GL_LINES);
        glVertex2f(-0.09f, 0.06f); // Hand position
        glVertex2f(-0.12f, 0.35f); // Balloon position
    glEnd();

    // Balloon 1
    glColor3f(1.0f, 0.1f, 0.1f);
    drawCircle(-0.12f, 0.35f, 0.05f);

    // Child 2
    drawPerson(0.15f, 0.0f, 0.8f, 0.4f, 0.8f, 1.0f);

    // Thin String
    glLineWidth(1.0f);
    glColor3f(0.2f, 0.2f, 0.2f);
    glBegin(GL_LINES);
        glVertex2f(0.21f, 0.06f); // Hand position
        glVertex2f(0.25f, 0.38f); // Balloon position
    glEnd();

    // Balloon 2
    glColor3f(1.0f, 0.9f, 0.0f);
    drawCircle(0.25f, 0.38f, 0.05f);

    glPopMatrix();

    glLineWidth(1.0f);
}

void drawPotterySeller(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. Mattress
    glColor3f(0.6f, 0.45f, 0.35f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.4f, 0.0f);
        glVertex2f(0.4f, 0.0f);
        glVertex2f(0.5f, 0.25f);
        glVertex2f(-0.5f, 0.25f);
    glEnd();

    // 2. THE SELLER
    drawSittingPerson(0.0f, 0.22f, 0.6f, 0.4f, 0.2f, 0.6f);

    // Hands
    float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;
    float handSize = 0.012f;
    glColor3f(skinR, skinG, skinB);
    glLineWidth(2.0f); // Arms

    // Right Arm and Hand
    glBegin(GL_LINES);
        glVertex2f(0.03f, 0.28f); glVertex2f(0.12f, 0.22f);
    glEnd();
    drawCircle(0.12f, 0.22f, handSize); // Right hand

    // Left Arm and Hand
    glBegin(GL_LINES);
        glVertex2f(-0.03f, 0.28f); glVertex2f(-0.12f, 0.22f);
    glEnd();
    drawCircle(-0.12f, 0.22f, handSize); // Left hand

    // 3. CLAY POTS
    glColor3f(0.7f, 0.35f, 0.15f);
    drawCircle(-0.25f, 0.1f, 0.07f);
    glRectf(-0.28f, 0.16f, -0.22f, 0.18f);

    // Tall Vase
    glColor3f(0.65f, 0.3f, 0.1f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.05f, 0.05f); glVertex2f(0.05f, 0.05f);
        glVertex2f(0.08f, 0.15f); glVertex2f(-0.08f, 0.15f);
    glEnd();
    glRectf(-0.04f, 0.15f, 0.04f, 0.17f);
    glRectf(-0.04f, 0.15f, 0.04f, 0.17f);

    // Wide Bowl
    glColor3f(0.75f, 0.4f, 0.2f);
    glBegin(GL_TRIANGLE_FAN);
        glVertex2f(0.25f, 0.05f);
        for(int i=0; i<=180; i++) {
            float angle = 3.14159f * i / 180.0f;
            glVertex2f(0.25f + 0.08f * cosf(angle), 0.05f + 0.06f * sinf(angle));
        }
    glEnd();

    glPopMatrix();
    glLineWidth(1.0f); // Reset
}

void drawSweetSeller(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1.0f);

    // 1. seller
    drawSittingPerson(0.0f, 0.25f, 0.7f, 0.9f, 0.4f, 0.4f);

    // 2. Basket
    glColor3f(0.55f, 0.35f, 0.2f);
    glBegin(GL_POLYGON);
    for(int i = 0; i <= 360; i++)
        {
        float angle = 3.14159f * i / 180.0f;
        glVertex2f(0.32f * cosf(angle), 0.15f * sinf(angle) + 0.15f);
    }
    glEnd();

    // 3.Sweets
    float sweetRadius = 0.035f;
    // Bottom Layer
    for (float i = -0.20f; i <= 0.20f; i += 0.07f)
    {
        glColor3f(1.0f, 0.8f, 0.0f);
        drawCircle(i, 0.17f, sweetRadius);
    }
    // Middle Layer
    for (float i = -0.14f; i <= 0.14f; i += 0.07f)
    {
        glColor3f(1.0f, 0.65f, 0.0f);
        drawCircle(i, 0.21f, sweetRadius);
    }
    // Top
    glColor3f(1.0f, 0.75f, 0.2f);
    drawCircle(0.0f, 0.25f, sweetRadius);

    // 4. Basket
    glLineWidth(3.0f);
    glColor3f(0.4f, 0.2f, 0.1f);
    glBegin(GL_LINE_LOOP);
    for(int i = 0; i < 360; i++)
        {
        float angle = 2.0f * 3.14159f * i / 360.0f;
        glVertex2f(0.32f * cosf(angle), 0.12f * sinf(angle) + 0.15f);
    }
    glEnd();

    // 5. Hands
    float handSize = 0.015f;
    glColor3f(1.0f, 0.8f, 0.6f);

    glLineWidth(2.5f);
    // Right hand
    glBegin(GL_LINES);
        glVertex2f(0.08f, 0.35f); glVertex2f(0.15f, 0.25f);
    glEnd();
    drawCircle(0.15f, 0.25f, handSize);

    // Left hand
    glBegin(GL_LINES);
        glVertex2f(-0.08f, 0.35f); glVertex2f(-0.15f, 0.25f);
    glEnd();
    drawCircle(-0.15f, 0.25f, handSize);

    glPopMatrix();
    glLineWidth(1.0f);
}

void drawFruitSeller(float x, float y, float scale)
 {
    glPushMatrix();
    glTranslatef(x, y, 0);

    glScalef(scale * 1.2f, scale * 1.2f, 1.0f);

    // 1. Mattress
    glColor3f(0.1f, 0.3f, 0.6f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.7f, 0.0f);
        glVertex2f(0.7f, 0.0f);
        glVertex2f(0.8f, 0.40f);
        glVertex2f(-0.8f, 0.40f);
    glEnd();

    // 2. Seller
    drawSittingPerson(0.0f, 0.25f, 1.5f, 0.6f, 0.4f, 0.8f);

    // 3. Hands
float skinR = 1.0f, skinG = 0.8f, skinB = 0.6f;
float handSize = 0.025f;
glColor3f(skinR, skinG, skinB);
glLineWidth(4.0f);
glBegin(GL_LINES);
    glVertex2f(0.08f, 0.45f); glVertex2f(0.25f, 0.28f); // Right Arm
    glVertex2f(-0.08f, 0.45f); glVertex2f(-0.25f, 0.28f); // Left Arm
glEnd();

drawCircle(0.25f, 0.28f, handSize);
drawCircle(-0.25f, 0.28f, handSize);

glLineWidth(1.0f); // Reset line width

    // 4. Fruits
    // Watermelons
    glColor3f(0.0f, 0.45f, 0.1f);
    float melonX[] = {-0.42f, -0.15f, -0.28f};
    float melonY[] = {0.14f, 0.14f, 0.22f};

    for(int m = 0; m < 3; m++)
    {
        glBegin(GL_POLYGON);
        for(int i=0; i<360; i++)
        {
            float rad = i * 3.14159f / 180.0f;
            glVertex2f(melonX[m] + 0.14f * cosf(rad), melonY[m] + 0.08f * sinf(rad));
        }
        glEnd();
    }

    // Oranges
    for(float i = 0.15f; i <= 0.40f; i += 0.09f)
    {
        glColor3f(1.0f, 0.6f, 0.0f);
        drawCircle(i, 0.12f, 0.045f);
        drawCircle(i - 0.04f, 0.18f, 0.045f);
    }

    // Apples
    for(float i = 0.45f; i <= 0.65f; i += 0.08f)
    {
        glColor3f(0.8f, 0.0f, 0.0f);
        drawCircle(i, 0.10f, 0.04f);
        drawCircle(i - 0.02f, 0.16f, 0.04f);
    }

    glPopMatrix();
    glLineWidth(1.0f);
}

void drawVan(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1);

    // 1. Wheels
    glColor3f(0.25f, 0.15f, 0.05f);
    drawCircle(-0.15f, -0.1f, 0.08f); // Left wheel
    drawCircle(0.15f, -0.1f, 0.08f);  // Right wheel

    //Dot of the wheels
    glColor3f(0.1f, 0.05f, 0.0f);
    drawCircle(-0.15f, -0.1f, 0.02f);
    drawCircle(0.15f, -0.1f, 0.02f);

    // 2. Van body
    glColor3f(0.4f, 0.05f, 0.05f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.25f, -0.05f);
        glVertex2f(0.25f, -0.05f);
        glVertex2f(0.25f, 0.05f);
        glVertex2f(-0.25f, 0.05f);
    glEnd();

    // 3. Pillars
    glColor3f(0.2f, 0.2f, 0.2f);
    glLineWidth(3);
    glBegin(GL_LINES);
        glVertex2f(-0.2f, 0.05f); glVertex2f(-0.2f, 0.25f);
        glVertex2f(0.2f, 0.05f);  glVertex2f(0.2f, 0.25f);
    glEnd();

    // 4. Roof
    glColor3f(0.5f, 0.45f, 0.35f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.28f, 0.25f);
        glVertex2f(0.28f, 0.25f);
        glVertex2f(0.25f, 0.32f);
        glVertex2f(-0.25f, 0.32f);
    glEnd();

    // 5. Sweet Foods
    // Laddoo
    glColor3f(1.0f, 0.6f, 0.0f);
    drawCircle(-0.1f, 0.08f, 0.035f);

    // Rosogolla
    glColor3f(0.95f, 0.95f, 0.95f);
    drawCircle(0.0f, 0.08f, 0.035f);

    // Pink hawai mithai
    glColor3f(0.8f, 0.2f, 0.4f);
    drawCircle(0.1f, 0.08f, 0.035f);

    glPopMatrix();
}

void drawPithaVan(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1);

    // 1. Wheels
    glColor3f(0.2f, 0.12f, 0.05f);
    drawCircle(-0.15f, -0.1f, 0.08f);
    drawCircle(0.15f, -0.1f, 0.08f);

    // 2. Cart Body
    glColor3f(0.35f, 0.2f, 0.1f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.25f, -0.05f);
        glVertex2f(0.25f, -0.05f);
        glVertex2f(0.25f, 0.05f);
        glVertex2f(-0.25f, 0.05f);
    glEnd();

    // 3. Pillars
    glColor3f(0.15f, 0.15f, 0.15f);
    glLineWidth(2);
    glBegin(GL_LINES);
        glVertex2f(-0.2f, 0.05f); glVertex2f(-0.2f, 0.25f);
        glVertex2f(0.2f, 0.05f);  glVertex2f(0.2f, 0.25f);
    glEnd();

    // 4. Roof
    glColor3f(0.45f, 0.4f, 0.2f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.28f, 0.25f);
        glVertex2f(0.28f, 0.25f);
        glVertex2f(0.25f, 0.35f);
        glVertex2f(-0.25f, 0.35f);
    glEnd();

    // 5. Chula
    glColor3f(0.4f, 0.4f, 0.4f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.15f, 0.05f);
        glVertex2f(-0.02f, 0.05f);
        glVertex2f(-0.03f, 0.12f);
        glVertex2f(-0.14f, 0.12f);
    glEnd();

    // 6. Pot(Hari)
    glColor3f(0.2f, 0.2f, 0.2f);
    drawCircle(-0.085f, 0.13f, 0.04f);

    // 7. FIRE GLOW
    glColor3f(1.0f, 0.3f, 0.0f);
    drawCircle(-0.085f, 0.08f, 0.02f);

    // 8. PITHA
    glColor3f(0.98f, 0.98f, 0.95f);
    drawCircle(0.08f, 0.07f, 0.025f); // Pitha 1
    drawCircle(0.14f, 0.07f, 0.025f); // Pitha 2
    drawCircle(0.11f, 0.11f, 0.025f); // Pitha 3

    glPopMatrix();
}

void drawFirePlace(float x, float y, float scale)
{
    glPushMatrix();
    glTranslatef(x, y, 0);
    glScalef(scale, scale, 1);

    // 1. Logs
    glColor3f(0.3f, 0.15f, 0.05f);
    // Log 1
    glBegin(GL_POLYGON);
        glVertex2f(-0.1f, 0.0f); glVertex2f(0.1f, 0.05f);
        glVertex2f(0.1f, 0.08f);  glVertex2f(-0.1f, 0.03f);
    glEnd();
    // Log 2
    glBegin(GL_POLYGON);
        glVertex2f(0.1f, 0.0f);  glVertex2f(-0.1f, 0.05f);
        glVertex2f(-0.1f, 0.08f); glVertex2f(0.1f, 0.03f);
    glEnd();

    // 2. Flames
    // Timer use korsi
    float flicker = 0.02f * sin(glutGet(GLUT_ELAPSED_TIME) * 0.01f);

    glBegin(GL_TRIANGLES);
        // Outer Flame (Red-Orange)
        glColor3f(1.0f, 0.3f, 0.0f);
        glVertex2f(-0.08f, 0.05f);
        glVertex2f(0.08f, 0.05f);
        glVertex2f(0.0f, 0.25f + flicker);

        // Inner Flame (Yellow)
        glColor3f(1.0f, 0.8f, 0.0f);
        glVertex2f(-0.04f, 0.05f);
        glVertex2f(0.04f, 0.05f);
        glVertex2f(0.0f, 0.18f + flicker);
    glEnd();

    // 3. Ground Glow
    glEnable(GL_BLEND);
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    glColor4f(1.0f, 0.5f, 0.0f, 0.2f);
    drawCircle(0.0f, 0.02f, 0.2f);
    glDisable(GL_BLEND);

    glPopMatrix();
}

////Help
void drawText(const char* text, float x, float y)
{
    // white color for the text
    glColor3f(1.0f, 1.0f, 1.0f);

    // Position the "cursor" where the text starts
    glRasterPos2f(x, y);

    // Loop through each character in the string and draw it
    for (int i = 0; text[i] != '\0'; i++)
    {
        glutBitmapCharacter(GLUT_BITMAP_HELVETICA_18, text[i]);
    }
}

void drawFullMenu()
{
    // Dark semi-transparent box
    glEnable(GL_BLEND);
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    glColor4f(0.0f, 0.0f, 0.0f, 0.85f);
    glBegin(GL_POLYGON);
        glVertex2f(-0.5f, 0.6f);
        glVertex2f(0.5f, 0.6f);
        glVertex2f(0.5f, -0.6f);
        glVertex2f(-0.5f, -0.6f);
    glEnd();
    glDisable(GL_BLEND);

    // 2. Draw the Text Commands
    glColor3f(1.0f, 1.0f, 0.0f);
    drawText("--- VILLAGE CONTROLS ---", -0.25f, 0.5f);

    glColor3f(1.0f, 1.0f, 1.0f); // White Commands
    drawText("[N/P] : Next / Previous Scene", -0.4f, 0.35f);
    drawText("[Space] : Start / Stop Walking", -0.4f, 0.25f);
    drawText("[O/C] : Tea Shop Open / Close", -0.4f, 0.15f);
    drawText("[K/L] : Cloth Shop Open / Close", -0.4f, 0.05f);
    drawText("[G] : Toggle Fireflies (Night)", -0.4f, -0.05f);
    drawText("[F] : Toggle Fireplace (Night)", -0.4f, -0.15f);

    glColor3f(0.5f, 1.0f, 0.5f);
    drawText("Press 'H' to Close Menu", -0.2f, -0.45f);
}



void display1()
{
    glClear(GL_COLOR_BUFFER_BIT);
    glLoadIdentity();

    // 1. Sky
    glColor3f(0.8f, 0.9f, 1.0f);
    glRectf(-2.5f, 0.0f, 2.5f, 1.0f);

    // 2. Far Land (Behind the river)
    glColor3f(0.2f, 0.5f, 0.2f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, 0.45f);
        glVertex2f(2.5f, 0.45f);
        glVertex2f(2.5f, 0.05f);
        glVertex2f(-2.5f, 0.15f);
    glEnd();

    // 3. SUN
    glColor3f(1.0f, 0.6f, 0.2f);
    drawCircle(currentSunX, currentSunY, 0.18f);

    // 4. River (Pure Water)
    glColor3f(0.3f, 0.6f, 0.8f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.3f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(2.5f, 0.3f);
        glVertex2f(-2.5f, 0.1f);
    glEnd();

    glColor3f(0.55f, 0.4f, 0.25f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.6f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(-2.5f, -0.3f);
    glEnd();

    // 5. Ground
    glColor3f(0.3f, 0.8f, 0.3f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -1.0f);
        glVertex2f(2.5f, -1.0f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(-2.5f, -0.6f);
    glEnd();

    // --- OBJECTS ---
    drawBigHouse1(0.0f, 0.40f, 0.50f);
    drawBigHouse1(-0.55f, 0.40f, 0.50f);
    drawBigHouse2(-0.25f, 0.40f, 0.5f);
    drawBigHouse1(0.7f, 0.40f, 0.30f);
    drawBigHouse2(1.4f, 0.40f, 0.3f);

    drawPalmTree(-1.7f, 0.20f, 1.0f);
    drawClimber(-1.68f, 0.32f, 0.6f);
    drawPalmTree(-1.25f, 0.23f, 1.0f);
    drawPalmTree(-0.85f, 0.21f, 1.0f);

    drawPineTree(0.25f, 0.25f, 1.0f);
    drawPineTree(0.45f, 0.27f, 1.0f);
    drawPineTree(0.65f, 0.26f, 1.0f);
    drawRoundTree(0.95f, 0.26f, 1.0f);
    drawRoundTree(1.15f, 0.28f, 1.0f);
    drawRoundTree(1.35f, 0.27f, 1.0f);
    drawBushTree(1.6f, 0.28f, 0.80f);
    drawBushTree(1.8f, 0.30f, 0.80f);
    drawBushTree(1.95f, 0.29f, 0.8f);

    float dynamicScale1 = 3.0f - ((boatX + 2.5f) / 5.0f) * 1.5f;
    drawBoat(boatX, 0.13f, dynamicScale1);

    float boat2X = boatX + 0.7f;
    if (boat2X > 2.5f) boat2X -= 5.0f;
    float dynamicScale2 = 2.8f - ((boat2X + 2.5f) / 5.0f) * 1.3f;
    drawBoat(boat2X, 0.13f, dynamicScale2);

    float sellerScale = 0.8f - ((sellerX + 2.5f) / 5.0f) * 0.4f;
    float sellerY = -0.4f + ((sellerX + 2.5f) / 5.0f) * 0.33f;
    drawJuiceSeller(sellerX, sellerY, sellerScale);

    drawTpeaShop(1.1f, -0.9f, 1.0f);
    drawTeaShop(1.45f, -0.6f, 1.1f);

    // DISPLAY 1 CLOUDS
drawCloud(-1.2f, 0.93f, 1.0f, 1.0f, 1.0f, 1.0f);
drawCloud(0.0f, 0.71f, 1.0f, 1.0f, 1.0f, 1.0f);
drawCloud(1.5f, 0.75f, 1.2f, 1.0f, 1.0f, 1.0f);

glColor3f(1.0f, 1.0f, 1.0f);
    drawText("Press 'H' for Help", -1.9f, 0.9f);

    // Draw the actual menu if H was pressed
    if (showHelpMenu) {
        drawFullMenu();
    }

    glColor3f(0.0f, 0.0f, 0.0f);
    for(int i = 0; i < 5; i++) {
        float bx = birdX + (i * 0.2f);
        float by = 0.65f + (sin(bx * 2) * 0.05f);
        glBegin(GL_LINE_STRIP); glVertex2f(bx, by); glVertex2f(bx + 0.04f, by - 0.02f); glVertex2f(bx + 0.08f, by); glEnd();
    }

    glutSwapBuffers();
}

// SECOND DISPLAY
void display2() {
    glClear(GL_COLOR_BUFFER_BIT);
    glLoadIdentity();

    // 1. Sky
    glColor3f(0.8f, 0.9f, 1.0f);
    glRectf(-2.5f, 0.0f, 2.5f, 1.0f);

    // 2. Far Land (Behind the river)
    glColor3f(0.2f, 0.5f, 0.2f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, 0.45f);
        glVertex2f(2.5f, 0.45f);
        glVertex2f(2.5f, 0.05f);
        glVertex2f(-2.5f, 0.15f);
    glEnd();

// --- MOVING CLOUDS (DISPLAY 2 ONLY) ---
// Using 1.0f, 1.0f, 1.0f to keep them white for daytime
drawCloud(-1.2f + cloudX, 0.93f, 1.0f, 1.0f, 1.0f, 1.0f);
drawCloud(0.0f + cloudX, 0.71f, 1.0f, 1.0f, 1.0f, 1.0f);
drawCloud(1.5f + cloudX, 0.75f, 1.2f, 1.0f, 1.0f, 1.0f);

    // 3. SUN
    glColor3f(1.0f, 0.95f, 0.0f); // Bright Yellow
    drawCircle(currentSunX, currentSunY, 0.18f);

    // 4. River
    glColor3f(0.3f, 0.6f, 0.8f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.3f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(2.5f, 0.3f);
        glVertex2f(-2.5f, 0.1f);
    glEnd();

    // 4.5 Ash Path
    glColor3f(0.55f, 0.4f, 0.25f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.6f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(-2.5f, -0.3f);
    glEnd();

    // 5. Ground
    glColor3f(0.3f, 0.8f, 0.3f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -1.0f);
        glVertex2f(2.5f, -1.0f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(-2.5f, -0.6f);
    glEnd();

    // object
    drawBigHouse1(0.0f, 0.40f, 0.50f);
    drawBigHouse1(-0.55f, 0.40f, 0.50f);
    drawBigHouse2(-0.25f, 0.40f, 0.5f);
    drawBigHouse1(0.7f, 0.40f, 0.30f);
    drawBigHouse2(1.4f, 0.40f, 0.3f);

    drawPalmTree(-1.7f, 0.20f, 1.0f);
    drawPalmTree(-1.25f, 0.23f, 1.0f);
    drawPalmTree(-0.85f, 0.21f, 1.0f);

    drawPineTree(0.25f, 0.25f, 1.0f);
    drawPineTree(0.45f, 0.27f, 1.0f);
    drawPineTree(0.65f, 0.26f, 1.0f);
    drawRoundTree(0.95f, 0.26f, 1.0f);
    drawRoundTree(1.15f, 0.28f, 1.0f);
    drawRoundTree(1.35f, 0.27f, 1.0f);
    drawBushTree(1.6f, 0.28f, 0.80f);
    drawBushTree(1.8f, 0.30f, 0.80f);
    drawBushTree(1.95f, 0.29f, 0.8f);

    // villagers
drawPerson(-0.4f, 0.28f, 0.5f, 0.9f, 0.3f, 0.2f); // Reddish shirt
drawPerson(1.47f, 0.4f, 0.3f, 0.9f, 0.3f, 0.1f);
drawPerson(-0.1f, 0.26f, 0.55f, 0.1f, 0.4f, 0.1f); // Dark green shirt
drawPerson(0.85f, 0.32f, 0.45f, 0.5f, 0.2f, 0.5f); // Purple shirt
drawPerson(0.4f, 0.24f, 0.35f, 0.9f, 0.8f, 0.1f); // Yellow shirt, smaller scale

// Walking
// Person 1 (Lead walker)
float scale1 = 01.0f - ((pathWalkerX + 2.5f) / 5.0f) * 0.4f;
float y1 = -0.45f + ((pathWalkerX + 2.5f) / 5.0f) * 0.33f; //  moves them up as they shrink
drawPerson(pathWalkerX, y1, scale1, 0.2f, 0.4f, 0.8f);
// Person 2
float pos2 = pathWalkerX - 0.4f;
float scale2 = 1.0f - ((pos2 + 2.5f) / 5.0f) * 0.4f;
float y2 = -0.42f + ((pos2 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos2, y2, scale2, 0.1f, 0.6f, 0.2f);
// Person 3
float pos3 = pathWalkerX - 0.8f;
float scale3 = 0.9f - ((pos3 + 2.5f) / 5.0f) * 0.4f;
float y3 = -0.48f + ((pos3 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos3, y3, scale3, 0.9f, 0.8f, 0.1f);
// Person 4
float pos4 = pathWalkerX - 1.2f;
float scale4 = 0.8f - ((pos4 + 2.5f) / 5.0f) * 0.4f;
float y4 = -0.44f + ((pos4 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos4, y4, scale4, 0.9f, 0.5f, 0.1f);

    //Boats
    float dynamicScale1 = 3.0f - ((boatX + 2.5f) / 5.0f) * 1.5f;
    drawBoat(boatX, 0.13f, dynamicScale1);

    float boat2X = boatX + 0.7f;
    if (boat2X > 2.5f) boat2X -= 5.0f;
    float dynamicScale2 = 2.8f - ((boat2X + 2.5f) / 5.0f) * 1.3f;
    drawBoat(boat2X, 0.13f, dynamicScale2);

  // --- THE NEW 3 MARKET SHOPS (Bottom Ground) ---
    drawMarketArea(-0.8f, -0.9f, 1.2f);

    // --- PEOPLE & SELLERS ---
    // Customers at the new market
    drawPerson(-0.5f, -0.85f, 0.55f, 0.8f, 0.4f, 0.1f);
    drawPerson(0.4f, -0.88f, 0.7f, 0.2f, 0.6f, 0.3f);
    drawPerson(-0.75f, -0.9f, 0.7f, 0.9f, 0.1f, 0.1f);
    drawPerson(0.2f, -0.88f, 0.6f, 0.5f, 0.2f, 0.5f);
    drawPerson(0.75f, -0.85f, 0.5f, 1.0f, 1.0f, 1.0f);
    drawPerson(-0.2f, -0.88f, 0.8f, 0.2f, 0.1f, 0.5f);

//Tea Shop
    drawTpeaShop(1.1f, -0.9f, 1.0f);

    if (isShopOpen) {
        // Draw the OPEN shop
        drawTeaShopOpen(1.45f, -0.6f, 1.1f);

        // Draw customers ONLY when the shop is open
        drawPerson(1.45f, -0.65f, 0.6f, 0.1f, 0.5f, 0.1f); // Green shirt
        drawPerson(1.55f, -0.66f, 0.6f, 0.8f, 0.1f, 0.1f); // Red shirt
    }
    else {
        // Draw the CLOSED shop
        drawTeaShop(1.45f, -0.6f, 1.1f);
    }

   // Fixed position for Display 2
float fixedSellerX = 0.65f;
float fixedSellerY = -0.8f;
float fixedSellerScale = 0.55f;
    drawJuiceSeller(fixedSellerX, fixedSellerY, fixedSellerScale);

    glColor3f(1.0f, 1.0f, 1.0f);
    drawText("Press 'H' for Help", -1.9f, 0.9f);


    if (showHelpMenu) {
        drawFullMenu();
    }

    glColor3f(0.0f, 0.0f, 0.0f);
    for(int i = 0; i < 5; i++) {
        float bx = birdX + (i * 0.2f);
        float by = 0.65f + (sin(bx * 2) * 0.05f);
        glBegin(GL_LINE_STRIP); glVertex2f(bx, by); glVertex2f(bx + 0.04f, by - 0.02f); glVertex2f(bx + 0.08f, by); glEnd();
    }

    glutSwapBuffers();
}

void display3() {
    glClear(GL_COLOR_BUFFER_BIT);
    glLoadIdentity();

    // 1. Sunset Sky Gradient
    glBegin(GL_POLYGON);
        // TOP: Deep Reddish-Orange
        glColor3f(0.85f, 0.35f, 0.25f);
        glVertex2f(-2.5f, 1.0f);
        glVertex2f(2.5f, 1.0f);

        // MIDDLE: Vibrant Orange-Yellow
        glColor3f(1.0f, 0.65f, 0.2f);
        glVertex2f(2.5f, 0.4f);
        glVertex2f(-2.5f, 0.4f);

        // BOTTOM (Horizon): Bright Sun Yellow
        glColor3f(1.0f, 0.95f, 0.6f);
        glVertex2f(2.5f, 0.0f);
        glVertex2f(-2.5f, 0.0f);
    glEnd();

    glColor3f(1.0f, 1.0f, 0.9f);
drawCircle(currentSunX, currentSunY, 0.16f);
glEnable(GL_BLEND);
glColor4f(1.0f, 0.8f, 0.4f, 0.3f);
drawCircle(currentSunX, currentSunY, 0.25f);
glDisable(GL_BLEND);

    // 2. Far Land
    glColor3f(0.2f, 0.5f, 0.2f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, 0.45f);
        glVertex2f(2.5f, 0.45f);
        glVertex2f(2.5f, 0.05f);
        glVertex2f(-2.5f, 0.15f);
    glEnd();

// Clouds
drawCloud(-1.2f + cloudX, 0.93f, 1.0f, 1.0f, 0.7f, 0.5f);
drawCloud(0.0f + cloudX, 0.71f, 1.0f, 1.0f, 0.65f, 0.45f); // Slightly darker
drawCloud(1.5f + cloudX, 0.75f, 1.2f, 1.0f, 0.8f, 0.6f);   // Brighter near the sun


    // 4. River
    glColor3f(0.3f, 0.6f,0.8f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.3f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(2.5f, 0.3f);
        glVertex2f(-2.5f, 0.1f);
    glEnd();

    // 4.5  Path
    glColor3f(0.55f, 0.4f, 0.25f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.6f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(-2.5f, -0.3f);
    glEnd();

    // 5. Ground
    glColor3f(0.3f, 0.8f, 0.3f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -1.0f);
        glVertex2f(2.5f, -1.0f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(-2.5f, -0.6f);
    glEnd();

    //OBJECTS
    drawBigHouse1(0.0f, 0.40f, 0.50f);
    drawBigHouse1(-0.55f, 0.40f, 0.50f);
    drawBigHouse2(-0.25f, 0.40f, 0.5f);
    drawBigHouse1(0.7f, 0.40f, 0.30f);
    drawBigHouse2(1.4f, 0.40f, 0.3f);

    drawPalmTree(-1.7f, 0.20f, 1.0f);
    drawPalmTree(-1.25f, 0.23f, 1.0f);
    drawPalmTree(-0.85f, 0.21f, 1.0f);

    drawPineTree(0.25f, 0.25f, 1.0f);
    drawPineTree(0.45f, 0.27f, 1.0f);
    drawPineTree(0.65f, 0.26f, 1.0f);
    drawRoundTree(0.95f, 0.26f, 1.0f);
    drawRoundTree(1.15f, 0.28f, 1.0f);
    drawRoundTree(1.35f, 0.27f, 1.0f);
    drawBushTree(1.6f, 0.28f, 0.80f);
    drawBushTree(1.8f, 0.30f, 0.80f);
    drawBushTree(1.95f, 0.29f, 0.8f);

    // Villagers
drawPerson(-0.4f, 0.28f, 0.5f, 0.9f, 0.3f, 0.2f); // Reddish shirt
drawPerson(-0.6f, 0.3f, 0.5f, 1.0f, 5.0f, 0.28f);
drawPerson(1.47f, 0.4f, 0.3f, 0.9f, 0.3f, 0.1f);
drawPerson(1.5f, 0.3f, 0.3f, 0.1f, 0.9f, 0.1f);
drawPerson(-0.1f, 0.26f, 0.55f, 0.1f, 0.4f, 0.1f);
drawPerson(0.85f, 0.32f, 0.45f, 0.5f, 0.2f, 0.5f);



// Person 1
float scale1 = 01.0f - ((pathWalkerX + 2.5f) / 5.0f) * 0.4f;
float y1 = -0.45f + ((pathWalkerX + 2.5f) / 5.0f) * 0.33f;
drawPerson(pathWalkerX, y1, scale1, 0.2f, 0.4f, 0.8f);
// Person 2
float pos2 = pathWalkerX - 0.2f;
float scale2 = 1.0f - ((pos2 + 2.5f) / 5.0f) * 0.4f;
float y2 = -0.42f + ((pos2 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos2, y2, scale2, 0.18f, 2.9f, 9.1f);
// Person 3
float pos3 = pathWalkerX - 0.8f;
float scale3 = 0.9f - ((pos3 + 2.5f) / 5.0f) * 0.4f;
float y3 = -0.48f + ((pos3 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos3, y3, scale3, 0.6f, 5.8f, 0.1f);
// Person 4
float pos4 = pathWalkerX - 1.2f;
float scale4 = 0.8f - ((pos4 + 2.5f) / 5.0f) * 0.4f;
float y4 = -0.44f + ((pos4 + 2.5f) / 5.0f) * 0.33f;
drawPerson(pos4, y4, scale4, 1.0f, 2.8f, 9.0f);

    //Boats
    float dynamicScale1 = 3.0f - ((boatX + 2.5f) / 5.0f) * 1.5f;
    drawBoat(boatX, 0.13f, dynamicScale1);

    float boat2X = boatX + 0.7f;
    if (boat2X > 2.5f) boat2X -= 5.0f;
    float dynamicScale2 = 2.8f - ((boat2X + 2.5f) / 5.0f) * 1.3f;
    drawBoat(boat2X, 0.13f, dynamicScale2);

//Balloon
drawBalloonSeller(-0.7f, -0.8f, 1.1f);
drawChildrenWithBalloons(-0.3f, -0.88f, 0.6f);

    //Cloth SHop
    if (isClothShopOpen)
        {
        // Draw the OPEN Cloth Shop
        drawClothShop(1.1f, -0.9f, 1.0f);
    }
    else {
        // Draw the CLOSED Cloth Shop (Shutter down)
        drawTpeaShop(1.1f, -0.9f, 1.0f);
    }

//Tea Shop
    drawTeaShopOpen(1.45f, -0.6f, 1.1f);

drawPerson(1.45f, -0.65f, 0.6f, 0.1f, 0.5f, 0.1f);
drawPerson(1.55f, -0.66f, 0.6f, 0.8f, 0.1f, 0.1f);
drawPerson(1.39f, -0.64f, 0.55f, 0.0f, 0.7f, 0.8f);
drawPerson(1.70f, -0.67f, 0.62f, 1.0f, 0.5f, 0.0f);
drawPerson(1.8f, -0.66f, 0.65f, 0.5f, 0.0f, 0.5f);

drawPotterySeller(0.3f, -0.7f, 0.8f);
// You can also add a customer looking at the pots
drawPerson(0.2f, -0.79f, 0.7f, 0.8f, 0.2f, 0.2f);
drawPerson(0.4f, -0.79f, 0.7f, 0.1f, 0.99f, 0.22f);
// NEW: Customer 3 (Deep Blue shirt) - Browsing from the left
drawPerson(0.12f, -0.75f, 0.65f, 0.0f, 0.3f, 0.6f);
// NEW: Customer 4 (White/Grey shirt) - Looking from behind
drawPerson(0.45f, -0.8f, 0.55f, 0.9f, 0.9f, 0.9f);

//drawSweetSeller(-1.4f, -0.8f, 0.8f);
drawFruitSeller(-1.4f, -0.90f, 0.46f);
// NEW: Fruit Buyer 1 (Purple shirt) - Standing close to the basket
drawPerson(-1.25f, -0.89f, 0.7f, 0.5f, 0.2f, 0.5f);
// NEW: Fruit Buyer 2 (Teal shirt) - Looking at the watermelons
drawPerson(-1.55f, -0.88f, 0.65f, 0.0f, 0.6f, 0.5f);
// NEW: Fruit Buyer 3 (Yellow-Orange shirt) - Waiting behind
drawPerson(-1.7f, -0.91f, 0.8f, 1.0f, 0.8f, 0.2f);

glColor3f(1.0f, 1.0f, 1.0f);
    drawText("Press 'H' for Help", -1.9f, 0.9f);

    // Draw the actual menu if H was pressed
    if (showHelpMenu) {
        drawFullMenu();
    }



    glColor3f(0.0f, 0.0f, 0.0f);
    for(int i = 0; i < 5; i++)
        {
        float bx = birdX + (i * 0.2f);
        float by = 0.65f + (sin(bx * 2) * 0.05f);
        glBegin(GL_LINE_STRIP); glVertex2f(bx, by); glVertex2f(bx + 0.04f, by - 0.02f); glVertex2f(bx + 0.08f, by); glEnd();
    }

    glutSwapBuffers();
}

void display4()
{
    glClear(GL_COLOR_BUFFER_BIT);
    glLoadIdentity();

    // 1. Night Sky Gradient
    glBegin(GL_POLYGON);
        glColor3f(0.02f, 0.02f, 0.1f); // TOP: Near Black
        glVertex2f(-2.5f, 1.0f);
        glVertex2f(2.5f, 1.0f);
        glColor3f(0.05f, 0.05f, 0.2f); // BOTTOM: Dark Navy
        glVertex2f(2.5f, 0.0f);
        glVertex2f(-2.5f, 0.0f);
    glEnd();

    // Stars
    glPointSize(3.0f); // Sets the thickness
    glBegin(GL_POINTS);
    for (int i = 0; i < 80; i++) {
        // FIxed i position
        float starX = -2.5f + (float)(i * 13 % 500) / 100.0f;
        float starY = 0.1f + (float)(i * 17 % 100) / 100.0f;

        // Twinkle effect
        float twinkle = 0.4f + 0.6f * sin(glutGet(GLUT_ELAPSED_TIME) * 0.003f + i);
        glColor3f(twinkle, twinkle, twinkle);

        glVertex2f(starX, starY);
    }
    glEnd();

// 3. MOON
glColor3f(0.9f, 0.9f, 0.95f);
drawCircle(currentSunX, currentSunY, 0.12f);

glEnable(GL_BLEND);
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
glColor4f(1.0f, 1.0f, 1.0f, 0.2f);
drawCircle(currentSunX, currentSunY, 0.22f);
glDisable(GL_BLEND);

    // 2. Far Land
    glColor3f(0.05f, 0.2f, 0.05f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, 0.45f);
        glVertex2f(2.5f, 0.45f);
        glVertex2f(2.5f, 0.05f);
        glVertex2f(-2.5f, 0.15f);
    glEnd();

    // 2. NIGHT CLOUDS

    drawCloud(-1.2f + cloudX, 0.93f, 1.0f, 0.3f, 0.3f, 0.45f);
    drawCloud(0.0f + cloudX, 0.71f, 1.0f, 0.25f, 0.25f, 0.4f);
    drawCloud(1.5f + cloudX, 0.75f, 1.2f, 0.4f, 0.4f, 0.55f);

//River
    glColor3f(0.02f, 0.05f, 0.1f);
glBegin(GL_POLYGON);
    glVertex2f(-2.5f, -0.3f);
    glVertex2f(2.5f, -0.1f);
    glVertex2f(2.5f, 0.3f);
    glVertex2f(-2.5f, 0.1f);
glEnd();

    // 4.5 Path
    glColor3f(0.2f, 0.15f, 0.1f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -0.6f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(2.5f, -0.1f);
        glVertex2f(-2.5f, -0.3f);
    glEnd();

    // 5. Ground
    glColor3f(0.1f, 0.3f, 0.1f);
    glBegin(GL_POLYGON);
        glVertex2f(-2.5f, -1.0f);
        glVertex2f(2.5f, -1.0f);
        glVertex2f(2.5f, -0.15f);
        glVertex2f(-2.5f, -0.6f);
    glEnd();

    //Objects
    drawBigHouse1(0.0f, 0.40f, 0.50f);
    drawBigHouse1(-0.55f, 0.40f, 0.50f);
    drawBigHouse2(-0.25f, 0.40f, 0.5f);
    drawBigHouse1(0.7f, 0.40f, 0.30f);
    drawBigHouse2(1.4f, 0.40f, 0.3f);

    drawPalmTree(-1.7f, 0.20f, 1.0f);
    drawPalmTree(-1.25f, 0.23f, 1.0f);
    drawPalmTree(-0.85f, 0.21f, 1.0f);

    drawPineTree(0.25f, 0.25f, 1.0f);
    drawPineTree(0.45f, 0.27f, 1.0f);
    drawPineTree(0.65f, 0.26f, 1.0f);
    drawRoundTree(0.95f, 0.26f, 1.0f);
    drawRoundTree(1.15f, 0.28f, 1.0f);
    drawRoundTree(1.35f, 0.27f, 1.0f);
    drawBushTree(1.6f, 0.28f, 0.80f);
    drawBushTree(1.8f, 0.30f, 0.80f);
    drawBushTree(1.95f, 0.29f, 0.8f);

    // Boat
    glColor3f(0.05f, 0.05f, 0.05f);
    drawBoat(-1.2, 0.18f, 2.0);

    //Villagers
drawPerson(-0.4f, 0.28f, 0.5f, 0.25f, 0.05f, 0.05f);
drawPerson(-0.6f, 0.3f, 0.5f, 0.1f, 0.2f, 0.1f);
drawPerson(1.47f, 0.4f, 0.3f, 0.2f, 0.1f, 0.05f);
drawPerson(0.85f, 0.32f, 0.45f, 0.15f, 0.05f, 0.2f);

// Walking
float scale1 = 1.0f - ((pathWalkerX + 2.5f) / 5.0f) * 0.4f;
float y1 = -0.45f + ((pathWalkerX + 2.5f) / 5.0f) * 0.33f;
drawPerson(pathWalkerX, y1, scale1, 0.1f, 0.2f, 0.4f);


//Cloth Shop
    drawClothShop(1.1f, -0.9f, 1.0f);
    drawPerson(0.95f, -1.02f, 0.75f, 0.1f, 0.1f, 0.3f);
    drawPerson(1.25f, -1.0f, 0.72f, 0.2f, 0.1f, 0.1f);
//Tea Shop
    drawTeaShopOpen(1.45f, -0.6f, 1.1f);
    drawPerson(1.45f, -0.65f, 0.6f, 0.05f, 0.2f, 0.05f);
    drawPerson(1.55f, -0.66f, 0.6f, 0.25f, 0.05f, 0.05f);
    drawPerson(1.39f, -0.64f, 0.55f, 0.0f, 0.15f, 0.25f);
    drawPerson(1.70f, -0.67f, 0.62f, 0.25f, 0.1f, 0.0f);
    drawPerson(1.8f, -0.66f, 0.65f, 0.15f, 0.0f, 0.2f);

// Fire
if (isFireRunning)
{

    drawFirePlace(-1.2f, -0.75f, 1.0f);
    drawPerson(-1.05f, -0.82f, 0.9f, 0.15f, 0.05f, 0.15f);
    drawPerson(-1.40f, -0.80f, 0.8f, 0.0f, 0.15f, 0.15f);
    drawPerson(-1.20f, -0.85f, 0.65f, 0.25f, 0.15f, 0.05f);
    drawPerson(-1.25f, -0.85f, 0.65f, 0.9f, 0.14f, 0.3f);

    // 3. Glow
    glEnable(GL_BLEND);
    glColor4f(1.0f, 0.5f, 0.0f, 0.2f);
    drawCircle(-1.2f, -0.75f, 0.3f);
    glDisable(GL_BLEND);
}

// VAN
// 1. Draw the Van
drawPerson(-0.5f, -0.75f, 0.99f, 0.2f, 0.6f, 0.8f);
drawVan(-0.5f, -0.75f, 1.2f);
drawPerson(-0.4f, -0.9f, 0.9f, 0.15f, 0.05f, 0.2f);
drawPerson(-0.3f, -0.9f, 0.99f, 0.25f, 0.1f, 0.05f);

//Pitha
drawPerson(0.5f, -0.5f, 1.0f, 1.0f, 0.99f, 2.9f);
drawPithaVan(0.5f, -0.5f, 1.2f);
// Steam
glEnable(GL_BLEND);
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
glColor4f(1.0f, 1.0f, 1.0f, 0.25f);
drawCircle(0.5f - 0.1f, -0.35f, 0.03f);
drawCircle(0.5f - 0.08f, -0.32f, 0.02f);
drawCircle(0.5f - 0.12f, -0.29f, 0.015f);
glDisable(GL_BLEND);

drawPerson(0.35f, -0.68f, 0.9f, 0.25f, 0.05f, 0.05f);
drawPerson(0.75f, -0.70f, 0.9f, 0.05f, 0.25f, 0.05f);
drawPerson(0.15f, -0.65f, 0.9f, 0.0f, 0.1f, 0.25f);
drawPerson(0.42f, -0.72f, 0.8f, 0.2f, 0.2f, 0.25f);

if (showFireflies)
{
        glEnable(GL_BLEND); // Enable transparency
        glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);

        for (int i = 0; i < 50; i++)
        {
            // Outer glow
            glColor4f(1.0f, 1.0f, 0.0f, fireflyAlpha[i] * 0.3f);
            drawCircle(fireflyX[i], fireflyY[i], fireflySize[i]);

            // bright middle
            glColor4f(1.0f, 1.0f, 0.8f, fireflyAlpha[i]);
            drawCircle(fireflyX[i], fireflyY[i], 0.005f);
        }
        glDisable(GL_BLEND);
}

    glColor3f(1.0f, 1.0f, 1.0f);
    drawText("Press 'H' for Help", -1.9f, 0.9f);

    // Menu Draw
    if (showHelpMenu)
    {
        drawFullMenu();
    }

    glColor3f(0.0f, 0.0f, 0.0f);
    for(int i = 0; i < 5; i++)
    {
        float bx = birdX + (i * 0.2f);
        float by = 0.65f + (sin(bx * 2) * 0.05f);
        glBegin(GL_LINE_STRIP); glVertex2f(bx, by); glVertex2f(bx + 0.04f, by - 0.02f); glVertex2f(bx + 0.08f, by); glEnd();
    }

    glutSwapBuffers();
}


// ROUTER FUNCTION
void display()
{
    if (displayState == 0) display1();
    else if (displayState == 1) display2();
    else if (displayState == 2) display3();
    else if (displayState == 3) display4();
}

// KEYBOARD HANDLING
void keyboard(unsigned char key, int x, int y)
{
    // Tea Shop
    if (key == 'o' || key == 'O') isShopOpen = true;
    else if (key == 'c' || key == 'C') isShopOpen = false;

    // Cloth Shop
    else if (key == 'k' || key == 'K') isClothShopOpen = true;
    else if (key == 'l' || key == 'L') isClothShopOpen = false;

    // Toggle
    else if (key == ' ') isWalking = !isWalking;        // Toggle Walking
    else if (key == 'f' || key == 'F') isFireRunning = !isFireRunning; // Night Fire
    else if (key == 'g' || key == 'G') showFireflies = !showFireflies; // Night Fireflies
    else if (key == 'h' || key == 'H') showHelpMenu = !showHelpMenu;   // Help UI

    // Forward And Backward
    if (key == 'n' || key == 'N')
    {
        displayState = (displayState + 1) % 4;
        if (displayState == 0)      { currentSunX = 0.0f;  currentSunY = 0.75f; }
        else if (displayState == 1) { currentSunX = 0.5f;  currentSunY = 0.85f; }
        else if (displayState == 2) { currentSunX = 1.3f;  currentSunY = 0.60f; }
        else if (displayState == 3) { currentSunX = 1.5f;  currentSunY = 0.80f; }
    }
    else if (key == 'p' || key == 'P')
    {
        displayState--;
        if (displayState < 0) displayState = 3;
        if (displayState == 0)      { currentSunX = 0.0f;  currentSunY = 0.75f; }
        else if (displayState == 1) { currentSunX = 0.5f;  currentSunY = 0.85f; }
        else if (displayState == 2) { currentSunX = 1.3f;  currentSunY = 0.60f; }
        else if (displayState == 3) { currentSunX = 1.5f;  currentSunY = 0.80f; } // FIXED Positive 1.5
    }

    // Tell OpenGL to redraw the screen immediately after the key press
    glutPostRedisplay();
}

void update(int value)
{
    boatX += 0.004f; if (boatX > 2.5f) boatX = -2.5f;
    birdX += 0.007f; if (birdX > 2.5f) birdX = -2.5f;
    // Cloud
    cloudX += 0.001f;
    if (cloudX > 2.5f) cloudX = -2.5f;
    // Seller walk
    if (isWalking)
        {
        sellerX += 0.004f;
        if (sellerX > 2.5f) sellerX = -2.5f;

        pathWalkerX += 0.004f;
        if (pathWalkerX > 2.5f) pathWalkerX = -2.5f;
        }

    if (showFireflies)
     {
        for (int i = 0; i < 50; i++)
        {
            // 1. Twinkle
            fireflyAlpha[i] += (rand() % 10 - 5) * 0.01f;
            if (fireflyAlpha[i] > 1.0f) fireflyAlpha[i] = 1.0f;
            if (fireflyAlpha[i] < 0.2f) fireflyAlpha[i] = 0.2f;
            // 2. Pulse (Change glow size)
            fireflySize[i] += (rand() % 10 - 5) * 0.0005f;
            if (fireflySize[i] > 0.05f) fireflySize[i] = 0.05f;
            if (fireflySize[i] < 0.01f) fireflySize[i] = 0.01f;
            // 3. Move
            fireflyX[i] += (rand() % 3 - 1) * 0.002f;
            fireflyY[i] += (rand() % 3 - 1) * 0.002f;
        }
    }
    if (displayState == 0)
    { // DISPLAY 1: Morning to Noon
        currentSunX += 0.00050f;
        currentSunY += 0.00010f;
    }
    else if (displayState == 1)
    { // DISPLAY 2: Noon to Sunset Start
        currentSunX += 0.00080f;
        currentSunY -= 0.00025f;
    }
    if (displayState == 2)
    { // DISPLAY 3: Sunset
        currentSunX += 0.0002f;

        if (currentSunY > -0.5f)
        {
            currentSunY -= 0.00035f;
        }
    }
    else if (displayState == 3)
    { // DISPLAY 4: Moon (16 Seconds)

        if (currentSunX < 2.5f)
        {
            currentSunX += 0.0008f; // Very slow
        }
    }

    glutPostRedisplay();
    glutTimerFunc(16, update, 0);
}

void reshape(GLsizei w, GLsizei h)
{
    glViewport(0, 0, w, h);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    float aspect = (float)w / (float)h;
    gluOrtho2D(-1.0 * aspect, 1.0 * aspect, -1.0, 1.0);
    glMatrixMode(GL_MODELVIEW);
}

void autoSceneTimer(int value) {
    displayState = (displayState + 1) % 4;

    // Reset starting points for each scene animation
    if (displayState == 0) { currentSunX = 0.0f; currentSunY = 0.75f; }
    else if (displayState == 1) { currentSunX = 0.5f; currentSunY = 0.85f; }
    else if (displayState == 2) { currentSunX = 1.3f; currentSunY = 0.6f; }
    else if (displayState == 3) { // Scene 4
    currentSunX = 1.5f; // original X
    currentSunY = 0.8f; // original Y
}

    glutPostRedisplay();
    glutTimerFunc(16000, autoSceneTimer, 0);
}

int main(int argc, char** argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(1280, 720);
    glutCreateWindow("A Day in Winter: Life in a Rural Bangladeshi Village ");
    HWND hwnd = FindWindowA(NULL, "A Day in Winter: Life in a Rural Bangladeshi Village ");
    ShowWindow(hwnd, SW_SHOWMAXIMIZED);

for (int i = 0; i < 50; i++)
    {
    // Randomly place them across the screen (-2.0 to 2.0)
    fireflyX[i] = ((float)rand() / RAND_MAX) * 4.0f - 2.0f;
    fireflyY[i] = ((float)rand() / RAND_MAX) * 2.0f - 1.0f;
    // Give them a random starting brightness and glow size
    fireflyAlpha[i] = (float)rand() / RAND_MAX;
    fireflySize[i] = 0.01f + ((float)rand() / RAND_MAX) * 0.03f;
    }

    glutDisplayFunc(display);
    glutReshapeFunc(reshape);
    glutKeyboardFunc(keyboard);
    glutTimerFunc(0, update, 0);
    initGL();
    glutTimerFunc(16000, autoSceneTimer, 0);
    glutMainLoop();
    return 0;
}
