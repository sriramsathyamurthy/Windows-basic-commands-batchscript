# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="858" height="77" alt="image" src="https://github.com/user-attachments/assets/f27edf0a-13ab-4b88-a8e6-4b8bd9ba8ffc" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="912" height="67" alt="image" src="https://github.com/user-attachments/assets/e349ae7b-e817-4ab3-8b54-a859ff4b86ad" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="927" height="127" alt="image" src="https://github.com/user-attachments/assets/cc48a508-2734-4434-8bb2-d7284f65e610" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="931" height="152" alt="image" src="https://github.com/user-attachments/assets/350389bb-76a5-46b8-8da7-a239ed522fc2" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="963" height="172" alt="image" src="https://github.com/user-attachments/assets/a8671a5d-2f1d-41ca-981e-0212dcd97062" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="843" height="107" alt="image" src="https://github.com/user-attachments/assets/5d16136f-18fd-49c4-966d-33726975dd23" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="841" height="177" alt="image" src="https://github.com/user-attachments/assets/2f41f624-b4b9-43ed-8309-36d262bb5a3f" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="886" height="942" alt="image" src="https://github.com/user-attachments/assets/da403422-5221-4cb8-98f5-e42c256f0e24" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="920" height="171" alt="image" src="https://github.com/user-attachments/assets/25497d1c-03e2-45ac-9e85-a5ae6aa0d635" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT
<img width="752" height="90" alt="image" src="https://github.com/user-attachments/assets/90a7e92d-6aea-4539-9d29-bf77c05d97aa" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT
<img width="758" height="167" alt="image" src="https://github.com/user-attachments/assets/f4abcb48-1511-4235-b4fb-83ebe3fd8c92" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT
<img width="765" height="187" alt="image" src="https://github.com/user-attachments/assets/72f1a694-8041-48a9-b610-84f3c971aba6" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="752" height="83" alt="image" src="https://github.com/user-attachments/assets/9868cff1-31b2-4726-b34d-ed62d6e37d73" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT
<img width="810" height="292" alt="image" src="https://github.com/user-attachments/assets/dc1f7f96-2a40-474f-bbcd-8e2b6795facb" />



# RESULT:
The commands/batch files are executed successfully.

