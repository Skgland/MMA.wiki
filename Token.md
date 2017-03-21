A Token contains the information for a crafting job. 

At the moment there are three ways to set the request:
* The [Token Generator(TG)](Token-Generator) intendet for automating the creation of requests.  
* The [Player Token Generator(PTG)](Player-Token-Generator) intended to be used by the Player.
* The Right Click GUI of the Token itself (my be temporary), it's very basic.

When a Token is detected by an idle [Queue Stack(QS)](Queue-Stack) in one of it's connected Inventories it will check if it knows the requested Items Recipe if so the Token will be removed form the Inventory and stored in the QueueStack's hidden inventory and the crafting job will be started.