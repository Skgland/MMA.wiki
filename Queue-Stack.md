Is it a Stack or a Queue?  
This block plays a main role in the Crafting Operation,  
it'S purpose is to search for new Token in storage(P).
It will decide which of the Recipe Banks Recipes to use and will gather the resources from storage(P)
and store them in (T) until it has everything, then it reserves a machine and push the Items into it.
The final result and all excess will be returned to storage(P).

Note:
A machine will only be reserved and removed from the available machine pool if all necessary Items are in (T).
The QS will craft all requirements if necessary and possible.
All excess Items will be kept in (T) until the operation is completed.
Multiple QS might operate independently, deadlock should not happen because machines are only reserved when crafting is possible.

* P indicates that it has to be an inventory linked via a Storage Interface linked via a Permanent Slot
* T indicates that it has to be an inventory linked via a Storage Interface linked via a Temporary Slot