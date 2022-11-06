***READ ME***

   ___   _   _     _             _    
  / __| (_) | |_  | |_    _  _  | |__ 
 | (_ | | | |  _| | ' \  | || | | '_ \
  \___| |_|  \__| |_||_|  \_,_| |_.__/
                                      



This project requires Visual studio 2019 and later versions
as well as .Net Standard 4.7.2

**NUGET**
System.Text.Encoding.CodePages
https://www.nuget.org/packages/System.Text.Encoding.CodePages/6.0.0?_src=template


  __  __          _            ___                     
 |  \/  |  __ _  (_)  _ _     | _ \  __ _   __ _   ___ 
 | |\/| | / _` | | | | ' \    |  _/ / _` | / _` | / -_)
 |_|  |_| \__,_| |_| |_||_|   |_|   \__,_| \__, | \___|
                                           |___/       


User use: Click on Replace Books to navigate to the Dewey Decimal Ordering Call numbers game
	Click on Identifying Areas to navigate to the Dewey decimal Quiz game 



  ___                _                       ___               _        
 | _ \  ___   _ __  | |  __ _   __   ___    | _ )  ___   ___  | |__  ___
 |   / / -_) | '_ \ | | / _` | / _| / -_)   | _ \ / _ \ / _ \ | / / (_-<
 |_|_\ \___| | .__/ |_| \__,_| \__| \___|   |___/ \___/ \___/ |_\_\ /__/
             |_|                                                        

User use:
The timer starts as the User enters, the user must then organise the books on the bookshelf 
according to the DeweyDecimal system. The system will let user know if mistakes are made by Message Box.

When done the System will let the user know time by use of MessageBox.
 Progress Bar will move forward with each right answer

Dev Use:

NewProgressBar.cs File

Contains changes to Progress bar to change the color from green to blue.

ReplaceB.cs File

This file is a partial class for ReplaceBooks form and contains all methods of action 

ReplaceBooks.cs File

This file contains all methods that control form

  ___      _                _     _    __          _                     _                           
 |_ _|  __| |  ___   _ _   | |_  (_)  / _|  _  _  (_)  _ _    __ _      /_\    _ _   ___   __ _   ___
  | |  / _` | / -_) | ' \  |  _| | | |  _| | || | | | | ' \  / _` |    / _ \  | '_| / -_) / _` | (_-<
 |___| \__,_| \___| |_||_|  \__| |_| |_|    \_, | |_| |_||_| \__, |   /_/ \_\ |_|   \___| \__,_| /__/
                                            |__/             |___/                                   
User Use: 
The User Must add the correct bottom blocks to the top blocks. 
If the user wants more questions they should select Continue for more questions
If the user wants to switch the questions and answers (call numbers to description or description to call numbers) they should click on the Switch button
If the user wants to end the game they should select done

When the User selects done the Game will give the user their final score

Dev Use

IdentifyingAreas.cs File

This file contains all methods that control form

IdentifyingAreasClass.cs File
This file is a partial class for Areas form and contains all methods of action 



DeweyLibrary
Contains Library items of all forms in project