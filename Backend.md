The following explains out backend of our Cartoons website using python. In the beginning of the python file, we imported flask and render_template from Flask package.

Render_template allows a user to access templates, specifically our html files.  This is one reason why everything must be separated in template and static folder, this render_template specifically searches for your document in the template folder of your repository.

We next create a variable that stores the Flask class and its functionality.

Next, the python file uses the route decorator on our app variable that takes in a string argument of the html pages new web address after the IP address the inner function of the decorator tells the webpage what to show. The function returns a rendered html you will see on the webpage using render_template, as explained earlier the render_template specifically goes into the templates folder of the repository and it then takes in a argument of the address to the specific html file that you want to render. We included a decorator and an inner function for each html page of our webpage. This obviously allows the user to access all the html pages on our website.

The ending of app python file has the entry point that uses app.run() to run the web page. We specify that if no argument is inserted, the web page will run the server on your local host. However, if you specify an IP address it will run on that IP address, there must be a second parameter, the port number. There must be only one server per port.