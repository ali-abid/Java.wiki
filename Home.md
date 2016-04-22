#Static
## Static instance variable
* keyword "static"
* Memory efficient  
* Refer to common properties of all objects.  

###Example
Suppose in college 1000 students are studying each student has unique ID but common college name. For 1000 objects we do not need to repeat common things again and again. So in this case we can use "static" instance variable. This variable only get memory once in class area at the time of class loading.

[Static Variable Example](https://github.com/ali-abid/Java/blob/master/staticVariable.java)

![](http://www.javatpoint.com/images/staticvariable.JPG)

## Static method
* Static method can be invoked without the need for creation an instance of a class.  
* Static method can access static data member and can change the value of it.  
* Static method belong to the class rather than object of the class.  

#### Example
[Static Method Example](https://github.com/ali-abid/Java/blob/master/staticMethod.java)

## Restrictions in static method. 
* Static method can not use non static data members or call non-static methods directly.  
* this and super can not use in static context.

### Example

[Static Method Restrictions](https://github.com/ali-abid/Java/blob/master/restrictionStatic.java)