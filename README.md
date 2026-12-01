#ifndef NAME_H
#define Name_H
using namespace std;

Class Name{
private:
char* FirstName{};
char MiddleName{};
char* LastName{};

int mylength(char * str);
void mycopy(char*, const char*)

 public:
 Name();
 Name(char* f,char m, char* l);
 Name(const Name&);
 ~Name();
 void print()const;

#endif
};


#ifndef TITLENAME_H
#define TITLENAME_H

#include "Name.h"

class TitleName : public Name {
private:
    char* title;

    int mylength(char str);
    int mycopy(const char*,const char*);
public:
    TitleName(const char* t, const char* f, char m, const char* l);
    TitleName(const TitleName& obj);
    ~TitleName();
    void setTitle(const char* t);
    void print() const;
};

#endif



#ifndef FULLNAME_H
#define FULLNAME_H

#include "TitleName.h"

class FullName : public TitleName {
private:
    char* honour;

public:
    FullName(const char* t, const char* f, char m, const char* l, const char* h);
    FullName(const FullName& obj);
    ~FullName();
    void setHonour(const char* h);
    void print() const;
};

#endif



I just write .h files for simply so in previous problem .cpp is available


#include"Dynamicarray.h"
using namespace std;
int main(){
    Name * nameArray[3];
    nameArray[0]=new Name{"Certified",'F',"Programming"};
    nameArray[1]=new TitleName{"Mr","Certified",'F',"Programming"};
    nameArray[2]=new FullName{"Mr","Certified",'F',"Programming","Failed"};

    for(int i{};i<3;++i){
        nameArray[i]->print();

    }
    return 0;

}

Output


First Name: Certified
Middle Name: F
Last Name: Programming

First Name: Certified
Middle Name: F
Last Name: Programming

First Name: Certified
Middle Name: F
Last Name: Programming

in this code no use of vitual so loop give three times name print, both Title and FullName will not run , because Nmae contains 
Name class Pointer



Problem 5,

if we just correct logical error in problem 4 so we just create object for every require class , we will call

#include "Dynamicarray.h"
using namespace std;

int main() {

    Name* nameArray[3];
//Name class print run here
    nameArray[0] =
        new Name{"Certified", 'F', "Programming"};


below we create separetly for TitleName then call it
    TitleName* obj1 =
        new TitleName{"Mr", "Certified", 'F', "Programming"};


below we create separetly for FullName then call it

    FullName* obj2 =
        new FullName{"Mr", "Certified", 'F',
                     "Programming", "Failed"};

                     
 give obj1,2 to the nameArray
 
    nameArray[1] = obj1;
    nameArray[2] = obj2;


call print functions for all

    nameArray[0]->print();
    obj1->print();
    obj2->print();


delete array and objects so that we can save from momory leak
    delete nameArray[0];
    delete obj1;
    delete obj2;

    return 0;
}




