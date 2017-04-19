# User Stories

## Story 1
**Description:** For more easily accessible cartoon pages, creator pages, and country of origin pages, we should add a sortable feature to the tables on the main pages. This sortable feature will allow the user to sort the tables in ascending or descending order.

**Initial estimates:** Chaquette: 8, Daniel: 3, Boemrin: 8, Grecia: 8, and Christian: 5   

**Discussion:** The sortable feature is prone to a ton of bugs, so to account for each case we will be required to implement many features. Like for example, the sortable feature may initially sort the hyperlinks instead of the actual text, so we must figure out how to sort by the text. Also, we must be able to sort numbers correctly. Initially, our code will be considering all numbers to be strings, therefore, it will compare the first digits. So, we must parse through the entire number, and turn it into an integer. After considering all of the tedious factors of sorting, we all increase our estimates.  

**Final estimates:** Chaquette: 13, Daniel: 13, Boemrin: 13, Grecia: 13, and Christian: 13.  

## Story 2
**Description:** For a better display of all of the specific pages, add pagination to all of the tables on the main pages. This will help declutter our main pages.  

**Initial estimates:** Chaquette: 5, Daniel: 1, Boemrin: 1, Grecia: 1, and Christian: 1  

**Discussion:** We all agree that it would not take much time to add pagination. It will require a few lines of css and html, which does not require much time.  

**Final estimates:** Chaquette: 1, Daniel: 1, Boemrinn: 1, Grecia: 1, and Christian: 1   

## Story 3
**Description:** The user may need to see the websites database, so flask must be implemented to allow users to see this database.  

**Initial estimates:** Chaquette: 3, Daniel: 5, Boemrin: 2, Grecia: 3, and Christian: 13  

**Discussion:** Some members were considering how long it took to set up digital ocean, and some members were not considering the actual python file and how must time it took to change all of the hyperlinks in order to fit the new backend method. These changes were the actual grunt work, and taking that into consideration, we realized a bunch of us were underestimating the amount of time it would take to implement this feature.  

**Final estimates:** Chaquette: 5, Daniel: 5, Boemrin: 5, Grecia: 5, and Christian: 5  

## Story 4
**Description:** The user may need to access other pages, so to make this easier for the user, add hyperlinks that take the user to the other html pages. Anytime that a cartoon, country, or creator is mentioned on the site, hyperlink the text.    

**Initial estimates:** Chaquette: 1, Daniel: 1 Beomrin: 1, Grecia: 1, and Christian 0  

**Discussion:** We all agree that hyperlinks do not take much time. Once we wrote one hyperlink, we mostly just did a lot of copying and pasting, with a bit of editing. All of us will work on the hyperlinks, so the time added together allowed us to come to a conclusion.

**Final estimates:** Chaquette: 1, Daniel: 1, Boemrin: 1, Grecia: 1, and Christian: 1  

## Story 5
**Description:** To provide a nicer looking display for the user, use Bootstrap to create another dashboard that accesses all of the main pages - Cartoons, Creator and Country of Origin.  

**Initial estimates:** Chaquette: 3, Daniel: 1, Boemrin: 1, Grecia: 1, and Christian: 0  

**Discussion:** We all agree that creating the navigation bar should not take much time, since we will be importing bootstrap, but it will take a few hours to read up documentation on how to implement the navigation bar, plus then copying and pasting the navigation bar to each html page.  

**Final estimates:** Chaquette: 3, Daniel: 3, Boemrin: 3, Grecia: 3, and Christian: 3  