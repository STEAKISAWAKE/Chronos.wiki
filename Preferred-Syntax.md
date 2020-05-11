## Class Syntax
```
class ClassName : public DerivedClass
{

public:
    ClassName();
    ClassName(int foo);

public:
    float bar;
    std::string extraInfo;

public:
    void DoSomthing();

protected:
    float bar;

proctected:
    void DoSomethingElse();

private:
    float foobar;

private:
    float DoSomthingElseElse();

}
```

Spreading out code at least to me, improves code visibility and simplicity.
