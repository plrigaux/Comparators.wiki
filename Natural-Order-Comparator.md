<h1 class="gh-header-title instapaper_title">Natural Comparator</h1>

# Introduction


This Java library performs "Natural Order" comparisons of strings in Java.

It was inspired by the work of : 

* Pierre-Luc Paour <https://github.com/paour/natorder>
* David Koelle <http://www.davekoelle.com/alphanum.html>
* Martin Pool <https://github.com/sourcefrog/natsort>

This [article](http://blog.codinghorror.com/sorting-for-humans-natural-sort-order/) by Jeff Atwood on Coding Horror explains the problematic of the need of a natural ordering library.


# Description

As humans we sort strings differently than computers. This library helps to sort string in natural order. The natural order is the way humans would sort elements contrary as the default computer sorting order which follow the _unnatural_ ASCII order.

We call it "natural order" because it is how a human being would sort normally string, as opposed to the unnatural "ascii-betical" sorting that computers do by default. For example in "natural order" the file "image9.jpg" before "image10.jpg" or software version strings "1.2.10.5" is considered greater than "1.2.9.1".

See table below for the difference between the "ASCII Order" and the "Natural Order".

|ASCII Order   | Natural Order   |
|--------------|-----------------|
|     z101.doc |     z101.doc    |
|     z4.doc   |     z4.doc      |
|     z102.doc |     z102.doc    |
|     z5.doc   |     z5.doc      |
|     z1.doc   |     z1.doc      |
|     z11.doc  |     z11.doc     |
|     z6.doc   |     z6.doc      |
|     z2.doc   |     z2.doc      |
|     z12.doc  |     z12.doc     |


It's easy to find on the Web different algorithms to compare in "Natural Order", but I wanted to have a solution that encompass different use cases, such as :
 
* skip whitespace
* skip leading zeros 
* define an order when the string are equivalent `Example: 4-05 < 4-050`
* I18n
* ...

## Example
 
```java
Comparator<Charsequece> comparator = NaturalComparator.getComparator();

String[] array = {"z101.doc", "z4.doc", "z102.doc"};

Arrays.sort(array, comparator);

// Gives: "z4.doc", "z101.doc", "z102.doc"

```

# Numbers

The comparator compares numbers in the natural form order. Basically the order that we learned at school and we are used to.

```java
 "0" < "1" < "3" < "10" < "23" < "134" < "12345463456347234534565345345643643647476347"
```

Unlike some one liner scripts, the comparator doesn't transform the numeric string into a numeric value. 
This provides two benefits, which are:

1. Allowing numbers beyond the limits of the language native numeric type.
1. Increasing processing performance. 

## Primary
```java
Comparator<CharSequence> comp =  NaturalComparator.primary()
```

The library extract, according to chosen modifiers (see below), the number from the string and compare _only_ its numeric value. It treats leading zeros and whitespaces as non significant.
	


Example:
```java
"Doc 5.doc" == "Doc5.doc" == "Doc05.doc" < "Doc05.2.doc" == "Doc05.02.doc"
```
## Secondary
```java
Comparator<CharSequence> comp =  NaturalComparator.secondary()
```
Same as `primary()` with the exception that it looks at leading and trailing whitespaces and  zeros around numbers to differentiate them.

Example:
```java
"Doc5.doc" < "Doc 5.doc" < "Doc05.doc" < "Doc05.2.doc" < "Doc05.02.doc"
```
As you know the leading and tailing zeros (after the decimal point) have no numerical significance, but it may have an aesthetic one. Choosing `secondary()` a can be useful is you want to sort in a definitive order similar string number, like comparing software versions.

## Negative numbers
```java
Comparator<CharSequence> comp =  NaturalComparator.primary().negative()
```

The comparator handles strings representing negative numbers. Which means concretely that it 
considers that "-10" is smaller than "-1".

It considers string as negative number only if: 

1. an __hyphen__ ('-') is ahead a digit AND 
1. if the hyphen:
   1. is at the begin of the string OR
   1. there is a whitespace before the hyphen. 

If those conditions aren't met, we can consider the hyphen as a mere separator, as in `"Something-45"` or `"123-456"`. 

Example:
```java
"-456" < "-43" < "-3" < "3" < "test -467" < "test 467"
```

## Decimal numbers
```java
Comparator<CharSequence> comp =  NaturalComparator.primary().decimal()
```
The comparator also takes care of the number decimal part. It handles the portion after the __dot__ '.' as decimal. 

Example:
```java
"0.3" < "0.33" < "3.456456345634563423467" < "10" 
```
If `decimal()` modifier is not chosen, it the __dot__ as a mere separator.

_Note:_ If `primary()` is chosen, the comparator ignores trailing zeros. This is not the case if `secondary()` mode is chosen.

## Real numbers
```java
Comparator<CharSequence> comp = NaturalComparator.primary().real()
//equivalent to
Comparator<CharSequence> comp = NaturalComparator.primary().decimal().negative()
```
If you want to handle real numbers representations you can use both together `decimal()` with `negative()` or use only the `real()` modifier.

Example:
```java
"-123" < "-12" < "-1.1532456" < "-1.15" < "-1.1" < "-1" < "-0.99999999999" < "-0.99" < "-0.15" < "-0.1" < "0" < "0.1" < "0.15" < "1" < "1.1" < "1.15" < "11.1" < "11.67" < "11.6756745674" < "11.68" < "12" < "123"
```

#Character handling modifier

## Space handling

The comparator has different ways to handle whitespaces. See below for the description of allowed modifiers. 

__Note:__ we use the same whitespace definition as Guava which refer to the latest Unicode standard, as illustrated [here](http://unicode.org/cldr/utility/list-unicodeset.jsp?a=%5Cp%7Bwhitespace%7D). This is not the same definition used by Java APIs.

### Space insensitive

The comparator doesn't take in account any whitespaces in the string.


### Space repetition insensitive

The comparator collapse series of continuous white spaces and treat then as one space.

### Space trimming

The comparator can ignore white spaces at the beginning with `leftTrim()`, at the end with `rightTrim()` or at both ends of the string with `trim()`.

```java
Comparator<CharSequence> comp = NaturalComparator.primary().leftTrim()

//Gives: "Doc5.doc" == "  Doc5.doc"
```

```java
Comparator<CharSequence> comp = NaturalComparator.primary().rightTrim()

//Gives: "Doc5.doc" == "Doc5.doc    "
```

```java
Comparator<CharSequence> comp = NaturalComparator.primary().trim()

//Gives: "Doc5.doc" == "  Doc5.doc    "
```

## Custom comparator

### Internationalization (I18n)
The comparator can be adjusted to compare compare strings lexicographically, according to a specific locale.


The Collator class performs locale-sensitive String comparison. You use this class to build searching and sorting routines for natural language text.

### Case insensitive

The comparator can be adjusted to compare strings ignoring case difference.

Note that this method does not take locale into account, and will result in an unsatisfactory ordering for certain locale. The java.text package provides collators to allow locale-sensitive ordering.




# Summary

Here list of summaries



## Base Factories
<table>
<tr><th>Case<th>Description<th>Example

<tr><td>primary()
<td>Look only at the number numeric value. Treat leading and trailing zeros as non significant.
<td>
<code>"Doc&nbsp;5.doc"&nbsp;=&nbsp;"Doc5.doc"</code><br>
<code>"Doc&nbsp;5.doc"&nbsp;=&nbsp;"Doc05.doc"</code><br>
<code>"Doc&nbsp;5.doc"&nbsp;&lt;&nbsp;"Doc05.2.doc"</code><br>

<tr><td>secondary()
<td>If the string are <i>PRIMARY</i> equal, the comparator looks white spaces and leading and trailing zeros around numbers to differentiate them.<br>
<br>
This a can be useful is you want to sort in a definitive order similar string.
<td>
<code>"Doc&nbsp;5.doc"&nbsp;&gt;&nbsp;"Doc5.doc"</code><br>
<code>"Doc&nbsp;5.doc"&nbsp;&lt;&nbsp;"Doc05.doc"</code><br>
<code>"Doc&nbsp;5.doc"&nbsp;&lt;&nbsp;"Doc05.2.doc""</code><br>
</table>

##Modifiers
<table>
<tr><td>LTRIM
<td>Ignore leading white spaces at the beginning and the end of the string.
<td> 
<code>"Doc5.doc"&nbsp;=&nbsp;"&nbsp;&nbsp;&nbsp;Doc5.doc"</code><br>

<tr><td>RTRIM
<td>Ignore trailing white spaces at the beginning and the end of the string.
<td> <code>"Doc5.doc"&nbsp;=&nbsp;"Doc5.doc&nbsp;&nbsp;&nbsp;&nbsp;"</code><br>

<tr><td>TRIM
<td>Ignore leading and trailing white spaces at the beginning and the end of the string. 
<br><br>
<i>Note</i>: Combination of LTRIM and RTRIM
<td>
<code>"Doc5.doc"&nbsp;=&nbsp;"&nbsp;&nbsp;Doc5.doc&nbsp;&nbsp;&nbsp;&nbsp;"</code><br>

<tr><td>negative()
<td>Treat the hyphen before the number as negative.
<td>
<code>"-5"&nbsp;&lt;&nbsp;"-4"</code><br>

<tr><td>RATIONAL_NUMBER
<td>Handle the portion after the dot "." as decimal.
<td>
<code>"10.4"&nbsp;&lt;&nbsp;"10.45"</code><br>

<tr><td>REAL_NUMBER
<td>Combination of the NEGATIVE_NUMBER and RATIONAL_NUMBER flag.
<td>
<code>"-10.4"&nbsp;&gt;&nbsp;"-10.45"</code><br>

<tr><td>SPACE_INSENSITVE
<td>Ignore  white spaces in string.
<td><code>"abc"	= " a b&nbsp;&nbsp;c "</code><br>
		<code>"  \n   abc  \n"	= " a b   c "</code><br>

<tr><td>SPACE_REPETITION_INSENSITVE	
<td> Ignore  white spaces repetition in string.
<td><code>"ab c"	= "ab   c"</code><br>
<code>"abc"	!= "ab   c"</code><br>
</table>
