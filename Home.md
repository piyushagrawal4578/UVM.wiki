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
The processing is done without randomization.  Essentially, an uvm_do without the create or randomization. It directly sends a seq/item without creating and randomizing it. So, make sure the seq/item is created and randomized first. In this ,create() and randomize() are skipped.

* **Syntax:**   
    
            uvm_send(SEQ_OR_ITEM)

 * **2. `uvm_send_pri:** 
     
It is the same as `uvm_send but additionally, priority is also considered.This is the same as uvm_send except that the sequence item or sequence is executed with the priority specified in the argument. In this, create() and randomize() are skipped and priority is also considered.   

* **Syntax:** 
   
            `uvm_send_pri(SEQ_OR_ITEM, PRIORITY)

**3. `uvm_rand_send:**   
 
This macro processes the item or sequence that has been already been allocated (possibly with `uvm_create). The processing is done with randomization.  Essentially, an uvm_do without the create. It directly sends a randomized seq/item without creating it. So, make sure the seq/item is created first. 

* **Syntax:**    
      
            `uvm_rand_send(SEQ_OR_ITEM)

**4. `uvm_rand_send_pri:**   
    
This is the same as `uvm_rand_send except that the sequence item or sequence is executed with the priority specified in the argument. It is combination of uvm_rand_send and uvm_send_pri. In this Only create() is skipped, the rest all other steps are executed with the priority mentioned.

* **Syntax:**    
   
             `uvm_rand_send_pri(SEQ_OR_ITEM, PRIORITY)

**5. `uvm_rand_send_with:**   
     
This is the same as `uvm_rand_send except that the given constraint block is applied to the item or sequence in a randomize with a statement before execution. It directly sends a randomized seq/item with constraints but without creating it. So, make sure the seq/item is created first. create() is skipped, rest of the other steps are executed along with constraints defined in the second argument.

* **Syntax:**

              `uvm_rand_send_with(SEQ_OR_ITEM, CONSTRAINTS)

**6. `uvm_rand_send_pri_with:**   
   
This is the same as `uvm_rand_send_pri except that the given constraint block is applied to the item or sequence in a randomize with the statement before execution.  It is a combination of uvm_rand_send_with and uvm_send_pri. create() is skipped, rest of the other steps are executed along with constraints defined with the priority mentioned.

* **Syntax:**  
     
           `uvm_rand_send_pri_with(SEQ_OR_ITEM, PRIORITY, CONSTRAINTS)





**Code Snippet:**

                        class sequence1 extends uvm_sequence#(transaction);
                       `uvm_object_utils(sequence1)

                        function new(input string name="sequence1");
                        super.new(name);
                        endfunction
                        transaction trans1;
                        transaction trans2;
                        //transaction trans3;

                         virtual task body();
                         `uvm_create(trans1)   // create the trans1 object

                         `uvm_info("Trans1","Trans1 is created",UVM_NONE);
                         void'(trans1.randomize());
                         `uvm_info("Trans1","Trans1 is randomize",UVM_NONE);
                         `uvm_send(trans1) // sending the trans1
                         trans1.print();
                         `uvm_info("Trans1", "Create , Randomization and send all done for trans1 ",UVM_NONE);

                         `uvm_create(trans2)
                         `uvm_info("Trans2","Trans2 is created",UVM_NONE)
                         `uvm_rand_send(trans2)   // Randomization and send of data in one step
                         `uvm_info("Trans","Trans2 is randomize and the send data",UVM_NONE)
                         trans2.print();
                         `uvm_info("Trans2","using with ",UVM_NONE)
                         `uvm_rand_send_with(trans2,{trans2.a==2;
                          trans2.b==4;})    // using inline constraint
                          trans2.print();
                         `uvm_info("Trans2","Create , randomization and send is done for trans2",UVM_NONE)

                         endtask
                         endclass

**Explanation:** 

Here, we are creating a sequence class "sequence1" by extending the uvm_sequence class which is already present in the object class. Using `uvm_object_utils we are registering our "sequence1" class. Then, create the constructor [function new()]for the class "sequence1".    
Here, we are declaring a task in which we create the trans1 object and randomize it and after this, we are sending the trans1, So create, randomization, and send all are done for "trans1".    
Here, we created the trans2 object and we are doing randomization and send of data in one step with the help of uvm_rand_send.     
For the object trans2, we are using " uvm_rand_send_with" . by using this randomization, sending of data and using inline constraint are done in one step.

**Output Snap:**


![tt drawio](https://user-images.githubusercontent.com/110447788/198865943-7be18a14-71fe-40d2-8c35-c452e2e3cb81.png)

In the above output, we are displaying trans1 and trans2. In the trans1 first we are creating the trans1 object after that we are randomizing the trans1 individually and after successful randomization, we are sending the data with the help of `uvm_send.     
For the trans2 object, we are doing randomization and sending of data in one step with the help of uvm_rand_send.   
Again for the trans2 object, we are doing randomization,  sending data with the inline constraint in one step with the help of uvm_rand_send_with
