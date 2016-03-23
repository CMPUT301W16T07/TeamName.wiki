Things we changed:   
 1. Got rid of all the redundant button casts, this needs to be fixed because its just adding extra complexity to our code for no reason, it also does not change anything if we do not have it.       
   
 2. Replaced hardcoded text with string resources. This needed to be fixed because it makes updating text across views much simpler (allowing us to change a single resource string instead of updating every use of that resource).   
   
 3. Changed the scope of all the variables declared throughout a class that could be local. Made them local variables to the method it used. Changed 7 variables this way in multiple classes. Tested without problems.

 4. Removed unused imports to get rid of the unnecessary complexity. Program works fine after removing them.

 5. Changed String comparisons using == to .equals(). Better and cleaner code that is more portable
