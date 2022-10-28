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
The processing is done without randomization.  Essentially, an `uvm_do without the create or randomization. It directly sends seq/item without creating and randomizing it. So, make sure the seq/item is created and randomized first. In this ,create() and randomize() are skipped.

* **Syntax:**    

             uvm_send(SEQ_OR_ITEM)

**2. `uvm_send_pri:** 
     
It is the same as `uvm_send but additionally, priority is also considered    
This is the same as `uvm_send except that the sequence item or sequence is executed with the priority specified in the argument.In this, create() and randomize() are skipped and priority is also considered.   

**Syntax:** 
   
            `uvm_send_pri(SEQ_OR_ITEM, PRIORITY)

**3. `uvm_rand_send:**   
 
This macro processes the item or sequence that has been already been allocated (possibly with `uvm_create).  The processing is done with randomization.  Essentially, an `uvm_do without the create. It directly sends a randomized seq/item without creating it. So, make sure the seq/item is created first. create() is skipped, the rest of the other steps are executed along with constraints defined in the second argument.
**Syntax:**    
      
            `uvm_rand_send(SEQ_OR_ITEM)

**4. `uvm_rand_send_pri:**   
    
This is the same as `uvm_rand_send except that the sequene item or sequence is executed with the priority specified in the argument. It is combination of `uvm_rand_send and `uvm_send_pri. In this Only create() is skipped, the rest all other steps are executed with the priority mentioned.

**Syntax:**    
   
             `uvm_rand_send_pri(SEQ_OR_ITEM, PRIORITY)

**5. `uvm_rand_send_with:**   
     
This is the same as `uvm_rand_send except that the given constraint block is applied to the item or sequence in a randomize with a statement before execution. It directly sends a randomized seq/item with constraints but without creating it. So, make sure the seq/item is created first. create() is skipped, rest all other steps are executed along with constraints defined in the second argument.

**Syntax:**

              `uvm_rand_send_with(SEQ_OR_ITEM, CONSTRAINTS)

**6. `uvm_rand_send_pri_with:**   
   
This is the same as `uvm_rand_send_pri except that the given constraint block is applied to the item or sequence in a randomize with the statement before execution.  It is a combination of `uvm_rand_send_with and `uvm_send_pri. create() is skipped, rest of all other steps are executed along with constraints defined with the priority mentioned.

**Syntax:**  
     
           `uvm_rand_send_pri_with(SEQ_OR_ITEM, PRIORITY, CONSTRAINTS)