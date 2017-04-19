# Backend

The following explains the backend of our Cartoons website using Python:
In the beginning of the python file, we imported the functions flask and render_template from the Flask package.

The function render_template() allows a user to access template files, our html files for this project. This is one of the major reasons why our files and documents solely for the web application must be separated in template and static folder because render_template() specifically searches for documents (the html files) in the template folder of the repository.

Any parameters can be passed to the template file through render_template() function.

Next, the python file stores the Flask class and its functionality in a variable named app.

Next, the python file uses a route decorator on our app variable that takes in a string argument of the html pages new web address (after the IP address.) The inner function of the decorator then tells the address what to show. Therefore, the inner function returns the specific html file the user will see on the webpage using the function render_template(). As explained earlier, the render_template goes into the template folder of the repository, then it takes in a argument of the address to the particular html file we need to display on the web page. We included a decorator and an inner function for each html page of our webpage. This obviously allows the user viewing access to all the html pages on our website.

The ending of app python file has the entry point that uses app.run() to run the web page. We specified that if no argument is inserted, the web page will run the server on the local host IP address. However, if you specify an IP address, the web application will run on that IP address. Also, when specifying an IP address, there must be a second parameter for the function app.run(), the port number. There must be only one server per port.