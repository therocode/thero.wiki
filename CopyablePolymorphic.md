# CopyablePolymorphic

## Purpose

With polymorphic types you often want to store them as the base class, to for example, fit them all in the same container. This lets you call virtual methods which works fine. However, deep-copying these objects when represented as the base class is a problem. One solution is to create a member function for cloning the instance which is virtual, but this is horrible to maintain and clumsy to use. This class template aims to solve this exact problem by acting as a wrapper around a polymorphic object to allow the use of the native copy constructing/assignment abilities of the object

## Usage

Since this deals with polymorphism, let us first define some polymorphic types

```
class Animal
{
};

class Monkey : public Animal
{
}

class Giraffe : public Animal
{
}
```