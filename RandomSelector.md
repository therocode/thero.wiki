# RandomSelector

View the [code](https://github.com/therocode/thero/blob/master/include/thero/randomselector.hpp) in the repository

## Purpose

Picking outcomes at random is not an uncommon task in coding. Often this is done using rand() and modulo even though this method has [flaws](http://stackoverflow.com/a/10984975/2164642). It also often involves explicit control structures such as if-else chains which in some cases become nested too. These are a source of bugs. This class provides a declarative way of doing the same thing. The outcomes can be weighted as well, to further reduce the complexity.

Note that this class by default uses seeding from std::random_device and uses std::mt19937 as the random engine. Both of these can be customised if needed.

## Usage

The class is templated and works on a single type at a time. Let's start by making an alias to use for ints.

```cpp
//As seen, a custom random engine is optionally provided
using IntSelector = th::RandomSelector<int32_t/*, CustomRandomEngine*/>;
```

Now we can create instances and use them to get a random integer from a selection. The following returns the values uniformly distributed with a randomly picked seed.

```cpp
IntSelector intSelection({1, 4, 7});
auto number = intSelection.get(); //might produce 1, 4 or 7;

number = IntSelection({7, 2, -1}).get(); //inline usage can be handy
```

This usage can be further configured as follows.

```cpp
//uses custom seed 45 and will always give the same value
auto seededNumber = IntSelection({3, 6, 8}, 45);

//these weights are relative to each other,
//so in this line 3 is four times as likely to be choosen over 1
auto weightedNumber = IntSelection({{3, 4.0f}, {6, 2.0f}, {1, 1.0f}});

//seeds and weights can of course be both provided simultaneously
auto probably100 = IntSelection({{1, 0.01f}, {100, 2000.0f}}, 42);
```

It is possible to alter the selection object

```cpp
IntSelection numberPool({5, 7, 10, 11});

//add more entries...
numberPool.add(5/*, optionalWeight*/)l

//...combine with another pool..
numberPool = numberPool.combineWith(IntSelection({1, 100}));

//...and fetch a random item, removing it from the selector in the process
auto fetched = numberPool.pop();

//Sometimes looping through all items is handy
while(!numberPool.empty())
    auto selected = numberPool.pop();
```

Usage inspiration:

```cpp
enum Loot { SWORD, BOOMERANG, DAGGER };
using LootSelector = th::RandomSelector<Loot>;

Weapon droppedWeapon = LootSelector({{SWORD, 1.0f}, {BOOMERANG, 0.5f}, {DAGGER, 2.0f}}).get();

using BoolSelector = th::RandomSelector<bool>;

bool makeDecision = BoolSelector({true, false}).get();
```