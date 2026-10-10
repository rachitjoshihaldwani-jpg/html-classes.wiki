# Introduction to HTML Classes

[HTML Classes](https://www.tpointtech.com/html-classes) are used to assign the same class name to one or more HTML elements. They help developers group elements and apply common styles or behaviors to them. Classes are especially useful when multiple elements on a webpage need a consistent design.

In HTML, the class attribute is used to define a class name. CSS can then target that class to style the associated elements. JavaScript can also use class names to select and manipulate elements dynamically.

**What Is an HTML Class?**

An HTML class is an attribute that identifies a group of HTML elements. Multiple elements can share the same class, allowing developers to apply the same CSS rules to all of them.

**Syntax of HTML Classes**

<element class="classname">Content</element>

Here:

element represents an HTML element, such as a paragraph or heading.

class is the HTML attribute used to assign a class.

classname is the name given to the class.

Content is the information displayed inside the element.

**Example of HTML Classes**

The following example demonstrates how to use a class to style multiple paragraphs.

<!DOCTYPE html>
<html>
<head>
    <title>HTML Classes Example</title>
    <style>
        .highlight {
            color: blue;
            font-size: 20px;
        }
    </style>
</head>
<body>
    <h1>HTML Classes</h1>

    <p class="highlight">
        This paragraph uses the highlight class.
    </p>

    <p class="highlight">
        This paragraph uses the same class.
    </p>

    <p>
        This paragraph has no class.
    </p>
</body>
</html>

Output explanation: Both paragraphs with the highlight class appear in blue with a font size of 20 pixels. The third paragraph retains its default styling because it does not use that class.

**How to Use HTML Classes in CSS**

CSS uses a dot (.) followed by the class name to select elements belonging to a class.

For example:

<style>
    .box {
        background-color: lightyellow;
        padding: 15px;
        border: 1px solid black;
    }
</style>

<div class="box">First box</div>
<div class="box">Second box</div>

In this example, both <div> elements receive the same background color, padding, and border.

Using Multiple Classes in HTML

An HTML element can have more than one class. Separate the class names with spaces.

Example:

<style>
    .text {
        font-size: 18px;
    }

    .red {
        color: red;
    }
</style>

<p class="text red">
    This text is large and red.
</p>

Here, the paragraph uses both the text and red classes. It inherits the styles defined by both classes.

**Advantages of HTML Classes**

HTML classes offer several benefits:

Reusable styling: Apply the same CSS rules to multiple elements.

Consistent design: Maintain a uniform appearance throughout a website.

Easy maintenance: Update one CSS class to change the appearance of every element using it.

Cleaner code: Reduce the need to repeat identical styling rules.

JavaScript integration: Select groups of elements for interactive features.

**Important Rules for HTML Classes**

Class names are case-sensitive in HTML and CSS matching.

Class names should be meaningful and descriptive.

Use spaces to assign multiple classes to an element.

Do not include the dot (.) when writing a class name in the HTML attribute.

Use a dot before the class name in a CSS selector.

Class names should not contain spaces within a single class name; spaces separate multiple classes.

**Conclusion**

HTML classes are an essential part of web development because they make it easier to organize elements and apply reusable CSS styles. By understanding class attributes, CSS class selectors, and multiple classes, beginners can create more consistent and maintainable webpages.

