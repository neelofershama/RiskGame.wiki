Welcome to the RiskGame wiki!

Coding conventions:

1.All constants ,global variables go into Common.class available in java folder.Name them in all Capital letters ,words separated by _.

2. All functions/method names are in camel case.

3. All variable names should be in small case letters separated by underscore.

4.Every program must be having a author and a version.

 * Player class representing the players and their possessions.
 *
 * @author Mutesham
 * @version 1.0
 */

5.Package and import statements

_package App_Risk_Game.src.test.java.model;_
_import App_Risk_Game.src.main.java.Model.Board.Board;_
_import App_Risk_Game.src.main.java.Model.Cards.Card;_
_import App_Risk_Game.src.main.java.Model.Cards.CardsCollection;_

6.Indentations

Tab should be used as the unit of indentation. The exact construction of the indentation
(spaces vs. tabs) is unspecified. Tabs must be set exactly every 4 spaces (not 8).
All the method declarations starts at line number 5 and body starts at 9. care is taken such that no indentation exists.

7.class,interface and method declaration

class names should be nouns, in mixed case with first letter of each internal word capitalized. try to keep your class 
names simple and descriptive. avoid acronyms and abbreviations.

eg: public class ReinforcePhase implements Initializable

Interface names should be in similar kind to class names.

eg: public interface Observable

Methods should be verbs, in mixed case with first letter lowercase, and first letter of second word capitalised.
  
8.Comments for methods

    _ * This method is used for Showing warning if country selected to attack from has only one 1 troop_
     _*/_
    _public void showWarning()_

9.Declaration

One declaration per line is recommended since it encourages commenting. 
_int a_
_int b_
the above notation is preferred over int a,b

10.Method declaration

public void defendingCountryClicked(ActionEvent actionEvent)
There should be spaces between the public and void and in same way after method declaration the braces shouldn't be having spaces.

11.Return Statements

  _  public int getId() {_
        _return player_id;_
    _}_
while writing a return statement the important point is to declare it with the return type value.

12.Exception handling

_try {_
            _boolean res = takefile();_
_catch (IOException e) {_
            _e.printStackTrace();_

13.Blank Lines

Blank lines indicate the readability of the code they should be given under following circumstances
  a. between sections and source code.

  b. between class and interface definition.

  c. between methods.

  d. between logical sections in the method.

14.Blank Spaces

Blank spaces should be only used under following conditions

  a. the expressions in for statement should be separated by spaces.

  b. the blank spaces can be given in print statements in order to improve the readability.
  
   


