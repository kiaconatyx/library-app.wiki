# Welcome to the library-app wiki!


The Library-app is a menu driven console app.

The core function of the app is to allow the user to keep track of either books or comics. The user can keep track of both if they wish. The user should also be allowed to manipulate books to add/update or delete authors. The app allows the user to add multiple authors to a book. 

# The App features three models. Two _**main**_ models
* Book
* Comic

As well as a **_mutable_** model, which is related to the **_Book_** Model
* Author


The app has features which allow a user to:
# Book And Comic Feautres
*  add new books and comics,
*  update books and comics, 
*  delete books and comics,
*  list active and archived books and comics
*  listing books and comics by their rating and genre.
*  search a book or comic by its description.

# Author Features
 * Add author to a book              
 * Update author name on a book      
 * Delete author from a book         
 * Mark author as active/inactive    
 * Search for all authors         
 * List active authors     

## Testing
All functionality has associated JUnit testing also.        

All Logging capabilities are implemented using MicroUtils Kotlin-Logging. The app also uses persistence using XML/JSON/YAML
