# Creating and Opening Scripts

- **To create a script:**  
  Click the **"Create"** button at the top. The process is similar to creating scripts in Godot.

- **To open a script:**  
  Click the **"Open"** button at the top and select the desired script from the list.

> **Note:**  
> These menus are still under development and may change in future updates.

https://github.com/user-attachments/assets/5a2bea1c-de7c-4a79-aa31-cc3ab90dc87c

# Adding a CNode

A **CNode** is a code node that will be converted to GDScript (e.g., `print`, `if`, `for`, etc.).

- **To add a CNode:**  
  Right-click on the canvas to open the context menu.

- The first list displayed shows native Godot functions and custom Hengo codes.  
  - Press any key to start searching through the Godot API.  
  - Most of the API is currently available for use.


https://github.com/user-attachments/assets/0b4550ec-3bfe-494a-97cb-4c5af3fc054d


# Working with States

- **To add a state:**  
  Press `Shift + S`.

- **To modify a state configuration:**  
  Right-click on the state's title to open the context menu. From there, you can:
  - Change the state's name.
  - Add a transition.

- **To connect states:**  
  Click on a transition with the **left mouse button** and drag it to the title of the target state.

https://github.com/user-attachments/assets/a0a79952-1b17-40cb-a710-e38d9c330bde

# Removing CNode/State Connections

- **To remove a connection:**  
  Simply drag the connection away from the target to disconnect it.


https://github.com/user-attachments/assets/184dbf4b-a6e9-4301-a32d-f40e70a04e99

# Deleting CNodes or States

- **To delete selected CNodes or States:**  
  Press `Shift + F`.


https://github.com/user-attachments/assets/6622f0f2-5fc9-4ea1-969b-574181a8b186


# Adding Comments

- **To add a comment to a CNode:**  
  Press `Shift + C`.  
  *(Currently, comments are only supported for CNodes. Let me know if you would like this feature for states as well.)*

- **Comment Features:**
  - Change the comment's color.
  - Pin or unpin the comment (this allows the comment to move CNodes inside it).
  - Drag the corners to adjust the comment's size.

https://github.com/user-attachments/assets/4e6a0229-c2bf-44d2-b6d4-b68959923758

# Sidebar Overview

The **Sidebar** is where you can manage variables, functions, signals, and local variables.

- **To create a new item:**  
  Click 

on the **"Add"** button next to the respective category (variables, functions, signals, or local variables) to create a new entry.

## Variables
https://github.com/user-attachments/assets/f8a7f2bb-652f-46eb-932d-9b06d182b774


## Functions

- **Creating a Function:**  
  You can define parameters and output for your function.  

- **To create parameters:**  
  Specify the required parameters when defining the function.

- **To define output:**  
  Set the output type to ensure the function returns the expected value.


https://github.com/user-attachments/assets/b381ae9b-b165-492c-9bff-d9f40dad13c6

## Signals

- **Pre-specifying Signals:**  
  Before using signals, you need to define what kind of signal you will require.

- **To create a signal:**  
  Choose the signal type and specify the signal name.  

- **Using Signals:**  
  Once defined, you can use the signal in any part of your script.

https://github.com/user-attachments/assets/4a005716-5fa1-4184-b9b7-e52cce207bb2

## Go to Another Script Instance State

Search for "go to"

![image](https://github.com/user-attachments/assets/32f66889-909a-4a10-ad36-6414fc344525)

## Make a Transition

![image](https://github.com/user-attachments/assets/38544207-9df8-4b8f-b5fc-e4b919179968)


## Shortcuts

<kbd>Shift</kbd> + <kbd>S</kbd> -> Create State

<kbd>Shift</kbd> + <kbd>C</kbd> -> Create Comment

<kbd>Shift</kbd> + <kbd>F</kbd> -> Delete State or CNode



