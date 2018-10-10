## Meets Specifications
Congratulations on finishing the MyReads: A Book Lending App project :tada:

Take a look at your code review, for some pointers on how you can improve your application and coding practices.

We look forward to receiving your future project submissions. Keep learning, and stay Udacious :udacious:

Until next time :wave:

### Application Setup
The application was created with create-react-app and requires only npm install and npm start to get it installed and launched.

An updated README that describes the project and has instructions for installing and launching the project is included.

Nice work :book:

You may want to include licensing, and contribution information.

You should also consider adding the allowed search terms here as well.

Want to learn more on how to write great README.md files? Have a look at our course on the subject here: https://www.udacity.com/course/writing-readmes--ud777

### Main Page
The main page shows 3 shelves for books. Each book is shown on the correct shelf, along with its title and author(s).

Fantastic work :sunglasses:

At this point, I encourage you to start exploring other libraries that enhance react applications.

One of the most popular libraries to use with react is the redux library. You can learn more about redux here: https://www.valentinog.com/blog/react-redux-tutorial-beginners/

It’s encouraged to utilized ui libraries within react applications to reduce the development legwork necessary to build interfaces. My favorite library for building interfaces is the Material design with bootstrap for React toolkit

The main page shows a control that allows users to move books between shelves. The control should be tied to each book instance. The functionality of moving a book to a different shelf works correctly.

When the browser is refreshed, the same information is displayed on the page.

### Search Page
1) The search page has a search input field.

2) The search page behaves correctly:
a) As the user types into the search field, books that match the query are displayed on the page, along with their titles and author(s). You can use throttle/debounce but are not required to do so.
b) Search results are not shown when all of the text is deleted out of the search input box.
c) Invalid queries are handled and prior search results are not shown.
d) The search works correctly when a book does not have a thumbnail or an author. (To test this, try searching for "poetry" and "biography").
e) The user is able to search for multiple words, such as “artificial intelligence.”

Search results on the search page allow the user to select “currently reading”, “want to read”, or “read” to place the book in a certain shelf.

If a book is assigned to a shelf on the main page and that book appears on the search page, the correct shelf should be selected on the search page. If that book's shelf is changed on the search page, that change should be reflected on the main page as well. The option "None" should be selected if a book has not been assigned to a shelf.

When an item is categorized on the search page and the user navigates to the main page, it appears on that shelf in the main page.

### Routing
The main page contains a link to the search page. When the link is clicked, the search page is displayed and the URL in the browser’s address bar is /search.

The search page contains a link to the main page. When the link is clicked, the main page is displayed and the URL in the browser’s address bar is /.

The componentFunctionality
Component state is passed down from parent components to child components. The state variable is not modified directly - setState() function is used correctly.

Books have the same state on both the search page and the main application page: If a book is on a bookshelf, that is reflected in both locations.

The code runs without errors. There are no warnings that resulted from not following the best practices listed in the documentation, such as using key for list items. All code is functional and formatted properly.

Great work following the DRY, (Don't repeat yourself) principles :smile:

With JavaScript and most programming languages, its best to utilize object oriented programming methodologies rather than copying and pasting repeated code.

Want to learn more on the topic? Take a look at your code review, or visit our course on the subject here: https://www.udacity.com/course/object-oriented-javascript--ud015