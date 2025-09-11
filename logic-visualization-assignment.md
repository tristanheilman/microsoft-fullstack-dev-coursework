# Module 1

## Logic Visualization Practice Assignment
1. Define the problem
-> Create a function that will return a specific string given the input is an even or odd integer

2. Identify the Key Process
-> Check if divisible by 2
    -> return even if true
    -> return odd otherwise

3. Flowchart

![flowchart](logic-visualization-assignment.drawio.png)

4. Transition to Pseudocode
- Start (Flowchart) --> Start (pseudocode): the flowchart starts with a generic "Start" symbol which correlates with the start in the program.
- Input a number (Flowchart) --> Prompts the user for a number input (pseudocode): The rectangle is for the input command to prompt the user for a number
- Check if divisible by 2 (Flowchart) --> If the number is divisible by 2 with no remainder (pseudocode): The diamond shape represents the decision point and maps to the if statement in the pseudocode. The condition checks if the number is divisible by 2 or not.
- Number is divisible by 2 (Flowchart) --> If the number is divisible by 2 with no remainder (pseudocode): The rectangle box corresponds to this and will print "Even number"
- Number is not divisible by 2 (Flowchart) --> If the number is not divisible by 2 with no remainder (pseudocode): The rectangle box corresponds to this as well and will print "Odd number"
- End (Flowchart) --> End (pseudocode): The flow chart ends when a statement has printed and corresponds to the "End" in the pseudocode.

5. Pseudocode
```
Start
Prompt user to input a number
If the input is divisible by 2 with no remainder
    Display to user "Even number"
Otherwise
    Display to user "Odd number"
End
```