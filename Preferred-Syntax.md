## Class Syntax
```
class ClassName : public DerivedClass
{

// Constructors
public:
    ClassName();
    ClassName(int foo);


// Variables
public:
    float bar;
    std::string extraInfo;


// Methods
public:
    void DoSomthing();


// Variables
protected:
    float bar;


// Methods
proctected:
    void DoSomethingElse();


// Variables
private:
    float foobar;


// Methods
private:
    float DoSomthingElseElse();

}
```

Spreading out code at least to me, improves code visibility and simplicity.
