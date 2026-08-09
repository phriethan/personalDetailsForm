Personal Details Form

A small C# WPF project focused on building a reusable UserControl for text input fields with placeholder text and a clear button.

Overview
This project implements a custom WPF UserControl for collecting personal details.
The control provides a simple and clean text-entry experience by displaying descriptive 
placeholder text when the field is empty and hiding it when the user begins typing.

Features
Placeholder Text — Displays descriptive text in the background when the TextBox is empty.
Dynamic Placeholder Visibility — The placeholder fades away when the user begins 
entering text and reappears when the field is cleared.
Clear Button — Provides a button to quickly clear the current text.
Reusable UserControl — The functionality is packaged into a UserControl
so it can be reused across different fields and applications.

Technologies
C#
WPF
XAML
.NET

How It Works
The UserControl monitors the contents of the TextBox and updates the placeholder visibility based on whether the field contains text.
TextBox is empty
       ↓
Placeholder displayed
       ↓
User starts typing
       ↓
Placeholder fades away
       ↓
User clears text
       ↓
Placeholder appears again

The clear button resets the TextBox, allowing the placeholder text to automatically return.

Purpose
This project was created as a small WPF learning exercise to practice:
Creating reusable UserControls
Working with XAML and WPF UI elements
Handling TextBox input events
Managing UI state based on user input
Implementing simple UI animations and transitions
Building a more intuitive user experience for form inputs
