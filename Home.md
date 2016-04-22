# Static
## Static instance variable
* keyword "static"
* Memory efficient  
* Refer to common properties of all objects.  

###Example
Suppose in college 1000 students are studying each student has unique ID but common college name. For 1000 objects we do not need to repeat common things again and again. So in this case we can use "static" instance variable. This variable only get memory once in class area at the time of class loading.
class studentDataBase{
 int ID;
static String college = "xyz";

studentDataBase(int i){
    ID = i;
}

void display(){System.out.println(ID+ " " +college);}

public static void main(String args[]){
  studentDataBase s1 = new studentDataBase(1);
  studentDataBase s2 = new studentDataBase(2);
  studentDataBase s3 = new studentDataBase(3);
  studentDataBase s4 = new studentDataBase(4);
  studentDataBase s5 = new studentDataBase(5);
  studentDataBase s6 = new studentDataBase(6);
  studentDataBase s7 = new studentDataBase(7);

  s1.display();
s2.display();
s3.display();
s4.display();
s5.display();
s6.display();
s7.display();
}
}
![](http://www.javatpoint.com/images/staticvariable.JPG)