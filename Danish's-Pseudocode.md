## Classes:
**Book:** (base class for BookCopy)
* ISBN
* Title
* Author
* Publisher
* Quantity on hand
* Wholesale Cost
* Retail Price

**BookCopy** (inherits from book)
* Date Added (object of type Date)

**Date**
* Day
* Hour
* Minute

## Storage files:
There should be two binary files used as the database. The first one contains a list of all objects of type Book, and the associated information such as the isbn, cost, quantity etc.

**Book.txt:**

`isbn, author, publisher, wholesale_cost, retail_price, quantity`

`isbn, author, publisher, wholesale_cost, retail_price, quantity`

`isbn, author, publisher, wholesale_cost, retail_price, quantity`

and so on. 


The second binary file should contain a list of BookCopy objects, and the date that specific copy was added to the database. The format could be:

**BookCopies.txt:**

`isbn, date_added`

## Basic functionality:
When the program starts, all the books from Book.txt should be copied over into an array of objects of type Book. This array would then be used to perform searching, addition, editing, etc. 

Adding a book:
> 1. Look through Book.txt for matching ISBN
> 2. If it exists increase the quantity of that book by one
> 3. Add a new record to BookCopies.txt with the current date and the ISBN

Removing a book:
> 1. Look through Book.txt for matching ISBN
> 2. Decrease quantity by one
> 3. Remove a book from BookCopies.txt with matching ISBN