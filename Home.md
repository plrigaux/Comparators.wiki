# Purpose

This is a library that provide different type of comparators. 

# History

This project started with the idea do create a version of a "Natural Comparator" that can be 
configured according to different needs or contexts. During the development other types of comparators came up
and I decided to implemented them as well.

# Comparators

For now, here the implemented comparators.

* [Natural Order Comparator](Natural Order Comparator): A configurable comparator that sort strings with 
numerical component in the natural order.

* [Insensitive Comparator](Insensitive Comparator): Comparators that handle different insensitive strategies.

* [Other Comparators](Other Comparators): Other trivial comparators.


#Philosophy

The philosophy behind this library is the following.

## Immutability

In [Effective Java](http://www.amazon.com/exec/obidos/ASIN/0321356683/ref=nosim/javapractices-20), Joshua Bloch makes this compelling recommendation :
> "Classes should be immutable unless there's a very good reason to make them mutable....If a class cannot be made immutable, limit its mutability as much as possible."

The created comparators are immutable, in other word unchangeable. The advantages are: 

* Simple to construct, test, and use.
* Automatically thread-safe and have no synchronization issues.
* Safe for use by untrusted libraries.

