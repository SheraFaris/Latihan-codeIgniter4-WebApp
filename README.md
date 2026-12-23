# CodeIgniter for Beginners: Build a Complete Web Application

## Code Igniter MVC Basics

MVC Definition


Routing Definition


To Reduce the code repetition in a view use multiple view that will create multiple small part
- Increase the efficiency of debugging
- Reduce the redundancy of coding the same part multiple times

**After spliting the chosen view, connect the multiple view with this method:**
- "Addition in controller return", return view("header") . view("content");
- "Include method in view", <?= $this->include("...") ?>
