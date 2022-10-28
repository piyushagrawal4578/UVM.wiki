# Macros for pre-existing items
These macros are used to start sequences and sequence items that do not need to be created.   
If we already have a data object that we simply want to send to the sequencer, we can use `uvm_send. There are different variations to this macro 
1. `uvm_send   
2. `uvm_send_pri       
3. `uvm_rand_send     
4. `uvm_rand_send_pri   
5. `uvm_rand_send_with    
6. `uvm_rand_send_pri_with  

**1. `uvm send:**   

This macro processes the item or sequence that has been created using `uvm_create.     
The processing is done without randomization.  Essentially, an `uvm_do without the create or randomization. It directly sends seq/item without creating and randomizing it. So, make sure the seq/item is created and randomized first.

* **Syntax:**    

             uvm_send(SEQ_OR_ITEM)

* **2. `uvm_send_pri:**      
It is the same as `uvm_send but additionally. priority is also considered    
This is the same as `uvm_send except that the sequene item or sequence is executed with the priority specified in the argument.    

**Syntax:**
            `uvm_send_pri(SEQ_OR_ITEM, PRIORITY)