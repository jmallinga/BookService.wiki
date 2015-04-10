1.) How does KO create a new book object to bind to the form elements?  
- First a ko.observable array is stated, then self.newBook looks to define the (Author, Genre, Price, Title and Year) form elements of the new book.

ko.observableArray();
self.newBook = {
    Author: ko.observable(),
    Genre: ko.observable(),
    Price: ko.observable(),
    Title: ko.observable(),
    Year: ko.observable()
}

2.) How does that object get sent to the server?  
- The object gets sent to the server via a self.books.push 

 ajaxHelper(booksUri, 'POST', book).done(function (item) {
        self.books.push(item);

3.) What http verb is used to communicate with the server?
- "Post" is used to communicate the information up to the server.

