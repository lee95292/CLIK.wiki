`./clikSetAndStart.sh -t simple_queue`

**grading_clik** executed for the student instances (in for loop)

&nbsp;&nbsp;&nbsp;executes **./agent.sh req** in the student instance

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Connect to **CLIK deamon with 'request'** 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**CLIK deamon** executes **./response.sh** for creating Inputs and Correct answers

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**./response.sh** executes **./agent.sh res**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;executes **./testscript.sh** 

&nbsp;&nbsp;&nbsp;bring output files from the student instance
