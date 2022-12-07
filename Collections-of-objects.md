# Arrays
An array is probably the simplest way to group objects. It's generally a bit faster than a List, but that only really matters if we have a ton of lists/arrays. Arrays can only have a set size (amount of objects it can hold), that is usually hardcoded or assigned at runtime. You should use Arrays if you know exactly how many things you need to hold. You can create an empty array and fill it later. 


# Lists
Lists are more flexible than arrays, the size can be changed dynamically at any point. A List is basically just extra code on top of an array, so it performs a little slower. You should use a list if you're unsure how many things you need it to hold, or if that number changes. You can specify a "capacity" for a list, which will make it perform almost exactly like an Array. Usually, you have to manually fill a list or create a method to do so, it can't be empty.

# Object Pools
Coming soon...

more reading: https://hub.packtpub.com/arrays-lists-dictionaries-unity-3d-game-development/