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

6.Coding layout
All the method declarations starts at line number 5 and body starts at 9. care is taken such that no indentation exists.

7.class and interface declaration
public class AttackPhase implements Initializable 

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


