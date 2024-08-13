- bat is deaing negative damage (universal problem for all player class types)
- magic portion of battle system is not exiting the loop of magic selection so the enemy can attack
- Mage magic system breaks and enters an infinite loop. (fixed)

--FIXES

- Steps i can take to fix the damage problem by changing the order of operations
- Magic system
- - This is going to be a bit more complicated as I have no idea what is causing the magic system to loop so bad, I could run a breakpoint to see exactly what information is being stored, and if the data is being reset.
 - - to break the infinite loop of the mage magic system is add console readline so that it actually takes an input. 