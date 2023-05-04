### Tkinter

- We can make different applications by using Python such as Notepad, calc, word, etc.
- import the Tkinter module.
- Create the main application window.
- Add the widgets like labels, buttons, frames, etc. to the window.
- Call the main event loop so that the actions can take place on the user's computer screen.

#Example of simple window

from tkinter import *  
#creating the application main window.   
top = Tk()  
#Entering the event main loop  
top.mainloop()


***

## tkinter Widgets - 



SN   | Widget      | Description
--   | --          | --
1    | Button      | The Button is used to add various kinds of buttons to the python application.
2    | Canvas      | The canvas widget is used to draw the canvas on the window.
3    | Checkbutton | The Checkbutton is used to display the CheckButton on the window.
4    | Entry       | The entry widget is used to display the single-line text field to the user. It is commonly used to accept user values.
5    | Frame       | It can be defined as a container to which, another widget can be added and organized.
6    | Label       | A label is a text used to display some message or information about the other widgets.
7    | ListBox     | The ListBox widget is used to display a list of options to the user.
8    | Menubutton  | The Menubutton is used to display the menu items to the user.
9    | Menu        | It is used to add menu items to the user.
10   | Message     | The Message widget is used to display the message-box to the user.
11   | Radiobutton | The Radiobutton is different from a checkbutton. Here, the user is provided with various options and the user can 
                     select only one option among them.
12   | Scale       | It is used to provide the slider to the user.
13   | Scrollbar   | It provides the scrollbar to the user so that the user can scroll the window up and down.
14   | Text        | It is different from Entry because it provides a multi-line text field to the user so that the user can write the text 
                     and edit the text inside it.
14   | Toplevel    | It is used to create a separate window container.
15   | Spinbox     | It is an entry widget used to select from options of values.
16   | PanedWindow | It is like a container widget that contains horizontal or vertical panes.
17   | LabelFrame  | A LabelFrame is a container widget that acts as the container
18   | MessageBox  | This module is used to display the message-box in the desktop based applications.


***
## Python Tkinter Geometry

Syntax = widget.pack()

- There are 3 options with possible 
  1. Expand - If the expand is set to true, the widget expands to fill any space.
  2. Fill - By default, the fill is set to NONE. However, we can set it to X or Y to determine whether the widget contains any extra space.
  3. size - it represents the side of the parent to which the widget is to be placed on the window.

#example

from tkinter import *
root = tk()

#order is width x height
root.geometry("644x434")    #it decides the height and width of the GUI, we can min or max it any level

#order is width,height
root.minsize(200,100)
root.maxsize(800, 720)    #these will lock the window with min and max size

#Assign a label

lable = Label(text="Hello, I am Chirag")  #to create lable we need to use this
lable.pack()                              #to show the label on GUI we need to use the pack method

root.mainloop()


***
## Image wiith Tkinter
from tkinter import *
root = tk()

#order is width x height
root.geometry("644x434")

img = PhotoImage(file='1.png')   #use photoimage mathod to take image

lab = Label(image=photo)
lab.pack()

root.mainloop()


***
## Label and Pack in Tkinter

- Important Label Option

text      = adding text
bd        = background
fg        = foreground
fonts     = set the fonts
padx      = x padding
pady      = y padding
relief    = border styling - - SUNKEN, RAISED, GROOVE, RIDGE