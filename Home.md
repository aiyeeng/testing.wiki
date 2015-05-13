Welcome to the testing wiki!
import processing.core.*; 
import processing.data.*; 
import processing.event.*; 
import processing.opengl.*; 

import java.util.HashMap; 
import java.util.ArrayList; 
import java.io.File; 
import java.io.BufferedReader; 
import java.io.PrintWriter; 
import java.io.InputStream; 
import java.io.OutputStream; 
import java.io.IOException; 

public class FORposter extends PApplet {

PImage photo;
float max_distance;

public void setup(){
size(1488, 1052);
photo = loadImage("pLAND.jpg");
smooth(); 
noStroke();
max_distance = dist(0, 0, width, height);
}

public void draw(){
background(photo);

for(int i = 0; i <= width; i += 10) {
for(int j = 0; j <= height; j += 10) {
float size = dist(mouseX, mouseY, i, j);
size = size/max_distance * 66;
ellipse(i, j, size, size);  
  }
 }
}

//void mousePressed() {
//
//
//noStroke();
//ellipse(mouseX, mouseY, 10, 10);
//image(photo, 0, 0);
//  }
  static public void main(String[] passedArgs) {
    String[] appletArgs = new String[] { "FORposter" };
    if (passedArgs != null) {
      PApplet.main(concat(appletArgs, passedArgs));
    } else {
      PApplet.main(appletArgs);
    }
  }
}
